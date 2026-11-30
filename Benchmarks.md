# Benchmarks

The optional `voxelmc_benchmarks` target measures CPU-only section operations. Build it with:

```sh
cmake --preset linux-release -DVOXELMC_BUILD_BENCHMARKS=ON
cmake --build --preset linux-release --parallel 2
./build/linux-release/voxelmc_benchmarks \
  --benchmark_min_time=0.05s --benchmark_repetitions=5
```

The recorded GCC 14 Release run uses one isolated, uniformly solid 16³ section for meshing, seed 42 for generation, and a uniform section for archive round trips. Median CPU times were about 585 µs reference meshing, 214 µs culled, 199 µs greedy, 151 µs terrain generation, and 59 µs archive encode/decode.

The raw samples and machine details are in [the benchmark record](https://github.com/halal101/VoxelMC/blob/main/docs/performance/headless-gcc14.json), with method and limits in [PERFORMANCE.md](https://github.com/halal101/VoxelMC/blob/main/docs/PERFORMANCE.md).

These microbenchmarks do not measure FPS, GPU work, Android, or real-world streaming. The uniform mesh workload favors greedy merging. Do not treat these times as targets for other machines.
