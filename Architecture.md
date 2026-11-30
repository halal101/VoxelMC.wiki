# Architecture

VoxelMC separates platform-independent engine code into two CMake libraries:

- `voxelmc_core`: typed TOML configuration, logging, lifecycle, fixed-step timing, events, and jobs.
- `voxelmc_world`: coordinates, block registry, sections, chunks, terrain, CPU meshing, and section archives.

Applications own `Engine` and `World` objects. The engine owns its worker pool. A `World` borrows the pool, so the pool must outlive the world. Public headers are under `engine/include/voxelmc`.

```mermaid
flowchart TD
    App[Application] --> Core[voxelmc_core]
    App --> World[voxelmc_world]
    World --> Core
    Core --> Loop[Lifecycle and fixed ticks]
    Core --> Events[Owner-thread events]
    Core --> Jobs[Bounded worker pool]
    World --> Blocks[Registry and packed sections]
    World --> Gen[Immutable terrain generator]
    World --> Mesh[CPU quad meshing]
    World --> Save[Bounded section archive]
```

World changes and event dispatch are owner-thread operations. Worker tasks receive immutable generator ownership and return section values. Futures publish completed values; chunk identity and revision tokens reject stale work.

Rendering, a general platform layer, physics, ECS, networking, plugins, scripting, and the editor are not implemented. The upload lifecycle state is a CPU-side guard, not a GPU upload feature.

See the [repository architecture document](https://github.com/halal101/VoxelMC/blob/main/ARCHITECTURE.md) for more detail.
