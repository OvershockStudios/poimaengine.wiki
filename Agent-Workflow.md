# Agent workflow

Poima exposes authoring operations in the native service. Agents can query and edit supported components directly, then inspect structured results or render an observation. They do not need to infer every action from editor screenshots.

## Connect to the correct owner

For headless shared authoring, start one owner:

```sh
./build/headless/poima serve build/FirstProject/world.json --endpoint poima-dev
```

From another terminal, connect a client:

```sh
./build/headless/poima connect poima-dev
```

For the running Windows desktop, use the Windows CLI and its endpoint:

```text
build\desktop-win-x64\poima.exe connect poima-desktop
```

When connecting from WSL to the Windows editor, invoke the Windows executable and use Windows file paths. A Linux executable does not address a Windows named-pipe endpoint.

Do not start a second independent `world` writer for a world already owned by the editor or server. Connect to that owner instead. Disconnecting a client leaves the owner running. This is local same-user IPC, not remote hosting or multiplayer.

## A reliable edit loop

1. Call `world.describe` and inspect supported method/component schemas. For the desktop, also call `desktop.describe`.
2. Read `world.inspect`, then query only the relevant entities/components with `entity.query` and `entity.get`.
3. Construct a `world.transact` using the observed `base_revision`, a fresh durable `request_id`, and the intended operations. Use the documented preview option when needed.
4. Inspect the result and changed entities. On a stale revision, reread and reconcile the intended change.
5. If a response was lost, inspect state and retry the exact transaction with the same durable request ID where supported. A transport timeout does not prove an edit failed.
6. Observe the resulting scene or runtime, then iterate.

The JSON-RPC envelope's `id` matches requests to responses. A transaction's `request_id` is a separate durable retry identity. Reusing it for a different change is an error.

Start discovery with one request per line:

```json
{"jsonrpc":"2.0","id":1,"method":"world.describe"}
{"jsonrpc":"2.0","id":2,"method":"world.inspect"}
{"jsonrpc":"2.0","id":3,"method":"desktop.describe"}
```

The third method is available in the Avalonia desktop host, not a plain headless world session. The ImGui host has its own `editor.*` extension.

## Simulation and observations

The desktop exposes `desktop.play.*` and `desktop.view` for clock control and Scene/Game selection. Pause automatic playback before explicit runtime mutations such as `runtime.step` or gameplay module changes. Runtime state is separate from the authored document.

`desktop.capture` queues a native viewport BMP using the current authored revision and a new output path. Poll `desktop.capture.status` until complete or error. A queued response is not a screenshot. Automatic playback pauses its clock while capture is pending, then resumes without catching up the held interval.

Completed observations identify the rendered source, revision, tick, camera and renderer diagnostics. They contain the native viewport, not the desktop panels. Keep the guarded state stable while a capture is pending; stale observations must not be treated as fresh evidence.

Read the exact [world protocol](https://github.com/OvershockStudios/poimaengine/blob/main/docs/WORLD_SERVICE.md), [local transport](https://github.com/OvershockStudios/poimaengine/blob/main/docs/SHARED_SESSIONS.md) and [desktop API](https://github.com/OvershockStudios/poimaengine/blob/main/docs/DESKTOP_EDITOR.md) before building a client. Imports and simulation calls remain synchronous; token-efficient discovery does not imply background scheduling or a finished autonomous-agent framework.

## Save and restore runtime state

The native service exposes `save.status`, `save.configure`, `save.inspect`, `save.write` and `save.load` through the same CLI and editor connection. Writes carry slot/configuration/runtime guards and durable retry IDs. Loads stage a candidate and replace the runtime under a fresh session ID without changing authored edits. Editor playback must be paused for save mutations. See the [complete contract and examples](https://github.com/OvershockStudios/poimaengine/blob/main/docs/RUNTIME.md#durable-save-slots); the [human Save/Load window](https://github.com/OvershockStudios/poimaengine/blob/main/docs/EDITOR_SAVES.md) shares these operations. [Typed C# requests](https://github.com/OvershockStudios/poimaengine/blob/main/docs/GAMEPLAY_SAVES.md) execute after a committed simulation batch. `runtime.save.status/result` expose memory-only operation state; `runtime.step` distinguishes source and current sessions after a load.

## Shared profiling

`profiler.start`, `stop`, `status`, `events`, `summary` and `export` inspect the same bounded native capture as Window → Profiler. IDs guard against stale replacement; paging and export read a sealed capture. CPU spans retain failed/rolled-back work, while GPU durations remain separate observations. [Contract and limits](https://github.com/OvershockStudios/poimaengine/blob/main/docs/PROFILER.md).

## Automatic editor ticks

Editor Play commits each fixed tick independently, up to eight per owner poll. A failed automatic tick pauses at the last successful state. Explicit multi-tick `runtime.step` requests retain whole-batch rollback. Tick-originated saves are serviced after their requesting tick; a load stops the remaining catch-up ticks and opens a fresh paused session.

`desktop.input.inspect.last_applied.frames` records each committed input frame from the most recent controlled poll (at most eight). Replay each entry as a one-tick request while paused. The legacy `input` field contains only the first frame; it cannot represent mouse backlog consumed by later ticks. See the [editor contract](https://github.com/OvershockStudios/poimaengine/blob/main/docs/DESKTOP_EDITOR.md).
