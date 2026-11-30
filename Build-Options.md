# Build Options

Configure with a named CMake preset, then build and test with the same name:

```sh
cmake --preset linux-debug
cmake --build --preset linux-debug --parallel 4
ctest --preset linux-debug
```

## Presets

| Preset | Purpose |
| --- | --- |
| `linux-debug` | Linux debug build and tests |
| `linux-release` | Optimized Linux build and tests |
| `linux-asan` | AddressSanitizer build |
| `linux-ubsan` | UndefinedBehaviorSanitizer build |
| `linux-tsan` | ThreadSanitizer build configuration |
| `windows-debug` | Windows MSVC debug build and tests |
| `windows-release` | Windows MSVC release build and tests |

Sanitizer availability and behavior depend on the compiler and runtime. Do not infer Android or GPU support from a desktop build.

## CMake switches

| Option | Default | Effect |
| --- | --- | --- |
| `VOXELMC_BUILD_TESTS` | `ON` | Build GoogleTest suite |
| `VOXELMC_BUILD_BENCHMARKS` | `OFF` | Fetch and build Google Benchmark suite |
| `VOXELMC_BUILD_SERVER` | `ON` | Build the finite headless lifecycle diagnostic |
| `VOXELMC_BUILD_WORLD_DEMO` | `ON` | Build the generate/edit/mesh/save demo |
| `VOXELMC_SANITIZER` | empty | Select `address`, `undefined`, or `thread` where supported |

The first CMake configure fetches exact pinned upstream revisions for spdlog, toml++, Zstandard, and GoogleTest. Benchmark is fetched only when enabled. See [dependency policy](https://github.com/halal101/VoxelMC/blob/main/docs/DEPENDENCIES.md).
