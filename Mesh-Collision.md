# Static mesh collision

Poima 0.0.32 adds explicit `MeshCollider` components for unweighted glTF/GLB primitives. Jolt's indexed triangle acceleration structure preserves actual gaps in fences, railings and stair risers. A collider can use a separate asset from the rendered mesh, or exist without visible geometry.

Use **Add static collision** in the desktop's StaticMesh Inspector, or set `MeshCollider` through a revision-guarded world transaction. The component requires a cooked model hash, primitive index, friction and restitution. Authoring remains undoable and shared with CLI clients. Imports do not attach collision automatically.

Contacts use front-facing triangle winding; ray queries hit both sides and retain winding normals. Native and JSON hits include the original source triangle ordinal. The existing C# ray API shares the geometry but does not yet expose that ordinal.

This implementation supports static hierarchies with positive scales. It rejects shear, skin weights, invalid topology, duplicate triangles and moving or animation-controlled ancestors. Budgets are 100,000 triangles per body and 250,000 per world, counting instances. These bounds are resource guards, not performance guarantees.

Moving and deforming meshes, independent movement/weapon-query channels, texture-cutout collision masks and finite-radius projectile sweeps remain unfinished. Collision-only models participate in dependency inspection and game export; this does not implement public game saves.

See the [complete component contract](https://github.com/OvershockStudios/poimaengine/blob/main/docs/MESH_COLLISION.md) and [recorded qualification](https://github.com/OvershockStudios/poimaengine/blob/main/docs/evidence/m2-mesh-collision.json). Tests cover geometric openings, scaled hierarchies, contacts, rollback, authored dependencies and Inspector workflows. They do not qualify production character feel or game-scale collision cost.
