---
rfc: 0041
title: A root of trust on the K3 — trusted entropy, fenced devices, and a gated path to secure boot
status: Draft
authors: ["TheNewAutonomy"]
stewards: ["boot", "crypto", "hal"]
domains: ["boot", "crypto", "hal", "kernel", "docs"]
created: 2026-12-21
updated: 2026-12-21
supersedes: []
superseded_by: null
tracking_issue: null
---

# RFC-0041: A root of trust on the K3

## Summary

[RFC-0036](./0036-phase-3-to-phase-4-transition.md)'s stream **B**, on the Banana Pi K3 Pico-ITX. It has two parts.

**Part 1, reversible, built by this RFC:**

1. a read-only inventory of the chip's security state;
2. a trusted random-number generator, replacing QEMU's virtio-rng on the board;
3. per-machine keys in place of the keystore's public demo constants;
4. every DMA-capable device that LanternOS doesn't drive fenced off from memory by the K3's IOPMP checkers;
5. a measurement of everything boot loads.

**Part 2, irreversible, designed but not built:** secure boot under a key a person holds, a fused device secret used the
[DICE](#prior-art) way, and debug closed. Each step burns eFuses and gets its own explicit decision. Nothing in this RFC
writes a fuse.

It also proposes changes to Phase 4's hardware tier, worded so that none of them makes the system less secure.

## Motivation

Today:
- every LanternOS machine has the same keys, public constants in the keystore's source
  (`DEMO_AEAD_SEED = [0x42; 32]` and three more);
- randomness comes from a device the host controls;
- the firmware runs any loader, and the loader any boot image;
- on the K3, the UFS, USB, SD and gigabit Ethernet controllers can reach all memory.

Most of the rows still open in [RFC-0023](./0023-hardware-key-custody-in-phase-4.md)'s checklist are waiting for this
stream: key seeds, randomness, custody, encrypted storage, the boot chain, measured boot, the wallet's root, entropy, and
the remaining DMA and driver-isolation rows.

## What the hardware has

Found on 2026-12-21 by reading SpacemiT's OP-TEE (`plat-k3`, branch `k3-br-v1.0.y`), U-Boot, Linux and the board's own
records; nothing was written to the board. Items marked *(to check)* are in the inventory, step 1.

- **No `Zkr`.** The harts list `Zkt` and the vector crypto extensions, but not `Zkr`, so there is no `seed` CSR.
- **A random-number generator** at `0xf070_3800` (the "WTM" block). SpacemiT's driver deliberately runs it as a PRNG:
  - it clears `TRNG_REG_SEL` and `TRNG_LDO_PU`;
  - its only health test is that two words in a row differ;
  - nothing documents what seeds it.

  Whether a raw noise mode exists is *(to check)*. The block can also DMA its output into memory, through the security
  engine's bus identity, so whoever holds its registers holds a DMA engine.
- **TE200, a crypto engine,** at `0xf071_8000`. It has a key ladder that derives keys from eFuse bank 1 without software
  seeing them, and an accelerator for public-key operations. Its own TRNG is configured absent.
- **4,096 bits of eFuse,** in 256-bit banks, at `0xf070_2800`. SpacemiT's U-Boot and OP-TEE name the banks:

  | Bank | Holds |
  |---|---|
  | 0 | Configuration; byte 10, bit 3 is the secure-boot fuse |
  | 1 | HUK, the hardware unique key, "from SoC vendor" |
  | 2 | SSK, a symmetric key "from OEM vendor" |
  | 3 | CDPKH, the hash of the debug key |
  | 4 | ROTPKH, the hash of the root-of-trust public key |
  | 5 | ARCN, anti-rollback counters: 224 bits non-secure, 32 bits secure |
  | 6 | Per-bank write locks, and the life-cycle state |
  | 7 | Manufacturing data (chip id, calibration) |
  | 8–11 | Reserved. These are the only banks SpacemiT's U-Boot will write |

  - **Locks prevent re-burning, not reading.** Nothing in either driver mentions a read lock, so code running on the
    application cores can probably read every bank, keys included *(to check: banks 1–6 from S-mode)*.
  - **The life cycle** runs CM (chip manufacturing), DM, SP (secure product), RMA. Each step burns three bits.
  - **The secure-boot fuse is clear.** Bank 0's byte 10, read from Linux on 2026-12-11, is `0x80`, and the boot ROM
    accepted an unsigned loader on 2026-12-13.
- **Nine IOPMP checkers,** RISC-V's filter for what a bus master may reach, at `0xf080_0000`, one every `0x1_0000`. Between
  them they sit in front of every DMA master: the UFS, USB, SD, PCIe, three gigabit Ethernet controllers, eSPI, the
  security engine, the DMA engines, GPU, video, display, camera, and two real-time cores. Each master is named by a stream
  ID. Two details matter:
  - **The enable bit is write-once.** It can be set, and then stays set until reset.
  - **USB and PCIe share an identity** on one of the paths.

  On this board nothing programs the checkers. OP-TEE would, but the vendor's boot doesn't run it. Whether S-mode can
  program them is *(to check)*.
- **Firmware on other cores.** The flash's `esos` partition holds "ESOS dual-core image for K3", which the first-stage
  loader loads on every boot, for two real-time cores. The vendor's IOPMP policy gives those cores read, write and
  execute over all of DRAM. Whether they're running when LanternOS starts is *(to check)*.
- **Replay-protected storage:**
  - the onboard UFS (a Kingston TY7B-128) has RPMB, as every UFS device does, but LanternOS has no UFS driver;
  - whether the NVMe drive supports RPMB is *(to check)*;
  - eFuse bank 5 is a counter that can step 224 times, ever.

### What this means

A root of trust is only as strong as the first code in the chain that nobody can change. On the K3 that code is the boot
ROM, and it checks signatures only once the secure-boot fuse is burned. Until then, someone holding the board can boot
their own software from a USB stick, read every fuse, and copy any key the board holds. No software design closes that, so:

- **Part 1** gets everything that doesn't depend on it.
- **Part 2** is the irreversible remainder.

## Design

### Part 1: reversible, built here

#### 1. A read-only inventory

A probe image, like RFC-0040's, reports and records:
- the life-cycle state, and which banks are write-locked;
- which banks are blank. It never prints a bank's contents: a key bank is reported only as blank or not;
- the IOPMP checkers' reset state and lock bits, and whether S-mode can write them;
- whether the RNG has a raw noise mode;
- whether the real-time cores are out of reset;
- the NVMe drive's RPMB support (Identify Controller, `RPMBS`).

The inventory decides the details below. Anything it contradicts comes back to this RFC before it's built.

#### 2. Trusted randomness

A `k3-rng` program takes the `rng-driver` role on the K3, behind [RFC-0035](./0035-pairwise-network-identities.md)'s
existing protocol, so nothing that asks for randomness changes.

- **It trusts no single source.** It keeps a ChaCha20 generator, keyed by BLAKE3 over:
  - the hardware generator;
  - timing jitter from the cycle counter;
  - a seed carried across boots on the disk, replaced each boot before anything uses the generator.

  If one source fails silently, the others still make the output unpredictable.
- **Health tests at start-up, on every block:** NIST SP 800-90B's repetition-count and adaptive-proportion tests, on raw
  noise if the inventory finds it, otherwise on the PRNG's output with that limit stated. If a test fails, it refuses to
  serve, and the system's start-up says so.
- **It never uses the block's DMA.** It reads output registers only. The block's registers stay granted to the driver only
  while step 4's fence keeps the security engine's bus identity away from memory. Without the fence, boot keeps the page.

#### 3. Keys that belong to one machine

The keystore stops using constants. On first boot it takes a 256-bit machine seed from step 2, and keeps it on the disk.
Each key it serves is BLAKE3, keyed by the seed, of that key's purpose. Upgrading a disk made with the demo seeds re-seals
what they protected, once, and records that it did.

**Limit, stated at boot as today:** whoever has the disk has the seed. What changes is that nobody else does. Today
everyone with the source has every machine's keys. Part 2 seals the seed to the device.

#### 4. Fencing every DMA master LanternOS doesn't drive

Before the kernel starts any program, boot programs the IOPMP checkers. For every master except the CPUs:
- **Masters LanternOS doesn't drive** reach nothing: the UFS, USB, SD, the gigabit Ethernet controllers, eSPI, UCIe, the
  security engine, the DMA engines, GPU, video, display and camera.
- **The PCIe path** reaches only the disk driver's DMA window. The IOMMU already confines the disk. This is a second fence,
  and the one that catches USB where it shares PCIe's identity.
- **The real-time cores** reach only their own reserved memory (`0x1_0020_0000`–`0x1_00cf_ffff`), or nothing, if the
  inventory shows they aren't needed.

Then boot:
- locks the entries;
- sets each checker's enable bit, which can't be cleared until reset;
- reads everything back;
- refuses the machine if any step fails.

It also holds the undriven controllers in reset, so none is left mid-transfer when the fence closes.

As with the IOMMU, the first moments are uncovered: until boot runs, the firmware's own transfers are unfenced. Part 2
moves the chain that runs before boot under signature.

#### 5. A measurement of what booted

Boot hashes, with BLAKE3:
- the kernel;
- the system image;
- every program it loads, with the boot script's commands.

It keeps the list, and the system shows it. Without a device secret this proves nothing to anyone else. It fixes the format
Part 2 derives keys from, so measuring isn't redesigned later.

### Part 2: irreversible, designed here, built only on an explicit decision for each gate

Each gate gets a rehearsal, a recovery plan, and a decision recorded in its own ADR, before any fuse is written.

1. **Firmware built from source, still unsigned.** This gate is reversible:
   - LanternOS's own builds of the first-stage loader, OpenSBI and U-Boot replace the vendor's in SPI flash, from SpacemiT's
     sources, and ESOS too, if the inventory shows it's needed;
   - the boot script (with RFC-0040's step) is built in;
   - there is no console interrupt and no external environment, so the boot partition on the UFS is no longer read.

   The flash backup of 2026-12-12 and USB download mode, tested on 2026-12-13, are the way back. This also ends the
   dependency on the vendor's Linux partition.
2. **Secure boot (burns banks 0 and 4).**
   - Burn the hash of a signing key, generated and held offline by the person who owns the board, into ROTPKH, then the
     secure-boot fuse.
   - From then on, the boot ROM runs only a first-stage loader signed by that key, in USB download mode as well.
   - Each stage checks the next, up to RFC-0032's loader, which gains the check it lacks today: it verifies the boot
     image against a key carried in the signed chain.

   If the key is lost, no new firmware can ever be installed. The board keeps running what it has.
3. **A device secret (burns one reserved bank).**
   - On its first boot under the signed chain, the system generates 256 bits from step 2's generator, burns them into a
     reserved bank (8–11), and write-locks it. The bits are never output.
   - Each boot, boot reads the secret and derives a compound identifier from it and step 5's measurement, as TCG DICE does.
     It then closes the fuse window to the application cores, if a checker can do that until reset *(to check)*, and wipes
     the secret from memory.
   - The keystore's machine seed is sealed under a key derived from the identifier, and so is an attestation key.
   - Changed software gets different keys, and the secret itself never reaches the kernel.
4. **Debug closed (burns the life-cycle state to SP).** Until then, a debugger on the chip reads everything, fuses
   included. What the boot ROM requires in SP, and whether SP's debug lock can be reopened with a token signed by the
   CDPKH key, is *(to check)* with SpacemiT's documentation before this gate.

**The monotonic counter** that stream C needs is chosen by stream C's RFC. The candidates, in order:
- UFS RPMB, which needs a UFS driver (the board's NVMe drive has no RPMB: see "Progress");
- a replacement NVMe drive that has RPMB, or a secure element on the header;
- eFuse bank 5, only as a security epoch, since it can step 224 times.

### Proposed change to Phase 4's hardware tier

[RFC-0036](./0036-phase-3-to-phase-4-transition.md) asks for three things. The K3 can't meet them as written. Each is
reworded below so that it doesn't weaken what it protects:

| RFC-0036 asks for | Proposed | What it keeps, and what it gives up |
|---|---|---|
| An IOMMU covering every DMA-capable device | Every DMA-capable device confined from before the first program runs until reset: by an IOMMU to its driver's memory, or by an IOPMP to a fixed window or to nothing | Keeps it for every device. An undriven device fenced to nothing is as safe as one behind an IOMMU. Gives up per-device windows on IOPMP paths, which need a fixed window instead |
| An entropy source (`Zkr`, or a hardware generator) | A hardware generator passing health tests at every start, mixed with independent sources | Stronger: one silently failing source no longer makes keys predictable |
| A root of trust holding keys and a monotonic counter without releasing them (an enclave or a secure element) | Secure boot under a person's key; a fused device secret readable only by verified boot, which derives DICE keys from it and locks it away; debug closed; a counter in replay-protected storage | Gives up protecting keys from a compromised running kernel, which an enclave would. The kernel is already trusted with them. DICE limits the damage: the device secret never reaches it, and patched software gets new keys |

These changes take effect only when this RFC is accepted. Phase 4's exit criteria themselves are unchanged: a hardware root
of trust holding every key, and theft yielding only ciphertext.

## Proof (Part 1's exit criterion)

On the board:
1. **The inventory is recorded.** Its contents are recorded, minus any key bank's contents.
2. **The generator is in use.** It passes its health tests, and the wallet's sessions run on it.
3. **Machine keys are in use.** The keystore serves keys from a machine seed, and RFC-0032's proof still passes.
4. **A hostile DMA write is refused.** It uses the one DMA master LanternOS can drive without a new driver: the random-number
   block's own DMA, told to write over the kernel.
   - With the fence on, it is refused, and the checker records it.
   - With the fence off, it lands.

   This is RFC-0040's pair of runs, for the IOPMP.

In QEMU, which has no IOPMP or K3 RNG, the system keeps virtio-rng with the same mixing and health tests. Every existing
suite still passes.

## Threat model impact  *(mandatory)*

- **Trust boundaries affected:**
  - Devices LanternOS doesn't drive move from "trusted with all memory" to "trusted with nothing".
  - The random-number device moves from "trusted" to "one of several sources".
- **New assets:**
  - the machine seed, held by the keystore and on disk;
  - the generator's carried seed;
  - the measurement list;
  - in Part 2, the device secret and the owner's signing key.
- **Adversaries considered:**
  - a compromised driver;
  - a malicious or misbehaving device;
  - someone with the disk;
  - in Part 2, someone with the board.
- **Not covered by Part 1:**
  - someone with the board, who can boot other software and read the disk and fuses;
  - the firmware, and the real-time cores' firmware, before boot runs.
- **Not covered at all:** the chip's own correctness; side channels on the key ladder; a debugger before gate 4.
- **Net change to attacker surface:** reduces.

## TCB impact  *(mandatory)*

- **Added:**
  - boot's IOPMP programming and checks, about the size of RFC-0040's IOMMU code;
  - the measurement, a few dozen lines;
  - `k3-rng`'s mixing and tests, outside the kernel, in a confined program, as `rng-driver` is now.
- **The kernel is unchanged,** so RFC-0037's proofs aren't affected.
- **Part 2 adds the firmware chain,** built from source and signed. It is already trusted today, unverified.

## Privacy impact

Positive. Per-machine keys mean one machine's data and identities can't be opened with another's keys, or with the
source. The inventory never records key banks' contents, and the RFC's records leave out the board's serial numbers.

## The three vision questions

1. **Smaller, safer, easier to reason about:** yes. One rule per device, set once, that nothing can loosen until reset. No
   new system calls.
2. **An agent using a capability without being unnecessarily trusted:** yes. Agents get keys and randomness through the
   same capabilities, and the keys now belong to the machine.
3. **One interface for humans and agents:** unchanged.

## Alternatives considered

- **A different board.** None at this price has all of: a documented root of trust, an IOMMU over everything, and `Zkr`.
  The K3 has every piece this design needs, behind fuses. The person who owns the project has chosen to stay with it.
- **A discrete secure element or TPM on the header.** It is reversible, and holds a counter and keys.
  - Against it: with nothing immutable measuring into it, it protects nothing from someone who rewrites the firmware. It
    needs gate 2 anyway.
  - It remains an option for the counter, if neither RPMB works out.
- **Running OP-TEE as an enclave.** It would protect keys from a compromised kernel. But it is a large C TCB in M-mode, on a
  platform whose isolation depends on the same IOPMP this RFC programs. It is a future option, after Part 2.
- **Using SpacemiT's HUK through the TE200 ladder** instead of our own secret.
  - Against it: the vendor writes it, and may keep it.
  - In its favour: it never reaches software. If the inventory shows it's burned, a design could mix both.
- **Fusing first.** It would close the most at once. But mistakes are permanent, and Part 1 is useful without it.

## Prior art

- **Root of trust:** TCG DICE, as used by Caliptra and OpenTitan: a unique secret, a compound identifier per layer, and
  keys that change with the code.
- **Randomness:**
  - NIST SP 800-90B's health tests;
  - Linux's jitter entropy and its mixing of several sources;
  - Android and ChromeOS's verified boot under owner-controlled keys.
- **Device fencing:** IOPMP is the RISC-V standard counterpart of an IOMMU for fixed windows.

## Unresolved questions

Left open by the inventory (see "Progress"):
- **Can a checker block the application cores from the fuse window until reset?** S-mode can program the checkers (see
  "Progress"); whether M2F filters the cores' own accesses is untested. Enabling it can't be undone until reset, and could
  lock boot out of the checkers themselves, so it waits for Part 2's gate 3.
- **What seeds the RNG?** Its raw path isn't reachable from S-mode (see "Progress"). Step 2's mixing doesn't depend on the
  answer.
- **Are the real-time cores running, and does anything need them?** Their memory is PMP-protected from S-mode, so this
  needs another way: their reset and clock registers, or a build without ESOS (Part 2, gate 1).
- **Are banks 1 and 2 blank, or hidden?** They read as zero, but SpacemiT's OP-TEE learns whether the HUK is burned by
  fingerprinting the key ladder, which suggests the hardware hides them.

Before Part 2:
- **How the boot ROM hashes the root key** for ROTPKH: from SpacemiT's tools or documentation, and checked against the
  vendor's signed loader, whose root modulus is recorded.
- **What SP requires,** and whether debug can be reopened.

## Future possibilities

- An enclave on top of Part 2;
- attestation to other devices, through RFC-0035's identities;
- keyed audit and policy logs (stream C) once the counter exists.

## Progress: the inventory on the board

Step 1 ran on the K3 Pico-ITX on 2026-12-21, from the NVMe, writing nothing but one NVMe `IDENTIFY`:

- **The NVMe drive** (a Samsung 960 EVO) has no RPMB: `RPMBS` is 0. The counter needs another home (Part 2).
- **The IOPMP checkers** at `0xf080_0000`–`0xf087_0000` are readable from S-mode. All are off and unlocked: no entry,
  memory-domain or configuration lock. Each has 64 entries at `0xa000`, the layout SpacemiT's OP-TEE expects. HSDMA's
  wasn't reached.
- **The eFuse** is readable from S-mode:
  - the secure-boot bit is clear;
  - the life cycle is CM, nothing burned, and no bank is write-locked;
  - banks 3, 4, 5 and 8–11 are blank;
  - banks 1 and 2 read as zero (possibly hidden, see "Unresolved questions");
  - bank 7, manufacturing data, matches what Linux read.
- **The RNG** is idle: every register reads zero. It doesn't hang.
- **The real-time cores' memory** (`0x1_0020_0000`) faults when read: the firmware's PMP keeps it from S-mode.

The second probe, the same day, made only writes a reset undoes:

- **S-mode can program the IOPMP.** On INT1 (the UFS, USB, SD and Ethernet path) and INT3, both off, entry 0's address
  register took `0x0123_4560` as `0x0123_4400`, and restored. Entries have 4 KiB granularity.
- **The RNG runs, slowly, and only one way.**
  - With its clock on (OP-TEE's values) and started as SpacemiT's driver does, it reports valid output.
  - Over 4,096 reads: 50.4% of bits set and 251 of 256 low bytes seen. But 3,012 reads repeated the word before, in runs up
    to 232: a fresh word appears about one read in four, so the driver must wait for each.
  - Setting `TRNG_LDO_PU` and `TRNG_REG_SEL` has no effect: `TRNG_CTRL` still reads 0. The raw path isn't reachable from
    S-mode.

  Step 2 therefore treats it as an unverifiable source: each word is used only once it differs from the last, and it is
  one input to the mix, never the only one.

So:
- Part 1's fence is buildable.
- Part 2's gates start from a blank chip: nothing a vendor burned constrains them.
- The counter is the open problem.

## Resulting ADRs

None yet.
