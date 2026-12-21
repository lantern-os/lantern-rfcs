# Architecture Decision Records (ADRs)

An **ADR** captures a single architectural decision, its context, and its consequences.
ADRs are the project's long-term memory: they let a contributor years from now understand
*why* the system is the way it is, without archaeology through chat logs.

## Rules

1. **Append-only.** Once an ADR is `Accepted`, its substance is not edited. To change a
   decision, write a new ADR that **supersedes** the old one and update both
   `superseded_by`/`supersedes` links.
2. **One decision per ADR.** Keep them small and focused.
3. **Numbered sequentially.** `NNNN-short-title.md`.
4. **Linked to its origin.** If an ADR came from an RFC, link it. Standalone ADRs are
   allowed for decisions too small to need an RFC.

## Status values

`Proposed` → `Accepted` → (`Superseded` | `Deprecated`). `Rejected` is also recorded.

## Format

```
---
adr: NNNN
title: <decision>
status: Accepted
date: YYYY-MM-DD
deciders: [...]
rfc: <link or null>
supersedes: []
superseded_by: null
---

# ADR-NNNN: <decision>

## Context
The forces at play: technical, principle-driven, and practical.

## Decision
The position we are taking, stated plainly.

## Consequences
What becomes easier, what becomes harder, what we are now committed to.
```

## Index

