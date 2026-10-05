# Poima Engine

Poima is an experimental 3D game engine designed for humans and development agents. Its desktop editor and CLI are first-class interfaces to one native world service: visual editing, direct manipulation and structured automation share the same operations. Headless builds support automation and deployment without the editor.

**Current checkpoint: 0.0.37, early development.** Working authoring, simulation, rendering and packaging systems exist, including static triangle collision, timed animation crossfades, compiled C# game bundles, C# gameplay iteration, native-owned custom scalar components and experimental durable save slots. Interfaces and formats can change, and this is not a production-ready engine. See [Status and roadmap](https://github.com/OvershockStudios/poimaengine/wiki/Status-and-Roadmap) before choosing a workflow.

| Start with | What you will find |
| --- | --- |
| [Getting started](https://github.com/OvershockStudios/poimaengine/wiki/Getting-Started) | The smallest build, a starter project, and optional features. |
| [Desktop editor](https://github.com/OvershockStudios/poimaengine/wiki/Desktop-Editor) | Windows editor setup, Scene controls, guarded editing and Play/Game preview. |
| [Agent workflow](https://github.com/OvershockStudios/poimaengine/wiki/Agent-Workflow) | Schema discovery, shared sessions, atomic edits and rendered observations. |
| [Architecture](https://github.com/OvershockStudios/poimaengine/wiki/Architecture) | The native service, runtime, renderer and editor. |
| [Mesh collision](https://github.com/OvershockStudios/poimaengine/wiki/Mesh-Collision) | Static collision preserving geometric openings, Inspector authoring and query limits. |
| [Animation](https://github.com/OvershockStudios/poimaengine/wiki/Animation) | Imported rigs, timed crossfades, typed initial settings and paused live controls. |
| [Custom components](https://github.com/OvershockStudios/poimaengine/wiki/Custom-Components) | Stable data schemas, C# accessors, Inspector editing and save/reload limits. |
| [Native C# games](https://github.com/OvershockStudios/poimaengine/wiki/Native-Gameplay) | Compiled gameplay, bundle export and native-library lifetime. |
| [Development](https://github.com/OvershockStudios/poimaengine/wiki/Development) | Development setup, verification and review expectations. |

The core and native player use C++20. The renderer uses Vulkan. The Windows desktop uses C#/Avalonia with independent native Vulkan Scene and Game views. C# gameplay is a separate, experimental runtime integration; it is not required for native headless authoring.

Poima does not require a particular AI provider. Codex, Claude and other clients can use its CLI and documented JSON-RPC operations. Custom scalar components share native storage, schema discovery and revision guards. Dynamic membership, general migrations and packaged MCP integration remain future work.

This wiki is an introduction and navigation layer. The [repository documentation](https://github.com/OvershockStudios/poimaengine/tree/main/docs), current executable schemas and recorded implementation evidence are the detailed references. The implementation status distinguishes working systems from unfinished features.

Original Poima code is [Apache-2.0](https://github.com/OvershockStudios/poimaengine/blob/main/LICENSE). Dependencies retain their own licenses and [notices](https://github.com/OvershockStudios/poimaengine/blob/main/THIRD_PARTY_NOTICES.md).
