---
adr: 0045
title: Drivers' devices are confined by the IOMMU, with windows fixed at boot
status: Accepted
date: 2026-12-20
deciders: ["TSC"]
rfc: ../rfcs/0040-iommu-confined-drivers.md
supersedes: []
superseded_by: null
---

# ADR-0045: Drivers' devices are confined by the IOMMU

## Context

LanternOS's drivers were confined programs, but their devices weren't: a driver could have its device read or write any
memory. [RFC-0040](../rfcs/0040-iommu-confined-drivers.md), RFC-0036's stream D, set out to close that with the machine's
RISC-V IOMMU. Its exit criterion passed on the K3 Pico-ITX on 2026-12-20, and this ADR is the durable record.

## Decision

- **Boot programs the IOMMU once,** before any driver runs. Each driver's device gets one window: its driver's 2 MiB DMA
  `Untyped`, mapped to itself. Every other device behind the IOMMU reaches nothing.
- **Nothing changes at run time.** There's no mapping system call and no capability to the IOMMU, its tables or the
  bypass register; the kernel is unchanged.
- **A machine whose IOMMU can't be turned on is refused,** not run unprotected.
- **On the K3, the firmware's boot script takes the disk's PCIe port out of bypass before starting it,** because the bit
  only works if it's cleared before the port starts. Boot checks the bit, and refuses the machine if it's still set. It
  then clears the other ports' bits too.
- **What LanternOS says at boot** follows the machine: the "no IOMMU confinement" limit goes when every device it drives is
  behind the IOMMU, and names those that aren't.

## Consequences

- **Easier:**
  - The NVMe driver and the drive's own firmware are out of the TCB as far as memory goes.
  - The same hostile-driver images prove confinement in QEMU (`scripts/iommu-demo.sh`) and on a board.
- **Harder:**
  - Boot holds about four hundred more lines of trusted code, which run once.
  - A driver that needs to reach other programs' memory directly needs a later RFC: windows are fixed.
  - On the K3, LanternOS depends on three more lines of U-Boot's boot script, on the vendor Linux's boot partition, as it
    already did for being found at all (ADR-0044). Without them it refuses to start rather than run unconfined.
- **Not protected, still:**
  - Devices no IOMMU covers: QEMU's virtio-mmio devices, and the K3's UFS, USB and gigabit Ethernet, which LanternOS
    doesn't drive.
  - Transfers before boot turns the IOMMU on, and refused transfers aren't in the audit log yet.
  - RFC-0036's second tier still isn't met: it needs an IOMMU over every DMA-capable device, trusted entropy and a root of
    trust.
