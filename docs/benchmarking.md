[DUEAVO](../README.md) / Benchmarking

# Measuring a ray tracing change

This protocol describes the first planned comparison. The question is whether a change reduces complete frame time at comparable image quality, including the cost of running DUEAVO.

## 1. Set up three runs

| Run | Configuration | What it measures |
| --- | --- | --- |
| A · Baseline | Original renderer with DUEAVO absent | Cost and image quality before integration |
| B · Pass-through | DUEAVO loaded with all optimizations disabled | Overhead of the integration |
| C · Candidate | Same as B with one optimization enabled | Effect of the change |

Use the same timing instrumentation in all three runs. Turn off frame generation, dynamic resolution, VSync and frame caps. Fix the internal and output resolutions, ray tracing settings, upscaler, denoiser and exposure. Record any setting the renderer controls automatically.

## 2. Replay the same scene

Choose a repeatable camera path with a stationary interval, a slow pan and a fast turn that reveals previously hidden surfaces. Include moving objects, a bright reflection and a rough surface. Match simulation time, random seeds and camera jitter by frame index. Reset temporal history at the same point and replay the same warm-up sequence.

For a first test, warm up for 128 frames and measure 768 frames per run. Use all six orders of A, B and C once each to balance ordering effects. Keep every measured frame, including spikes. Document interruptions and retain the original data if a run needs repeating.

## 3. Check images in motion

Capture images separately from timing runs. Compare B against A first. Investigate any unexpected change before judging C. Compare C against A at matching frame indices, both as stills and in motion. Look for lost reflections, unstable edges, trails behind moving objects and flicker in stationary areas. If available, use a high-sample render as a separate quality reference. Keep it outside the timing window.

## 4. Report the result

Report median and P99 times in milliseconds for each run. Sort frame times in ascending order and use the values at one-based ranks `ceil(0.50 × n)` and `ceil(0.99 × n)`. Separate elapsed frame intervals, CPU work, full-frame GPU time and individual GPU passes. Overlapping passes cannot be summed reliably.

For each round, report **B − A** as overhead, **B − C** as optimization savings and **A − C** as net savings. Show variation across rounds and flag any quality regression or P99 increase.

Include the commit, build options, hardware, driver, OS, graphics API, scene, replay settings, per-frame data and image comparisons. Label synthetic results explicitly and limit conclusions to the tested configuration.
