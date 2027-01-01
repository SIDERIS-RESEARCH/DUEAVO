![DUEAVO — Adaptive ray tracing by SIDERIS RESEARCH](docs/assets/dueavo.svg)

[Deutsch](docs/README.de.md) · [Design](docs/design.md) · [Benchmark protocol](docs/benchmarking.md) · [Contributing](CONTRIBUTING.md) · [MIT license](LICENSE)

# DUEAVO

**Where can a renderer trace fewer rays without losing detail in motion?** DUEAVO is a research project exploring a cross-vendor ray tracing injector for games that already use DirectX Raytracing (DXR) or Vulkan ray tracing.

**Status · Design phase.** This repository contains the design and test protocol. There is no installable build, verified game support or measured speedup yet.

## The first experiment

A moving sign appears in both a polished mirror and a rough metal panel. As the camera turns, a pillar blocks the reflected view of the sign. Can the renderer spend fewer rays on the rough panel, keep the mirror sharp and erase the reflection as soon as the sign disappears?

We plan to compare the original renderer, DUEAVO with all changes disabled, and one adaptive sampling method. The comparison includes the time spent deciding where to trace rays and reconstructing the result. A cheaper reflection pass only helps if the **whole frame** gets faster and the image holds up in motion.

## Where DUEAVO fits

DUEAVO would work before reconstruction, where the renderer decides which rays to trace. The goal is to preserve the game's choice of denoiser and upscaler, including native rendering without upscaling.

| Area | Planned scope |
| --- | --- |
| Graphics APIs | DirectX 12 with DXR and Vulkan ray tracing, evaluated separately |
| Hardware | AMD Radeon, NVIDIA GeForce and Intel Arc |
| Reconstruction | Native output, DLSS including Ray Reconstruction, FSR and XeSS |
| Integration | A shared core with profiles for verified render passes. Unknown passes stay unchanged. |

DUEAVO is independent of RedScale, OptiScaler and RRBridge. A future integration with RedScale would be optional.

## Research plan

| Stage | What would demonstrate progress? |
| --- | --- |
| **D001 · Baseline** | Replay the mirror scene and measure the overhead of a pass-through integration. |
| **D002 · Reflections** | Compare one adaptive sampling method against the baseline. Publish frame times and matching image sequences. |
| **D003 · Portability** | Repeat the experiment on a second graphics API and a different GPU vendor. |
| **D004 · Game integration** | Validate a specific game build and document the conditions that restore its original rendering path. |

Start with the [design notes](docs/design.md) or [propose a reproducible experiment](https://github.com/SIDERIS-RESEARCH/DUEAVO/issues/new/choose).

---

**DUEAVO** stands for *Dynamic Unified Engine for Adaptive Visibility Optimization*. A [SIDERIS;RESEARCH](https://github.com/SIDERIS-RESEARCH) project.
