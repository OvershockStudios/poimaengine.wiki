# Custom gameplay components

Poima 0.0.37 adds native-owned scalar data attached to entities. C# uses generated `Query<T>`, `Get<T>`, `TryGet<T>` and `Set<T>` accessors; the Inspector and native authoring service edit the same component definitions and values.

## Define and attach

A public partial C# struct declares a stable component ID, with a stable ID for each public mutable field. The supported types are `int`, `long`, `float`, `double` and `EntityId`. The repository's scaffolding command generates initial IDs. Source attributes declare labels, defaults and optional units; generated metadata can be extracted without executing gameplay code.

The [complete guide](https://github.com/OvershockStudios/poimaengine/blob/main/docs/CUSTOM_COMPONENTS.md) includes project setup, scaffold and extraction commands, and a code example. In the stopped Inspector, import the generated manifest, choose a declared type, add it to an object, then edit and Apply. Schema import, Add/Remove and authored edits use the same guarded transactions and history as agents.

For agents, `component.schemas` discovers declarations and `component.schema.import` imports a manifest inline. Entity component keys use `game:<type-id>`. Runtime APIs expose the frozen registry, paged queries, typed reads and revision-guarded paused edits.

## Runtime behavior

The native runtime freezes entities and component membership at Play. C# reads value copies and queues complete replacements after its Tick callback, before physics. Reads do not see pending writes; duplicate writes to one entity/type in a tick reject the batch. Explicit multi-tick failures restore component state with the rest of the runtime. Automatic editor playback retains earlier successfully committed ticks.

Compatible code reload can change C# field order and display labels while keeping stable IDs, kinds and defaults. Shape/default changes reject replacement. Saved state includes exact component membership, payloads and revision. Save/Load requests guard the component revision separately from the gameplay module revision.

## Scope

The matching SDK, bridge and native artifacts require services ABI 5 (120 bytes). Native AOT artifacts include a verified component manifest, and export checks its declarations against the world. Component definitions currently belong to the selected game assembly.

This is an initial scalar API: no runtime spawning/removal, collections, general schema migration or cross-build save migration. Attribute defaults initialize authored data; they do not change normal C# struct initialization. Storage limits and isolated measurements do not establish full-game frame rates. The repository guide records precise bounds and supported workflows.
