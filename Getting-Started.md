# Getting started

Start with the native headless build. It can create and edit worlds, import supported assets, inspect projects and serve agents without a GPU, display, .NET runtime or downloaded engine dependencies.

## Build on Linux or WSL

Install CMake 3.24+, Ninja, a C++20 compiler with C99 support, and Python 3.9+ for tests. Run these commands from your checkout:

```sh
cmake --preset headless
cmake --build --preset headless
ctest --preset headless
./build/headless/poima capabilities
```

Python is used by tooling and tests; the native engine does not invoke it. The presets limit build concurrency to two jobs. The [build guide](https://github.com/OvershockStudios/poimaengine/blob/main/docs/BUILD.md) explains platform prerequisites and optional configurations.

## Create a project

The parent directory must exist, and the destination project directory must be new:

```sh
./build/headless/poima project create build/FirstProject --name "First Project"
./build/headless/poima project inspect build/FirstProject/project.json
./build/headless/poima world build/FirstProject/world.json
```

The starter includes a world, project manifest and input profile. Its world has a floor, capsule character and child camera. The headless preset can author this data; simulation requires another build configuration.

The last command opens a newline-delimited JSON-RPC session. Send one request per line:

```json
{"jsonrpc":"2.0","id":1,"method":"world.describe"}
{"jsonrpc":"2.0","id":2,"method":"world.inspect"}
{"jsonrpc":"2.0","id":3,"method":"session.close"}
```

Use the returned schemas and revision when constructing edits. Do not assume a starter's revision or entity IDs.

## Available workflows

| Workflow | Documentation and configuration |
| --- | --- |
| Headless physics and animation | Configure/build/test with `runtime-headless`; this fetches pinned Jolt and EnTT sources. |
| Human visual editing | Follow [Desktop editor](https://github.com/OvershockStudios/poimaengine/wiki/Desktop-Editor). |
| An agent and editor sharing one world | Follow [Agent workflow](https://github.com/OvershockStudios/poimaengine/wiki/Agent-Workflow). |
| Import a model | Read the supported [glTF/GLB asset contract](https://github.com/OvershockStudios/poimaengine/blob/main/docs/ASSETS.md). |
| Launch or export a native game | Read [projects and game bundles](https://github.com/OvershockStudios/poimaengine/blob/main/docs/PROJECTS.md). |
| C# gameplay | [CoreCLR development setup](https://github.com/OvershockStudios/poimaengine/blob/main/docs/MANAGED_GAMEPLAY.md) and [native game publication](https://github.com/OvershockStudios/poimaengine/wiki/Native-Gameplay). |

A game bundle uses an installed runtime with the exact matching engine version and required features. A headless authoring executable alone is not a graphics-enabled game runtime. Export tests do not establish clean-machine installer or console qualification.
