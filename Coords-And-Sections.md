# Coordinates and Sections

The world uses signed 64-bit block coordinates. A section contains `16 × 16 × 16` blocks. Block, section, and local coordinates are distinct types.

Negative coordinates use floor division. For example, block `(-1, -16, -17)` belongs to section `(-1, -1, -2)` at local position `(15, 0, 15)`. Section-to-block conversion checks integer bounds, including at the signed 64-bit edges.

Local block indices use:

```text
index = x + 16*z + 256*y
```

The section uses a palette of runtime `BlockId` values and bit-packed indices. Uniform sections store one palette entry and no index words. Unused entries are compacted so repeated edits cannot make the palette grow without bound.

Block names such as `voxelmc:stone` are persistent identity. Numeric IDs depend on registration order and must not be stored as save-file identity.

Camera-relative coordinate conversion is available for a future renderer; VoxelMC does not yet include a renderer.
