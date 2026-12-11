# LumaGPUDriver architecture

This document describes the planned design. Nothing below is implemented yet.

## Overview

LumaGPUDriver is one driver with a shared core and one module per vendor.

| Part | Role |
|---|---|
| Shared core | LumaOS kernel interface, card detection, interrupts, video memory, GPU job queue, display framework, power, graphics APIs for applications |
| NVIDIA module | GeForce GTX 16 to RTX 50 (Turing and newer), GSP firmware protocol |
| AMD module | Radeon cards, AMD firmware |
| Intel module | Intel graphics, Intel firmware |

## Vendor sources

Each vendor module starts from the vendor's own published open source
drivers. Only files whose license allows combination with this project are
imported; see [LICENSING.md](LICENSING.md). Imported code lives under
`vendor/` exactly as published. LumaOS-specific changes live in a separate
adaptation layer, or as recorded patches.

Firmware is loaded from disk and shipped unchanged. The NVIDIA module and
its GSP firmware must use exactly matching versions.

## Requirements on LumaOS

The driver needs from the LumaOS kernel:

- memory suitable for direct transfers between the card and RAM (DMA);
- modern interrupts (MSI/MSI-X);
- firmware loading from disk;
- timers, threads and work queues;
- an interface for applications to submit GPU work.

User-space graphics APIs need a complete C library and threads.

## Updates by differences

1. Watch new vendor releases.
2. Merge each release as a three-way difference: previous vendor version,
   new vendor version, and the LumaOS layer.
3. Rebuild only what changed and run the tests on the affected parts.
4. Publish a delta package.

If a vendor change cannot be merged automatically, no build is published and
the previous version stays in place.

## Release channels

- **Nightly**: built automatically, enabled by choice. Installs
  automatically, rolls back automatically if the display does not start, and
  sends bug reports only with the user's consent.
- **Stable**: a nightly build is promoted after about seven days without a
  new crash or a performance regression on each card family.
