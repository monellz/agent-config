---
name: my-benchmark-checklist
description: "Vet a perf measurement (limiter, tuning, hardware limits, correctness, repeatability, relevance, and whether the work happened) before you report or act on it. Covers CPU and GPU code in C++, Rust, CUDA, and Python. Use when you run a benchmark or report a speedup or regression you measured."
disable-model-invocation: true
---

# Benchmark checklist

Use this when you produce a performance number: a kernel's before and after, a regression claim, a hillclimb harness, or a library, compiler, or config choice. Answer each question with evidence from a run, not a guess about the code.

For a quick ballpark the user asked for, one run is enough. Still check questions 4 and 7, and say that it is one run. Skip the rest unless that run looks wrong. A choice between options is never a ballpark.

## Before you run anything

- Write down the claim you expect to make, in the words you would ship ("the fused kernel is 1.4x faster than cuBLAS + elementwise at M=N=K=8192 in BF16 on H100"). The questions test that sentence.
- Read the measurement code. Note what it times, what it counts, and what it leaves out, such as warmup, data transfer, and allocation.
- Check that the machine is quiet. Run `uptime` and `nproc` for the CPU. Run `nvidia-smi` for other processes on the GPU, its clocks, its power state, and its temperature. If you cannot stop other work, interleave the sides so both see the same noise, and say so in the report.

## The questions

1. **Why not double?** Name the limiter. Profile in a run you do not report, because profilers slow the work down. On the CPU, use `perf stat` and `perf record`, VTune, or `py-spy` for Python. On the GPU, use `nsys` for the timeline (launch gaps, copies, host overhead, idle time) and `ncu` for one kernel (memory and compute throughput against the peak, occupancy, stall reasons). Place the kernel on the roofline: is it bound by memory bandwidth, by compute, or by latency? If a change did not move the number, the limiter explains why, so find it before you call the change useless.
2. **Was it tuned?** Build every side the way production builds it: `-O3` and the target `-march` or `-arch=sm_XX`, `cargo build --release`, no `-G` or debug asserts, and the same compiler, CUDA, and library versions. Run every side with the same thread count (`OMP_NUM_THREADS`, Rayon pool size), the same pinning (`taskset`, `numactl`, `OMP_PROC_BIND`), and the same NUMA placement. Give both sides the same tuning effort: block sizes, tile shapes, and autotuner budget. Compare against the vendor library (cuBLAS, cuDNN, MKL, oneDNN) when one does the same work. If one side runs on defaults, you compared configurations, not implementations. Tune it and measure again before you pick a winner.
3. **Did it break limits?** Do the arithmetic. Count the FLOPs and the bytes the work must move, then divide by the time. Compare the result with the hardware peaks: FLOP/s for that data type and unit (tensor cores or not), and bandwidth for DRAM or HBM, L2, PCIe, and NVLink. A result above the peak measured something other than the work, such as data that stayed in cache, a wrong FLOP count, or skipped work. Removing a piece that takes 10% of the run can make the run at most about 11% faster.
4. **Is it correct?** Compare the output with a trusted reference, such as a CPU implementation, the vendor library, or the old version. Use a tolerance that fits the data type, and check for NaN and Inf. Check for errors after every launch with `cudaGetLastError`, or a checked wrapper. Run `compute-sanitizer` once, outside the timed runs. A kernel that failed to launch, or that returns early, is very fast.
5. **Does it reproduce?** Discard warmup iterations. JIT compilation, autotuning, lazy module loading, page faults, and GPU clock ramp-up all land in the first runs. Then run each side at least 5 times, alternating A, B, A, B, so drift and thermal throttling favor neither. Report the median and the range. A gap smaller than the run-to-run spread is no measurable difference. On long runs, watch the GPU clocks and temperature for throttling.
6. **Does it matter?** Next to any kernel result, measure the end-to-end path a user waits on: a training step, an inference request, or the full solver run. Use realistic sizes, not only powers of two, and realistic batch sizes. Report the kernel result as a share of the whole. A kernel that takes 5% of a step can make the step at most 5% faster.
7. **Did it even happen?** Confirm the work ran inside the timed region. GPU launches are asynchronous, so a host timer without `cudaDeviceSynchronize` or `torch.cuda.synchronize()` measures only the launch. Use CUDA events, or synchronize before you stop the timer. JAX needs `block_until_ready()`. Compilers delete work whose result nothing reads, so consume the result, or use `benchmark::DoNotOptimize` or `std::hint::black_box`. If you mean to measure cold data, flush the caches between iterations. Otherwise every iteration after the first reads warm L2.

## Report

- Lead with the verdict: faster, slower, no measurable difference, or inconclusive.
- Give the number with its unit, the run count, the range, the limiter, and the share of the hardware peak. For example: "1.92 ms to 1.37 ms, median of 7 runs per side, range 1.35 to 1.40 ms after, 71% of HBM bandwidth, memory-bound."
- Name the hardware, the clocks if you locked them, and the compiler and library versions.
- Call the verdict inconclusive when you claim a difference but cannot name the limiter, when a side ran untuned, or when you could not check questions 4 and 7. Name the gap.
- Keep a PR body to one primary number. Put the runs, range, and profiler evidence in a linked notes file.

## Related skills

- The **my-perf-issue** skill vets its baseline with this checklist before it plans a fix, and vets every number after that.
- The **my-hillclimb** skill vets its harness with this checklist before it freezes the harness.