| # | Decision | Status |
| --- | --- | --- |
| [0001](./0001-rust-as-primary-language.md) | Rust is the primary implementation language | Accepted |
| [0002](./0002-riscv-target-isa.md) | RISC-V is the long-term target ISA | Accepted |
| [0003](./0003-wasm-as-portable-app-abi.md) | WebAssembly is the portable application ABI | Accepted |
| [0004](./0004-kernel-responsibilities-and-tcb-boundary.md) | Kernel responsibility list and the TCB boundary | Accepted |
| [0005](./0005-object-capabilities-as-universal-authority-model.md) | Object capabilities as the universal authority model | Accepted |
| [0006](./0006-three-layer-capability-structure.md) | Three-layer capability structure — kernel / service / sealed | Accepted |
| [0007](./0007-phase-0-complete-phase-1-opened.md) | Phase 0 complete; Phase 1 (microkernel prototype) opened | Accepted |
| [0008](./0008-kernel-syscall-ipc-abi.md) | Kernel syscall/IPC ABI — capability invocation, message registers, IPC buffer | Accepted |
| [0009](./0009-phase1-scheduling-context-model.md) | Phase 1 scheduling-context model — MCS-shaped object, simplified semantics | Accepted |
| [0010](./0010-kernel-concurrency-model.md) | Kernel concurrency model — single-stack, run-to-completion (Phase 1) | Accepted |
| [0011](./0011-cryptographic-primitive-set.md) | Cryptographic primitive set (Phase 1) | Accepted |
| [0012](./0012-vspace-frame-capabilities-and-elf-loader.md) | VSpace/Frame capabilities and a minimal ELF loader | Accepted |
| [0013](./0013-ipc-latency-benchmark.md) | IPC latency benchmark — methodology, Phase 1 target, and a known QEMU-only bug | Accepted |
| [0014](./0014-phase-1-complete-phase-2-opened.md) | Phase 1 complete; Phase 2 (capability runtime & first services) opened | Accepted |
| [0015](./0015-sealed-capability-token-format.md) | Sealed capabilities — macaroon-style BLAKE3-keyed-MAC token format | Accepted |
| [0016](./0016-monotonic-clock-primitive.md) | A monotonic clock read primitive for lantern-hal | Accepted |
| [0017](./0017-wasm-engine-selection-and-aot-strategy.md) | Wasm engine selection and AOT execution strategy for lantern-runtime | Accepted |
| [0018](./0018-wit-handle-capability-mapping.md) | WIT-handle ⇄ capability mapping — resource-scoped vs link-scoped, first two interfaces | Accepted |
| [0019](./0019-filesystem-wit-interface.md) | Capability-scoped filesystem WIT interface — custom `lantern:host/filesystem`, no paths | Accepted |
| [0020](./0020-capability-manifest-format.md) | The lantern-sdk capability manifest format — TOML, abstract roles, combined-digest signing | Accepted |
| [0021](./0021-phase-2-complete-phase-3-opened.md) | Phase 2 complete; Phase 3 (privacy, identity, networking, and AI) opened | Accepted |
| [0022](./0022-confined-service-model-and-call-transport.md) | Confined-service model and the badged-endpoint + shared-memory call transport | Accepted |
| [0023](./0023-wasmtime-no-std-pulley-hosting.md) | Hosting Wasmtime on riscv64 — `no_std` + the Pulley interpreter and the custom-platform contract | Accepted |
| [0024](./0024-confined-service-call-protocol.md) | The confined-service call protocol — shared-`Frame` framing, keystore and store wire formats | Accepted |
| [0025](./0025-launch-binder.md) | The launch binder v0 — a confined binder as the sole holder of grant-request authority | Accepted |
| [0026](./0026-grant-ledger-and-revocation.md) | The grant ledger and revocation v0 — service-side revocation through a confined binder | Accepted |
| [0027](./0027-persistent-revocation-store.md) | The persistent policy store v0 — a narrow-only revocation log on flash, in a confined service | Accepted |
| [0028](./0028-hardware-key-custody-in-phase-4.md) | Hardware-backed key custody belongs in Phase 4, with a checklist so it isn't lost | Accepted |
| [0029](./0029-audit-log.md) | The audit log v0 — a hash-chained record of the launch binder's decisions | Accepted |
| [0030](./0030-audit-log-service-operations.md) | The audit log v1 — every use of a grant, recorded by the service before it acts | Accepted |
| [0031](./0031-interrupt-delivery-timer-and-idle.md) | Interrupt delivery, a preemption timer and an idle loop | Accepted |
| [0032](./0032-trusted-path-and-consent.md) | The trusted path and consent v0 — a person decides each grant, at a console only the shell can reach | Accepted |
| [0033](./0033-deadlines-and-a-capability-clock.md) | Deadlines and a capability-gated clock | Accepted |
| [0034](./0034-process-lifecycle-faults-and-reclamation.md) | Process lifecycle — building a process from user space, contained faults, and `Reset` | Accepted |
| [0035](./0035-a-confined-launcher.md) | A confined launcher — apps a person starts, from signed packages, after boot | Accepted |
| [0036](./0036-storage-a-block-driver-and-the-store-on-disk.md) | Storage — a confined block driver, and packages and the encrypted store on a disk | Accepted |
| [0037](./0037-installing-a-bootable-disk.md) | Installing — a disk a machine boots from, through UEFI | Accepted |
| [0038](./0038-provenance-for-data-at-rest.md) | Provenance for data at rest — who wrote each file, kept with the file | Accepted |
| [0039](./0039-local-inference-and-a-file-assistant.md) | Local inference and a file assistant — a model behind a capability, and an agent that only has what it's granted | Accepted |
| [0040](./0040-pairwise-network-identities.md) | Pairwise network identities — an identity per context, over an encrypted channel, that no two contexts can link | Accepted |
| [0041](./0041-phase-3-complete-phase-4-opened.md) | Phase 3 complete; Phase 4 (hardware and assurance) opened | Accepted |
| [0042](./0042-kani-proofs-of-the-kernel.md) | Kani proofs of the kernel's capability and IPC paths, within stated bounds | Accepted |
| [0043](./0043-signed-models-and-kept-audit-history.md) | Signed model packages, and audit history kept in a sealed archive before it's retired | Accepted |
| [0044](./0044-bring-up-on-the-k3-pico-itx.md) | LanternOS runs on the Banana Pi K3 Pico-ITX, reading its machine from the device tree | Accepted |
| [0045](./0045-iommu-confined-drivers.md) | Drivers' devices are confined by the IOMMU, with windows fixed at boot | Accepted |
