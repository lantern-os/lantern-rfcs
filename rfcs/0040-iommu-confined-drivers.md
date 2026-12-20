---
rfc: 0040
title: IOMMU-confined drivers
status: Draft
authors: ["TheNewAutonomy"]
stewards: ["boot", "kernel", "hal"]
domains: ["boot", "kernel", "hal"]
created: 2026-12-20
updated: 2026-12-20
supersedes: []
superseded_by: null
tracking_issue: null
---

# RFC-0040: IOMMU-confined drivers

> **Draft. Direction agreed 2026-12-20:**
> - Each device gets one window, fixed at boot; nothing is mapped at run time.
> - A machine with an IOMMU that LanternOS can't turn on is refused, not run unprotected.
> - Faults aren't in the audit log yet; that's designed separately.
>
> Nothing here is built.

## Summary

Boot programs the machine's RISC-V IOMMU once, so that each driver's device can reach that driver's own DMA memory and
nothing else, and every other device behind the IOMMU can reach nothing. This is
[RFC-0036](./0036-phase-3-to-phase-4-transition.md)'s stream **D**. The tables never change after boot, so the kernel gains
no system call.

## Motivation

LanternOS's drivers are confined programs, but their devices aren't. A driver writes physical addresses into its device's
queues, and nothing checks them: a compromised NVMe driver, or a malicious drive, can read every key and overwrite the
kernel. It is the largest hole in "no ambient authority", and
[RFC-0023](./0023-hardware-key-custody-in-phase-4.md)'s "DMA" and "Driver isolation" rows.

## What the hardware has

Checked on the K3 Pico-ITX, 2026-12-20, by reading its registers and SpacemiT's manual and Linux driver:

- **The IOMMU** at `0xc0f0_0000` reports the ratified RISC-V IOMMU specification, version 1.0: first-stage Sv39 and Sv48,
  second-stage Sv39x4 and Sv48x4, `Svpbmt`, flat MSI tables (so device contexts are 64 bytes), ATS, 44-bit physical
  addresses, and wired or message interrupts. It doesn't set accessed and dirty bits itself.
- **It's off.** `ddtp` is 0. Bits 5, 6 and 7 of `PCIE_SUBSYS_MGMT` (`0xd428_29d8`) bypass it for PCIe ports A, B and C.
  They're set at reset, and neither the firmware nor the vendor's Linux clears them.
- **What it covers:**

  | Device | Port | Covered? |
  |---|---|---|
  | NVMe | A | Yes: every source agrees |
  | 10 Gb Ethernet | C | Probably: it has a bypass bit, a device-tree mapping and driver support, but the manual's feature list names A, B and E |
  | Wi-Fi | E | Probably not: only that feature list says so |
  | UFS, USB, the gigabit Ethernet | not on PCIe | No |

- **Its clock** is the one port A's bus interface uses, with no gate of its own.
- **Device ids** are the PCI requester id, plus `0x1_0000` times the port's number, per the tree's `iommu-map`.

QEMU's `virt` has a standard one too (`iommu-sys=on`), covering its PCI bus but not virtio-mmio devices.

## Design

### 1. One fixed window per device

Each driver already gets one DMA `Untyped` from boot: 2 MiB, aligned, for the life of the system. Boot builds, for its
device, a first-stage Sv39 table with a single 2 MiB leaf mapping that range to itself, readable and writable, with the
accessed and dirty bits set in advance.

- **Addresses don't change:** a device address equals a physical address, so no driver changes.
- **Nothing is mapped at run time,** so there's no mapping system call, no invalidation protocol, and no new capability. The
  DMA `Untyped` is still the authority: the window is exactly what it can retype.

### 2. Everything else is refused

The device directory has a valid entry for each driver's device only. Any other device id faults. Address translation
services stay disabled in each entry, so a device can't present an address as already translated. The interrupt controllers
aren't in any window, so a device can't forge another's interrupt by writing to them; the NVMe driver uses a wired line or
polls.

### 3. Turning it on, in order

1. Clear bus mastering on every PCI function boot can reach, so nothing starts a transfer meanwhile.
2. Write the tables, and flush them from the caches: the CPU writes them cached, and the K3's bus doesn't snoop. They're
   read-only from here, so it's needed once.
3. Point `ddtp` at the directory, wait for it to settle, and invalidate the IOMMU's caches.
4. On the K3, clear the bypass bits of all three ports, and read them back.
5. Enable bus mastering for the disk alone.

If any step fails, boot stops before starting a driver. A machine with an IOMMU that LanternOS can't use is refused, not run
unprotected.

### 4. Nobody can undo it

The IOMMU's registers, the bypass register's page, and the tables are never given to any program: no capability to them is
made. After boot, no running code uses them.

