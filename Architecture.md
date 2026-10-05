# Architecture

Poima is organized around a native service shared by human and agent clients. The editor and CLI are first-class interfaces to this service. Headless operation is a deployment choice; core operations do not depend on widget automation.

| Layer | Responsibility |
| --- | --- |
| CLI and local transport | Machine-readable discovery, JSON-RPC requests and connections to one session owner. |
| Native `WorldSession` | Typed authoring, hierarchy, validation, revision guards, durable transaction receipts, storage and session-local history. |
| Optional runtime | A frozen authored baseline, fixed 60 Hz simulation, physics, animation and guarded runtime commands. |
| Presentation snapshots | Immutable scene data prepared from authored or runtime state for rendering and observation. |
| Vulkan renderer | Geometry, materials, lights, shadows, skinning and native viewport/capture output. |
| Desktop editor | Human controls, transient Inspector drafts and layout preferences over the shared native service. |

## Three kinds of state

**Authored state** is the persistent world document and referenced cooked content. Successful native transactions publish changes atomically. Invalid edits do not become partial world updates.

**Runtime state** belongs to a simulation session created from an authored revision. Simulation changes do not silently rewrite the source world. External authoring can continue through the core API while that runtime retains its baseline; the desktop deliberately restricts local authoring during Play.

**Editor state** includes selection, navigation camera, layout and unfinished drafts. A draft is not committed content. External revisions must not silently discard it or permit a stale Apply to overwrite newer data.

## Technology choices in the current implementation

The native core uses C++20. Optional Jolt and EnTT integration supplies the current physics/runtime implementation. Rendering uses Vulkan through NVRHI with SDL window/platform integration. The Windows desktop uses C#/Avalonia and a native bridge hosting independent Vulkan Scene and Game views in separate child windows.

C# gameplay is optional and separate from the GUI. CoreCLR supplies compatible-field development reloads. The [Native AOT route](https://github.com/OvershockStudios/poimaengine/wiki/Native-Gameplay) compiles a statically bound game module for Linux/Windows and packages it through manifest v2. Native modules stay loaded for their player process; clean-machine production and console deployment remain unqualified. Native headless authoring has no .NET requirement.

Core mutations, transport dispatch and desktop drawing are serialized on their owning thread. Snapshot preparation, imports and GPU waits can stall that thread. Shared access is an API ownership model, not a promise of unlimited parallelism or large-project responsiveness.

Poima is an independent implementation, not an id Tech 4 fork. Windows Vulkan workflows and Linux headless workflows have recorded qualification. Console backends and native Linux desktop rendering remain future or unqualified work.

For implemented behavior, see the [runtime contract](https://github.com/OvershockStudios/poimaengine/blob/main/docs/RUNTIME.md) and [implementation status](https://github.com/OvershockStudios/poimaengine/blob/main/docs/IMPLEMENTATION_STATUS.md). The public [status and roadmap](https://github.com/OvershockStudios/poimaengine/wiki/Status-and-Roadmap) distinguishes present capabilities from future goals.
