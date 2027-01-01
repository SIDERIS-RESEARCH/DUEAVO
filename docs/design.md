[DUEAVO](../README.md) / Design

# Deciding where to trace reflection rays

A bright sign moves behind a pillar **in the reflection**. Before the occlusion, a rough panel may tolerate a lower sampling rate. At the moving boundary, old samples can leave a bright trail. A useful policy has to distinguish those regions cheaply enough to save time overall.

This is a proposed design. The first experiment belongs in a controlled renderer with known buffers, deterministic motion and an unmodified comparison path.

## What a profile must establish

A graphics API can describe a dispatch without identifying what the game uses it for. A profile connects a specific renderer build and pass to the information needed for a sampling decision.

| Question | Required evidence |
| --- | --- |
| What does the pass compute? | A separately identifiable reflection signal and a known mapping from samples to output pixels. |
| Can we change the sample count? | A verified way to choose the samples **before** tracing and produce defined values for every output the next pass reads. |
| Can we reuse history? | Known motion vector direction, depth convention, jitter, exposure, material boundaries and reset events. |
| What consumes the result? | The next pass's formats, resource states, synchronization and requirements for valid hit and miss data. |

If any required information is missing, keep the original pass. Resizing a dispatch alone could leave pixels unwritten. A loaded reconstruction library alone cannot establish that an earlier reflection pass is controllable.

## Proposed decision path

1. **Identify the pass.** Match a known profile, check input dimensions and verify that the required buffers are available.
2. **Estimate change.** Use roughness, depth discontinuities and reprojected history to identify stable regions. Use the original sampling rate for new surfaces, uncertain motion and sharp reflections.
3. **Choose samples.** Test one reduced sampling pattern on stable, rough regions. Record how many rays the candidate actually traces.
4. **Reconstruct and hand off.** Fill the reflection signal in the format expected by the renderer. Preserve the game's denoiser and upscaler settings.
5. **Recover.** Invalidate history on camera cuts or resolution changes. Return to the original path when a profile no longer matches.

## API boundaries

DXR shader dispatches, inline ray queries and Vulkan ray tracing need separate validation. The first profile should cover just one known pass. The shared policy can operate on its inputs only after each backend demonstrates that it supplies equivalent data.

For API details, see Microsoft's [DispatchRays reference](https://learn.microsoft.com/en-us/windows/win32/api/d3d12/nf-d3d12-id3d12graphicscommandlist4-dispatchrays), [DXR 1.1 overview](https://devblogs.microsoft.com/directx/dxr-1-1/) and the Khronos [Vulkan ray tracing guide](https://docs.vulkan.org/guide/latest/extensions/ray_tracing.html).

## What would rule out a change?

Reject a candidate for the tested scene if a reflection disappears, an edge leaves a visible trail or missing samples reach the next pass. If fewer rays leave the full frame unchanged or slower, report that outcome alongside the pass timings. The [benchmark protocol](benchmarking.md) separates integration overhead from the benefit of the sampling change.