### 5. What LanternOS says

RFC-0039's fixed "no IOMMU confinement" line becomes a check of this machine:

- every device LanternOS drives is behind the IOMMU: the limit isn't listed;
- some aren't, as virtio-mmio devices in QEMU never are: the line names them;
- there's no IOMMU: as today.

It still doesn't claim RFC-0036's second tier, which needs an IOMMU over *every* DMA-capable device. The UFS, USB and
gigabit Ethernet aren't covered, though LanternOS drives none of them.

### 6. Where the code goes

A new `lantern-boot/src/iommu.rs`, beside `designware.rs`: the tables as pure functions with host tests, and one short
routine that writes registers. `platform.rs` reads the IOMMU's node and each host's `iommu-map`. The K3's node is marked
`disabled` in its tree; boot uses it anyway, matching on `spacemit,k3-iommu` exactly.

## Proof

- **Host tests:** the table builder maps the window and nothing beside it, for every device id of the fixtures.
- **In QEMU, then on the board:** a test image whose NVMe driver deliberately asks its device to write outside its window.
  - With the IOMMU, the write doesn't land, the IOMMU records a fault with that device's id and address, and the system
    keeps running.
  - The same image with the IOMMU off shows the write landing. Without that, the test could pass for the wrong reason.
- **Every existing suite** still passes, with and without the IOMMU.

## Exit criterion

On the K3 Pico-ITX: the hostile-driver test is refused and recorded as above; RFC-0032's proof still passes through
`board-run.sh`; and the system states its disk is confined.

## Limits accepted

- **A driver that needs to reach other programs' memory directly** needs a later RFC: windows don't change after boot.
- **No fault log.** A refused transfer reaches the driver as a failed or timed-out request, and only the test image reads the
  IOMMU's fault queue. Recording faults in the audit log needs a program to hold part of the IOMMU's registers.

## Threat model impact  *(mandatory)*

- **Trust boundaries affected:** a driver, and its device, move from "trusted with all memory" to "trusted with its own DMA
  memory", for devices behind the IOMMU.
- **New assets introduced and who can reach them:** the IOMMU's tables and registers: boot only.
- **New adversary capabilities, if any:** none.
- **Not covered:**
  - A hostile disk can still return wrong data. The store's encryption and packages' signatures cover that.
  - Devices the IOMMU doesn't reach, and the SoC's own controllers and firmware cores.
  - Transfers before boot turns the IOMMU on. The firmware leaves devices able to master the bus: stream B.
  - The chip itself: that the bypass bit does what the manual says is tested here, not proved.
- **Net change to attacker surface:** reduces.

## TCB impact  *(mandatory)*

- **Added to the TCB:** a few hundred lines of Rust in boot, estimated, which run once. They can't live outside it: whoever
  programs the IOMMU can grant any device all memory.
- **Dependencies:** none. The kernel is unchanged, so RFC-0037's proofs aren't affected.
- **Removed from it, in effect:** the NVMe driver and the drive's own firmware, as far as memory is concerned.

## Privacy impact

None.

## The three vision questions

1. **Smaller, safer, easier to reason about:** yes. The rule is one line: a device reaches its driver's DMA memory.
2. **An agent using a capability without being unnecessarily trusted:** yes, indirectly: storage no longer depends on trusting
   a driver with everything.
3. **One interface for humans and agents:** unchanged.

## Alternatives considered

- **A mapping system call, as seL4 has.** It's more general, but it adds kernel code, invalidation and revocation paths, and
  proofs, for a flexibility no driver needs.
- **A user-space IOMMU server.** It would be as trusted as the kernel, with more code than the fixed tables.
- **Second-stage translation.** It would work equally well; first-stage tables have the format the kernel already builds.
- **Copying through buffers the kernel checks.** It can't help: the device, not the driver, makes the access.
- **Doing nothing.** The hole stays open, and Phase 4 can't be finished.

## Prior art

seL4 exposes IOMMU page tables as capabilities. Linux maps each buffer as it's used, and its history shows how costly and
error-prone invalidation is. Fixed windows follow static-partitioning hypervisors, which give each device one map at boot.

## Unresolved questions

- **Does port C really go through the IOMMU?** It can be tested once LanternOS drives the 10 Gb Ethernet.
- **Does the K3's IOMMU read its tables coherently?** The design doesn't depend on it.
- **Does U-Boot leave other devices transferring,** such as USB or the display, when LanternOS starts? They aren't covered by
  the IOMMU, and should at least be listed.

## Future possibilities

Faults in the audit log; a window per network card; moving the first moments of boot under protection with stream B.

## Resulting ADRs

To be written when this RFC is accepted.
