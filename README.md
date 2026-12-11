<p align="center">
  <img src="assets/logo.png" alt="LumaGPUDriver logo" width="220">
</p>

# LumaGPUDriver

LumaGPUDriver is the graphics driver of [LumaOS](https://github.com/P1kaCat/LumaOS),
a gaming-first x86-64 operating system. The goal is one driver for NVIDIA,
AMD and Intel graphics cards, with performance as the first priority.

The project is at the design stage. No driver code is published yet. See the
[roadmap](ROADMAP.md) for the current status.

## Design

- **One driver, one module per vendor.** A shared core handles the LumaOS
  kernel interface, video memory, the GPU job queue, display, power and the
  graphics APIs. Each vendor module programs its own hardware and talks to its
  own firmware.
- **Supported hardware, first target.** NVIDIA GeForce GTX 16 to RTX 50 series
  (Turing and newer). AMD and Intel modules follow.
- **Vendor sources.** Each module starts from the vendor's own published open
  source drivers, used under their licenses. Vendor firmware ships unchanged.
- **Updates by differences.** Vendor code is kept apart from the LumaOS
  adaptation layer. A new vendor release is merged as a difference, only the
  changed parts are rebuilt, and users download only what changed.
- **Release channels.** A nightly channel, enabled by choice, with automatic
  bug reports, and a stable channel promoted automatically from nightly builds.

See [ARCHITECTURE.md](ARCHITECTURE.md) for details.

## License

LumaGPUDriver is source-available under the
[LumaGPUDriver Source License](LICENSE). You may read, build and modify the
code. Modified versions may only be published as a fork of the official
repository on GitHub. This is not an open source license.

Copyright (c) 2026 Kyllian / P1kaCat.

Third-party code keeps its own license. See [licensing notes](LICENSING.md)
and the [project identity policy](TRADEMARKS.md).
