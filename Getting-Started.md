# Getting Started

## Requirements

- CMake 3.25 or newer
- Ninja
- Git
- A C++23 compiler and standard library with `std::expected`
- Network access for the first configure, which downloads the pinned dependencies

The project has verified Linux builds with GCC 14 and Windows builds with MSVC 14.44 in GitHub Actions. The headless demo does not need a GPU or display server.

## Linux

```sh
git clone https://github.com/halal101/VoxelMC.git
cd VoxelMC
cmake --preset linux-debug
cmake --build --preset linux-debug --parallel 4
ctest --preset linux-debug
./build/linux-debug/voxelmc_world_demo /tmp/example.vxc 42
```

The demo requests nine sections asynchronously, edits the center section, compares culled and greedy mesh coverage, writes a section archive, and checks every saved block after loading it.

## Windows

Open an x64 MSVC developer prompt in the repository:

```powershell
cmake --preset windows-debug
cmake --build --preset windows-debug --parallel 4
ctest --preset windows-debug
./build/windows-debug/voxelmc_world_demo.exe example.vxc 42
```

The output folder must already exist. An optional unsigned 64-bit decimal seed follows the filename.

## Lifecycle diagnostic

```sh
./build/linux-debug/voxelmc_server configs/headless.toml
```

This currently checks startup, one worker task, fixed simulation ticks, and shutdown. It does not accept network clients.
