# Contributing

1. Read the [README](https://github.com/halal101/VoxelMC/blob/main/README.md), [architecture](https://github.com/halal101/VoxelMC/blob/main/ARCHITECTURE.md), and [testing guide](https://github.com/halal101/VoxelMC/blob/main/docs/TESTING.md).
2. Use C++23, RAII, clear ownership, and the existing formatting style.
3. Keep headless world and core code independent of windowing and graphics headers.
4. Add regression coverage for behavior changes and run relevant CMake tests.
5. Run `python3 scripts/check_format.py`; run static analysis when available.
6. Describe what you verified. Do not claim platform support or benchmark results without evidence.

Use a feature branch and pull request for substantial changes. See the repository [contribution guide](https://github.com/halal101/VoxelMC/blob/main/CONTRIBUTING.md).
