# Saving and Loading

The current archive API stores one 16³ section per file. It is a tested, versioned prototype, not a complete region or world format.

Version 1 stores a magic value, format version, world seed, signed section coordinates, bounded raw/compressed sizes, one Zstandard frame, and a CRC32 checksum. Its palette stores namespaced block names so loads can map blocks correctly even if runtime registration order changes. The decoder checks file lengths, version, frame boundaries, checksum, palette names, bit width, and indices before accepting data.

`save_chunk_atomic()` writes a temporary file beside the destination and replaces the destination after the write succeeds. This prevents readers from seeing a partially written file. It does not promise recovery after power loss, and CRC32 detects accidental damage but is not an authentication mechanism.

Region indexes, manifests, entity data, migrations, automatic recovery, backups, async disk jobs, and full world save/load are future work.

See the [complete format specification](https://github.com/halal101/VoxelMC/blob/main/docs/architecture/storage-format.md).
