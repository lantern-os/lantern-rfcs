---
adr: 0044
title: LanternOS runs on the Banana Pi K3 Pico-ITX, reading its machine from the device tree
status: Accepted
date: 2026-12-19
deciders: ["TSC"]
rfc: ../rfcs/0039-bring-up-on-the-k3-pico-itx.md
supersedes: []
superseded_by: null
---

# ADR-0044: LanternOS runs on the Banana Pi K3 Pico-ITX

## Context

Until Phase 4, LanternOS ran only on QEMU's `virt` machine, and its addresses, boot hart, interrupt controller and timer
rate were that machine's, as constants. [RFC-0039](../rfcs/0039-bring-up-on-the-k3-pico-itx.md) set out to run it on a real
board. Its exit criterion passed on the board on 2026-12-19, and this ADR is the durable record.

## Decision

- **The machine comes from the device tree,** not from constants or a per-board build: RAM, reservations, timer, console,
  interrupt controller (PLIC or AIA), disk buses and ISA extensions. The tree is untrusted input.
- **One image for every machine:** a static position-independent kernel, started on whichever hart the firmware picks.
  It's single-hart still.
- **Boot sets up the PCIe host,** ECAM or the K3's DesignWare one, and gives the confined NVMe driver its registers. It
  trains no link: it uses the one the firmware left up.
- **DMA frames are mapped uncached** where the CPU has `Svpbmt`. A machine whose DMA isn't coherent, and which lacks that
  or `Zicbom`, is refused.
- **The vendor firmware stays,** and is trusted. Nothing writes the board's eFuses.
- **LanternOS states its hardware tier at boot** (RFC-0036), and the limits that are still software-only.

## Consequences

- **Easier:**
  - Another RISC-V board needs drivers for what's new on it, not a fork.
  - The same runner proves the same behaviour in QEMU and on a board.
- **Harder:**
  - Boot holds about a hundred more lines of trusted code for the DesignWare host.
  - QEMU can't show every hardware fault. It ignores the UART bit that stopped the K3's console from receiving, and it
    models no caches. Changes to drivers, interrupts or DMA need a run on the board.
- **On this board, still:**
  - U-Boot doesn't look for LanternOS by itself: two settings in `env_k3.txt`, on the vendor Linux's boot partition, send
    it to the NVMe's loader, and it loads the device tree from that partition too. So the onboard UFS must keep it.
- **Not protected, still:** a device can reach all memory (no IOMMU confinement: stream D, next); there's no trusted
  entropy; and no hardware root of trust holds the keys, verifies the boot chain or prevents rollback (stream B).
  RFC-0023's checklist keeps every row open.
