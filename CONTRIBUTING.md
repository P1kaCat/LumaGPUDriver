# Contributing to LumaGPUDriver

LumaGPUDriver is the graphics driver of LumaOS, a gaming-first operating
system. The project is at the design stage.

## Contributing code

When contributing code:

1. Keep changes focused and easy to review.
2. Keep vendor code and the LumaOS adaptation layer apart, so new vendor
   releases can be merged as differences.
3. Do not modify imported vendor files in place unless the change is
   recorded as a patch against the vendor version.
4. Avoid introducing unnecessary dependencies.
5. Report the performance impact of changes that touch rendering, memory or
   scheduling.
6. Update the relevant documentation when architecture or behavior changes.

## Contribution licensing

Contributions are accepted under the terms of section 4 of the
[LumaGPUDriver Source License](LICENSE). Submit only material you have the
right to contribute.

When including third-party material, identify its origin, version and license
in the pull request and keep its notices. Never submit code obtained by
translating or decompiling a proprietary driver.

## Commit guidelines

Use short, descriptive commit messages. Examples:

```text
feat: add NVIDIA firmware loader
fix: release DMA buffers on device removal
docs: describe the vendor update process
vendor: update amdgpu to <version>
```

## Pull requests

A good pull request should explain:

- What changed
- Why it changed
- How it was tested, and on which graphics card
- Any known limitations or follow-up work

## Reporting bugs

When reporting a bug, include:

- Graphics card model
- LumaOS and LumaGPUDriver versions, and the channel (nightly or stable)
- Exact reproduction steps
- Relevant logs or crash information
