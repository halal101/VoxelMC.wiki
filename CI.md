# Testing and CI

Run the local Linux suite:

```sh
cmake --preset linux-debug
cmake --build --preset linux-debug --parallel 4
ctest --preset linux-debug
python3 scripts/check_format.py
```

CMake presets also cover Linux Release, AddressSanitizer, UndefinedBehaviorSanitizer, ThreadSanitizer, and Windows Debug/Release. GoogleTest exercises lifecycle, config parsing, worker scheduling, coordinate bounds, packed storage, generation, chunk revisions, meshing, archive corruption, and file replacement. A CTest integration check runs the world demo.

GitHub Actions checks Linux Debug, Release, ASan, UBSan, Windows Debug, formatting, and clang-tidy analysis. The first merged milestone run passed all seven jobs; Windows ran all 30 tests and the headless smoke check. See [the successful workflow](https://github.com/halal101/VoxelMC/actions/runs/46443754559).

No test suite establishes Vulkan runtime support, Android support, multiplayer behavior, or a playable sandbox. Dedicated fuzzing is still future work.
