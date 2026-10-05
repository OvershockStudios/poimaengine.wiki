# Status and roadmap

**Documentation checkpoint: 0.0.39. Poima is an early engine prototype.** There is working code beyond a renderer demo, but it is not ready to replace a mature production engine for an arbitrary game.

Use the current executable's `capabilities`, command schemas and `world.describe` to determine what a particular build includes. Compile-time options change the available surface.

## Implemented, with bounded scope

- Persistent world authoring, typed built-in and custom scalar components, guarded transactions, undo/redo and shared local sessions.
- glTF/GLB import, editable hierarchies, cooked models/textures/audio and material authoring.
- Vulkan geometry, direct lighting, procedural sky, shadow maps, texture/normal maps, culling, MSAA and GPU skinning.
- Optional fixed-step physics, capsule locomotion, kinematic interactions and runtime animation with timed crossfades. Explicit static triangle collision preserves geometric openings and reports source triangle IDs in native/JSON ray queries; see [Mesh collision](https://github.com/OvershockStudios/poimaengine/wiki/Mesh-Collision).
- Native player input, shared keyboard/mouse/gamepad profiles, editor device assignment and scripted replay.
- Optional direct-path/HRTF acoustics, sound events, native-player output and bounded editor audio processing.
- C# gameplay with session-configured editor Play, typed live fields, compatible CoreCLR development reloads and a bounded Native AOT route for Linux/Windows compiled game libraries.
- [Custom components](https://github.com/OvershockStudios/poimaengine/wiki/Custom-Components): generated C# codecs, native-owned per-entity scalar data, Inspector authoring and paused edits, compatible reload, rollback and exact-schema saves. Runtime membership is fixed; general migrations and collections remain unfinished.
- Portable project manifests and validated native game bundles.
- [Native profiling](https://github.com/OvershockStudios/poimaengine/blob/main/docs/PROFILER.md): bounded session captures, an editor CPU timeline, subsystem summaries, separate GPU duration samples and trace export.
- Experimental native save slots with guarded writes, persisted retries and staged restoration of supported physics, animation, sound and typed gameplay state. Explicit corruption recovery preserves a prior valid generation and failed data. CLI, editor service operations and a human Save/Load window are implemented. Typed gameplay save/load requests use the same owner at a post-batch boundary. General migrations and asynchronous saves remain unfinished.
- Desktop editor with independent dockable Scene and Game views, typed editing, Scene navigation, transform gizmos and saved layouts. Real-time Play/Pause/Step, keyboard/mouse Game-view controls and typed sky/environment editing are implemented. Automatic playback commits each fixed tick independently and retains exact per-tick input traces; explicit agent batches remain atomic. The editor and CLI are first-class interfaces; headless builds remain supported.

Each subsystem has explicit constraints. For example, editor audio device initialization remains synchronous and physical controller behavior is unqualified, and animation does not yet include masked/additive layers, blend spaces, retargeting, IK or root motion. Crossfade interruption retains the current pose but does not guarantee continuous velocity or foot locking.

## Still planned or unfinished

- **Core tools:** full memory/allocation and worker-thread profiling, GPU clock correlation, sustained benchmarks, Git/GitHub integration and a live preferences inspector.
- **Editor workflows:** component isolation/search/copy-paste, focused tabs and favorites, folder/hierarchy organization, fullscreen panels, smooth navigation, breadcrumbs/history/context locking, hover/overlap selection, and Scene orientation/camera/light controls.
- **Physics and gameplay:** moving/deforming mesh collision, separate movement/weapon-query shapes, texture-cutout masks and projectile sweeps, a complete gameplay/component SDK, and a complete public game-save workflow.
- **Graphics and worlds:** advanced GI, temporal upscaling/frame generation, comprehensive water/weather/seasons, production VFX and game UI frameworks.
- **Content and deployment:** Unity scene/prefab conversion, multiplayer, console backends, clean-machine and production deployment qualification, and large-project scheduling/performance qualification.

This is a direction, not a release schedule or a claim of superiority over other engines. Research papers and architecture proposals inform experiments; acceptance requires implemented behavior and representative tests.

## How to read the evidence

The [implementation status](https://github.com/OvershockStudios/poimaengine/blob/main/docs/IMPLEMENTATION_STATUS.md) links exact test artifacts and limitations. Distinguish:

- Headless native/CLI checks from graphics tests.
- Rendered viewport captures from full desktop screenshots.
- Semantic scripts or synthetic window messages from physical input qualification.
- Small-fixture correctness from frame-time, memory and game-scale performance.
- Local build success from a remotely completed CI run or clean-machine distribution test.

The Linux headless checks cover the dependency-free configuration. Hosted CI is not currently configured. Windows GPU and desktop checks run separately. Current tests do not qualify every driver, multi-display setup, console, installer or production workload.

Detailed implementation contracts and recorded validation remain in the public repository.

The [0.0.35 checkpoint](https://github.com/OvershockStudios/poimaengine/blob/main/docs/evidence/m2-native-gameplay.json) records native C# execution and CoreCLR/native comparisons on Linux and Windows, a CoreCLR-disabled Linux build, a relocated 480-tick Windows game replay, and the final packaged editor passing 232 actions with an inspected screenshot. An earlier GUI run lost capture during concurrent Windows tests; the unchanged isolated rerun passed, with external interference remaining an inference. These fixtures do not establish production performance or clean-machine compatibility.

The [0.0.36 checkpoint](https://github.com/OvershockStudios/poimaengine/blob/main/docs/evidence/m2-editor-gameplay.json) records session-configured C# editor Play, guarded typed fields and compatible assembly reload. Eight native Windows groups, 192 focused GUI actions with 100 reloads, the 232-action editor regression, and 33 runtime/28 authoring-only Linux suites passed. Readable control-content renders were inspected; the locked Windows session prevented OS screenshots. Compilation remains external and launch profiles remain session-local.

The [runtime snapshot foundation](https://github.com/OvershockStudios/poimaengine/blob/main/docs/RUNTIME.md#portable-runtime-snapshot-foundation) qualifies native logical state on Linux and Windows, with separate CoreCLR/Native AOT continuation and repeated-restoration checks. A small checked-in fixture also restores across OS boundaries. This does not qualify arbitrary cross-platform physics trajectories, durable file commits or full-game save compatibility. [Recorded evidence](https://github.com/OvershockStudios/poimaengine/blob/main/docs/evidence/m2-runtime-snapshot.json).

The [save-slot service](https://github.com/OvershockStudios/poimaengine/blob/main/docs/RUNTIME.md#durable-save-slots) adds storage, fresh-process restoration and guarded session replacement to that snapshot foundation. Saves bind the frozen scene and verified external assets; loading leaves current authored edits intact. [Save evidence](https://github.com/OvershockStudios/poimaengine/blob/main/docs/evidence/m2-save-slots.json) separates protocol, managed gameplay, storage interruption and headless editor-service qualification. General migrations, asynchronous save scheduling and device power-loss guarantees remain unfinished.

The [editor Save/Load window](https://github.com/OvershockStudios/poimaengine/blob/main/docs/EDITOR_SAVES.md) uses explicit folder/slot observations, retained failed-operation retries and deliberate recovery choices. Fresh-process C# restoration, close guards and the unchanged authored scene are qualified through actual controls: 129 actions on each Windows GPU, plus the full 232-action editor regression and four restart actions. [Editor save evidence](https://github.com/OvershockStudios/poimaengine/blob/main/docs/evidence/m2-editor-saves.json) distinguishes attached-window renders from unavailable OS screenshots.

The [gameplay save checkpoint](https://github.com/OvershockStudios/poimaengine/blob/main/docs/evidence/m2-gameplay-save-requests.json) adds real C# requests, post-batch storage and safe player replacement. CoreCLR and Native AOT pass on both OSes, with a separate native-only Linux run. Final-package qualification covers the full editor regression, Save/Load controls, automatic playback and a relocated compiled game. All 42 runtime and 34 authoring-only Linux suites pass. That checkpoint introduced services ABI 4; current builds use ABI 5 and require matching rebuilt gameplay artifacts. Storage remains synchronous; fixed-entity snapshots do not provide general object migrations.

The [native profiler checkpoint](https://github.com/OvershockStudios/poimaengine/blob/main/docs/evidence/m2-native-profiler.json) qualifies guarded shared captures, native phase attribution and a human CPU timeline. The final editor passes 43 profiler actions and its 232-action regression plus four restart actions; both laptop GPUs preserve exact pixels and replay state with profiling enabled. All 45 runtime and 37 authoring-only Linux suites pass. Short paired overhead measurements retain noisy tails and do not establish whole-game performance.

The [custom component checkpoint](https://github.com/OvershockStudios/poimaengine/blob/main/docs/evidence/m2-custom-components.json) qualifies native-owned scalar C# components, schema transactions, paused Inspector edits, compatible reload, rollback, snapshots and compiled game metadata. All 49 runtime and 40 authoring-only Linux suites pass. Real CoreCLR/Native AOT runs across both OSes cover 1,170 RPCs, with 100 reloads in each CoreCLR run. The final editor passes 133 focused actions on each laptop GPU, 232 general actions plus four restart actions, and 129 Save/Load actions. A relocated 40-file Windows bundle updates components and saves from compiled gameplay. Attached control renders were inspected; Windows was locked, so OS screenshots and physical input remain unqualified. Membership is fixed during Play, and general schema/save migrations remain unfinished.

The [0.0.38 editor gamepad checkpoint](https://github.com/OvershockStudios/poimaengine/blob/main/docs/evidence/m2-editor-gamepads.json) connects shared native bindings to explicit device assignment and human Game Input controls. All 49 runtime and 40 authoring-only Linux suites pass. Windows qualification includes 18 SDL virtual-device groups, seven direct bridge groups/66 RPCs, keyboard/mouse and playback regressions, and exact-package C# integration with 100 reloads. The editor passes 55 focused actions on each laptop GPU and 232 general actions plus four restart checks. Windows was locked; attached visuals and synthetic controls do not qualify physical gamepads, OS focus or input feel. That checkpoint preceded the editor audio integration.

The [0.0.39 audio checkpoint](https://github.com/OvershockStudios/poimaengine/blob/main/docs/evidence/m2-editor-audio.json) adds bounded worker DSP, guarded Audio controls and asynchronous shutdown. All 51 runtime and 42 authoring-only Linux suites pass. Windows passes native audio/lifetime and C# checks, 67 Audio actions on each laptop GPU, and 232 general editor actions plus four restart checks. Device output was muted or set to zero volume; subjective listening remains unqualified. First device initialization is still synchronous: one first-open poll took 666 ms on the shared test machine. [Workflow and limits](https://github.com/OvershockStudios/poimaengine/blob/main/docs/EDITOR_AUDIO.md).
