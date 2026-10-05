# Native C# games

Poima 0.0.35 can compile its supported C# `Game<TState>` into a native shared library. The same handwritten game uses the native physics, animation, sound and state services in development and in the compiled game.

CoreCLR is the development path for compatible code reloads. Native AOT statically binds one game type at build time. The library stays loaded for the process lifetime; selecting a different compiled library requires restarting the player. Native AOT still includes garbage collection and other runtime services.

## Build and package

The [native gameplay guide](https://github.com/OvershockStudios/poimaengine/blob/main/docs/NATIVE_GAMEPLAY.md) contains publication commands and exact contracts. Publication needs a matching-host .NET 10 SDK and native linker tools; Windows requires the supported Microsoft C++ tools and Windows SDK. The C++ engine itself can still use the separate LLVM-MinGW cross-build route.

The publisher creates a dedicated artifact directory with a native library, descriptor, hashes and resolved dependency notices. A project manifest v2 adds `gameplay.descriptor` and optional typed initial values. Export copies that artifact into a matching game bundle. Projects without gameplay retain v1.

Read-only project inspection checks metadata and inventories without executing game code. Game launch verifies the bundle, starts its runtime, loads the compiled module at tick zero and then enters the player. Agents can load the same artifact through the guarded `runtime.gameplay.load_native` operation.

## Recorded scope

The [0.0.35 evidence](https://github.com/OvershockStudios/poimaengine/blob/main/docs/evidence/m2-native-gameplay.json) covers ten actual native-module groups and twelve exact CoreCLR/native comparison checkpoints on each of Linux and Windows. A Linux engine built without CoreCLR support also passes the native fixture. A relocated Windows Vulkan bundle matches a 480-tick direct replay's state and pixels without changing its files.

The state/service SDK remains bounded. Arbitrary managed plugin loading, general gameplay/component extensibility, clean-machine deployment, console publication and game-scale performance remain unqualified. Hashes validate the supplied inventory; they are not signatures.


## Gameplay save requests

`GameContext` exposes typed save/load requests, memory-only results and last-restore metadata. The owner services one request after an atomic batch succeeds; failed batches leave no save writes. Loading replaces the runtime with a fresh epoch, resets player input/audio/timing and preserves authored content. Standalone games configure an existing external folder with `game run --save-root`. [Contract and limits](https://github.com/OvershockStudios/poimaengine/blob/main/docs/GAMEPLAY_SAVES.md).

The current SDK requires services ABI 5 (120 bytes), including custom components. Rebuild the managed SDK/bridge and republish native libraries; gameplay bundles require a runtime descriptor declaring the matching ABI. Save migrations and asynchronous storage remain unfinished.

[Gameplay save qualification](https://github.com/OvershockStudios/poimaengine/blob/main/docs/evidence/m2-gameplay-save-requests.json) covers actual native libraries on Linux and Windows, a CoreCLR-disabled engine and a relocated Windows bundle saving outside its immutable files. The test host has .NET installed; this is not clean-machine deployment qualification.

## Custom component data

Generated C# accessors query and edit native-owned scalar components using stable type and field IDs. Native AOT artifacts include a hashed component manifest; project and bundle inspection validate declarations against the entry world before execution. See [Custom components](https://github.com/OvershockStudios/poimaengine/wiki/Custom-Components).
