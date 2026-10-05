# Status and roadmap

**Documentation checkpoint: 0.0.33. Poima is an early engine prototype.** There is working code beyond a renderer demo, but it is not ready to replace a mature production engine for an arbitrary game.

Use the current executable's `capabilities`, command schemas and `world.describe` to determine what a particular build includes. Compile-time options change the available surface.

## Implemented, with bounded scope

- Persistent world authoring, typed built-in components, guarded transactions, undo/redo and shared local sessions.
- glTF/GLB import, editable hierarchies, cooked models/textures/audio and material authoring.
- Vulkan geometry, direct lighting, procedural sky, shadow maps, texture/normal maps, culling, MSAA and GPU skinning.
- Optional fixed-step physics, capsule locomotion, kinematic interactions and runtime animation with timed crossfades. Explicit static triangle collision preserves geometric openings and reports source triangle IDs in native/JSON ray queries; see [Mesh collision](https://github.com/OvershockStudios/poimaengine/wiki/Mesh-Collision).
- Native player input, keyboard/mouse/gamepad profiles and scripted replay.
- Optional direct-path/HRTF acoustics, sound events and native-player audio output.
- Experimental C# gameplay with the documented reload and state contracts.
- Portable project manifests and validated native game bundles.
- Desktop editor with independent dockable Scene and Game views, typed editing, Scene navigation, transform gizmos and saved layouts. Real-time Play/Pause/Step, keyboard/mouse Game-view controls and typed sky/environment editing are implemented. The editor and CLI are first-class interfaces; headless builds remain supported.

Each subsystem has explicit constraints. For example, editor gamepad input and audio output remain unfinished, and animation does not yet include masked/additive layers, blend spaces, retargeting, IK, root motion or C# playback controls. Crossfade interruption retains the current pose but does not guarantee continuous velocity or foot locking.

## Still planned or unfinished

- **Core tools:** CPU/GPU/memory profiling, repeatable benchmarks, Git/GitHub integration and a live preferences inspector.
- **Editor workflows:** component isolation/search/copy-paste, focused tabs and favorites, folder/hierarchy organization, fullscreen panels, smooth navigation, breadcrumbs/history/context locking, hover/overlap selection, and Scene orientation/camera/light controls.
- **Physics and gameplay:** moving/deforming mesh collision, separate movement/weapon-query shapes, texture-cutout masks and projectile sweeps, a complete gameplay/component SDK, and public game saves.
- **Graphics and worlds:** advanced GI, temporal upscaling/frame generation, comprehensive water/weather/seasons, production VFX and game UI frameworks.
- **Content and deployment:** Unity scene/prefab conversion, multiplayer, console backends, production managed-code shipping, and large-project scheduling/performance qualification.

This is a direction, not a release schedule or a claim of superiority over other engines. Research papers and architecture proposals inform experiments; acceptance requires implemented behavior and representative tests.

## How to read the evidence

The [implementation status](https://github.com/OvershockStudios/poimaengine/blob/main/docs/IMPLEMENTATION_STATUS.md) links exact test artifacts and limitations. Distinguish:

- Headless native/CLI checks from graphics tests.
- Rendered viewport captures from full desktop screenshots.
- Semantic scripts or synthetic window messages from physical input qualification.
- Small-fixture correctness from frame-time, memory and game-scale performance.
- Local build success from a remotely completed CI run or clean-machine distribution test.

The Linux headless checks cover the dependency-free configuration. Hosted CI is not currently configured. Windows GPU and desktop checks run separately. Current tests do not qualify every driver, multi-display setup, console, installer or production workload.

See [contributing](https://github.com/OvershockStudios/poimaengine/wiki/Contributing) for ways to help close specific gaps. Detailed implementation contracts remain in the public repository.
