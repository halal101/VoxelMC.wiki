# Chunk Lifecycle

Each `World` represents one dimension. `WorldLimits` bounds vertical section coordinates, loaded section count, and pending generation jobs. Requests are explicit; the engine does not yet choose sections automatically from camera position.

Current lifecycle states:

```text
Unloaded → Requested → Loading or Generating → Generated
Generated → Lighting → Meshing → UploadPending → Ready
Ready → Lighting or Meshing
Any resident state → Unloading → Unloaded
```

Not every state is backed by a full subsystem yet. Loading, lighting, meshing, and GPU upload integration are future extensions; generated sections and CPU revision guards are implemented.

Each request and edit changes a revision counter. Async results carry the revision they started with. A result is accepted only if the chunk is still the same resident object and the revision still matches. Unloading cancels pending work cooperatively; reloading the same coordinates creates a new object, so old work cannot update it.

`World::poll()` checks completed work without blocking and reports generator failures. Call it regularly to retire finished jobs. Destroy the world before its borrowed `JobSystem`.

Automatic camera-driven streaming, chunk columns, eviction, neighbor mesh invalidation, async meshing, and persistent cross-session world management are not implemented yet.
