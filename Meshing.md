# CPU Meshing

VoxelMC includes three section-level CPU strategies:

1. **Reference:** emits six quads for each non-air block, including internal faces.
2. **Culled:** emits only faces visible against neighboring blocks.
3. **Greedy:** merges rectangular runs of equal block IDs within one face plane.

A neighbor callback supplies the one-cell boundary around a section. If none is supplied, out-of-section cells count as air. Opaque neighbors hide faces. Matching transparent or cutout blocks hide their shared internal faces. Output separates opaque, cutout, and transparent quads.

For a uniform isolated solid section, the exact outputs are 24,576 reference quads, 1,536 culled quads, and 6 greedy quads, with equal covered faces for the latter two. In one generated seed-42 demo, the edited section had 1,172 culled faces represented by 123 greedy quads. These are geometry counts, not frame-rate claims.

Lighting, ambient occlusion, block states, per-face texture data, transparent sorting, GPU vertex/index buffers, and Vulkan rendering are not implemented. When material attributes are added, they must also be considered by the greedy merge key.

See the [full meshing notes](https://github.com/halal101/VoxelMC/blob/main/docs/architecture/meshing.md).
