---
name: my-perf-issue
description: "Fix one performance problem with measurements: baseline, profile, fix, and re-measure, in C++, Rust, CUDA, or Python. Use for 'this is slow', 'why is X slower than Y', or a performance regression. For repeated improvement against a target, use my-hillclimb."
disable-model-invocation: true
---

# Perf issue

You own the measurement story. Tie every fix to a measurement, and don't read source instead of measuring.

1. Capture a baseline. Run the slow case and save its number and a profile: `nsys` and `ncu` for GPU code, and `perf`, VTune, or `py-spy` for CPU code. Vet the baseline, and every later number, with the **my-benchmark-checklist** skill.
2. Find the limiter from the profile, then read the code it points at. Don't claim a performance ceiling before you run it. Try these fixes in order, cheapest first:
   1. Don't do it. Stop work whose result nothing uses, instead of making it cheaper.
   2. Do it, but don't do it again. Cache, hoist out of the loop, or fuse passes so data is read once.
   3. Do it less. Use a smaller problem, fewer iterations, a better algorithm, or lower precision where accuracy allows.
   4. Do it later. Move it off the critical path.
   5. Do it when nobody is waiting. Overlap it: copies with compute, host work with device work, communication with computation.
   6. Do it concurrently. Use more threads, more blocks, SIMD, or more streams.
   7. Do it cheaper. Improve memory access patterns, data layout, occupancy, and instruction mix.

   When an earlier step meets the target, stop.
3. Plan the fix from the profile. Make one change at a time, and measure each one before you try the next. A change that crosses module boundaries gets a short design note first.
4. Capture an after measurement with the same harness and the same settings. Compare the profiles side by side, not only the headline number. A result that is inconclusive, or that measured a different code path, is not a pass. Say so.
5. Check correctness against the reference after the fix, with the same tolerance as the baseline.

**Reply:** the baseline number, the after number, the delta, the limiter before and after, and where the profiles are saved.
