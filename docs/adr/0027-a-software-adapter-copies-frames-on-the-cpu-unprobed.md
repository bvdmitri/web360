# ADR 0027: A software adapter copies frames on the CPU without the import check

Status: accepted (2026-12-13); amends ADR 0022

## Context

ADR 0022's check (`canImportFrames`) imports a small frame on a spare device to learn whether a
browser can hand decoded frames to WebGPU. In headless Linux Chromium on SwiftShader the import
fails, and the failure is not confined to the spare device: every other live device in the same
renderer is destroyed with it ("Device was destroyed", then the next read back fails with "A valid
external Instance reference no longer exists"). Measured in headless Linux Chromium 1.63 with
`--use-angle=swiftshader --enable-unsafe-swiftshader --enable-unsafe-webgpu`: a device reading back
1080p frames in one worker was destroyed in 4 of 4 runs when a second worker on the page ran the
check, and survived 4 of 4 runs when the second worker opened a device without it.

Each realm (a page, a worker) has its own `navigator.gpu`, so each runs the check once. An app with
a viewer on the page and a reframer or tile renderer in workers runs it several times, and the
last one destroys the devices the others are rendering on.

SwiftShader reports itself as a software adapter: `info.isFallbackAdapter` is `true` and
`info.architecture` is `swiftshader`, in headless Chromium on Linux and on macOS alike.

## Decision

- `canImportFrames` answers no for a software adapter (`info.isFallbackAdapter`) without opening
  the spare device or importing anything (`packages/web360/src/copier.ts`). Its devices copy frames
  on the CPU (`cpuFrameCopier`).
- Every other adapter keeps ADR 0022's check.

## Consequences

- A page's devices survive another realm's check on a software adapter.
- A software adapter copies each frame through memory even where importing would work (headless
  macOS Chromium on SwiftShader); a software adapter is slow either way, and the CPU copy is
  correct everywhere.
- A hardware adapter whose import fails still loses the devices fetched before the check, as ADR
  0022 describes; no such adapter is known.
