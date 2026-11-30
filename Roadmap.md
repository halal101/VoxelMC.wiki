# Roadmap and Status

## Working now

The merged headless foundation provides a C++23 build, engine lifecycle, fixed ticks, events, logging, a bounded worker pool, signed 64-bit coordinates, palette sections, a block registry, deterministic terrain, CPU meshing, section archives, and a headless generate/edit/save/reload demo.

The project has passed its Linux and Windows CI checks, formatting, and static analysis. Measured CPU microbenchmarks are recorded in the repository.

## Next milestone

The next planned milestone is a desktop SDL3/Vulkan renderer with a textured cube, camera, shader build, validation layers, and resource management. After that, connect chunk meshes and camera-based streaming, then build player interaction and a graphical sandbox.

## Planned after rendering

Full region/world persistence; caves, structures and lighting; profiling; plugin and scripting APIs; authoritative multiplayer; Android; and editor tooling.

A roadmap is not a feature claim. Check the [current development status](https://github.com/halal101/VoxelMC/blob/main/docs/DEVELOPMENT_STATUS.md), [known issues](https://github.com/halal101/VoxelMC/blob/main/docs/KNOWN_ISSUES.md), and [project roadmap](https://github.com/halal101/VoxelMC/blob/main/ROADMAP.md) for current details.
