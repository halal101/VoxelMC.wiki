# Terrain Generation

The public `WorldGenerator` interface lets applications provide their own immutable, thread-safe section generators. The built-in `TerrainGenerator` accepts a 64-bit seed and registered material IDs.

The current generator uses integer lattice coordinates and seeded gradient noise. It combines broad terrain variation with smaller detail, then samples temperature, humidity, and continentalness for five biome classifications: plains, desert, forest, ocean, and mountains.

Implemented terrain includes height, stone/dirt/surface layers, sand classification, and water below the current sea level. Generation is deterministic for tested request orders and worker counts.

Biome classification does not yet imply full biome content. Forest trees, caves, rivers, ores, structures, and staged vegetation generation remain future work. Bit-for-bit output across different compilers and floating-point implementations has not been guaranteed.
