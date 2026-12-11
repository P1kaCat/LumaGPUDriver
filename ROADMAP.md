# LumaGPUDriver Roadmap

LumaGPUDriver is the graphics driver of LumaOS, a gaming-first operating
system built from scratch for x86_64.

---

## Project setup
**Status: 🟡 In progress**

- [x] Repository, logo and documentation
- [x] License draft (LumaGPUDriver Source License 1.0)
- [ ] Final license review
- [x] LumaOS licensing exception for the driver (LumaOS `c7db8f1`)

---

## LumaOS kernel prerequisites
**Status: ⚪ Not started**

- [ ] DMA-capable memory allocation
- [ ] MSI/MSI-X interrupts
- [ ] Firmware loading from disk
- [ ] Timers, threads and work queues
- [ ] GPU work submission interface for applications

---

## Shared core
**Status: ⚪ Not started**

- [ ] Card detection and module selection
- [ ] Video memory management
- [ ] GPU job queue
- [ ] Display framework

---

## NVIDIA module (GTX 16 to RTX 50)
**Status: ⚪ Not started**

- [ ] Vendor source import with license check
- [ ] GSP firmware loading
- [ ] First boot on real hardware (Turing or newer card)

---

## AMD and Intel modules
**Status: ⚪ Not started**

---

## Update system
**Status: ⚪ Not started**

- [ ] Vendor release watch
- [ ] Three-way merge and incremental build
- [ ] Automatic tests in LumaOS virtual machines with GPU passthrough
- [ ] Delta packages
- [ ] Nightly and stable channels with automatic rollback
