# Desktop editor

The Windows desktop editor and CLI are first-class Poima authoring interfaces. The C#/Avalonia editor uses the same native world service as development agents, with independent Vulkan Scene and Game views, dockable panels and floating windows. Its familiar layout does not imply Unity feature parity or Unity project compatibility.

## Build and launch

The documented route uses Linux x64 or WSL to build native Windows binaries. With the native build prerequisites installed, use Python 3.12+ for bootstrapping:

```sh
python3 scripts/bootstrap_tools.py
python3 scripts/bootstrap_tools.py --only dotnet
python3 scripts/build_desktop.py
```

Then open `launch-editor.cmd` from Windows. The launcher opens a local sandbox world and the `poima-desktop` endpoint; its first argument can select another world. It does not build automatically. The world directory must exist, and another writer must not already own that world.

Packaging restores locked frontend dependencies and includes the .NET runtime. Vulkan drivers are still system requirements. See the [desktop guide](https://github.com/OvershockStudios/poimaengine/blob/main/docs/DESKTOP_EDITOR.md) for output selection, GPU settings and the limits of distribution testing.

## Editing a world

- **Hierarchy:** search, expand and select an entity. Use GameObject to create a cube, camera, light, environment or empty entity.
- **Inspector:** edit typed fields, then **Apply**. **Reload** discards the draft. An external edit preserves unfinished work and produces a revision conflict instead of silently overwriting it.
- **Scene:** right-drag to look, right button plus W/A/S/D to fly, middle-drag to pan, Alt-left-drag to orbit, wheel to dolly, and F to frame the selection.
- **Transforms:** W/E/R select Move/Rotate/Scale outside fly mode. Drag an axis handle; release commits one undoable edit. Escape cancels. Ctrl enables snapping.
- **Project:** browse files, import supported glTF/GLB assets, inspect cooked models and instantiate them.
- **Window:** choose **Modified Tall layout** or **Modified Tall with Scene and Game**, and save/restore dock arrangements. The default places Scene/Game tabs on the left, Hierarchy and Inspector at the upper right, and Project/Console below them. The split variant displays Scene above Game; either panel can float separately. Layout preferences are separate from world content. Existing saved layouts retain their arrangement, with Game inserted next to Scene when migrating the previous format.

Single selection is supported. Multiselect, drag-and-drop imports and complete animation/VFX authoring interfaces are unfinished. Some components use a clearly labeled JSON Inspector fallback.

## C# gameplay

**Window → C# Gameplay** selects a prebuilt C# assembly and game type for the current editor session. Play loads it before the first simulation tick. Pause to inspect typed fields, apply guarded value edits or reload compatible code without resetting the existing state. The window distinguishes its observed state from current runtime counters; conflicting edits retain their drafts. Agents configure the same native session through `desktop.gameplay.configure` and use the existing runtime load/edit/inspect operations.

Compile with your IDE or `dotnet build`. The editor package includes its matching development runtime and bridge; automatic compilation and persistent launch profiles are not implemented. Stop discards live values, and the next Play uses the configured initial values. Failed startup stops the new simulation while preserving the authored world. See the [editor gameplay guide](https://github.com/OvershockStudios/poimaengine/blob/main/docs/EDITOR_GAMEPLAY.md) for configuration, reload and retry contracts.

## Static mesh collision

Expand an imported object's **StaticMesh** section and choose **Add static collision**. This creates a separate `MeshCollider` reference in one undoable edit. Its Inspector exposes the collision asset, primitive index, friction and restitution; **Remove collision** removes it. Stop playback and apply or reload existing drafts before attaching or removing collision.

Real holes remain open because collision uses triangles rather than a convex hull. The current implementation is static: contacts use front-face winding, while rays hit both sides. Transparent texture pixels do not remove triangles. See [Mesh collision](https://github.com/OvershockStudios/poimaengine/wiki/Mesh-Collision) for geometry, transform and export limits.

## Default sky

New projects include an editable procedural sky and directional Sun. **GameObject → Environment and Sky** adds the same setup to an existing scene or selects its existing environment. The Environment Inspector controls ambient fill, exposure, sky colors, horizon falloff, Sun selection and disk size/brightness. Apply commits the draft; Undo restores the previous state. Rotate the Sun to move its disk and direct illumination.

Older worlds retain their background. For an existing environment without a sky, use **Configure sky**, enable it, then Apply. This is an artistic background, not atmospheric scattering, reflections or a day/night system. See the [sky contract](https://github.com/OvershockStudios/poimaengine/blob/main/docs/LIGHTING.md#procedural-sky).

## Play and Game view

**Play** starts the fixed-step native simulation. **Pause/Resume**, **Step** and **Stop** control it; Stop discards runtime changes and preserves authoring. Local authoring requires stopping simulation.

**Game** displays a Camera entity while **Scene** retains its independent free inspection camera. Both can remain visible and share one simulation clock. Game has no Scene navigation, picking or gizmos. A missing Game camera shows a placeholder while Scene remains usable. During Play, click a CharacterController's camera view to engage keyboard/mouse controls; Escape or Tab releases them. Default bindings are W/A/S/D, Space to jump, E to use and relative mouse look. The Game toolbar's input-profile icon loads custom bindings. Focus loss, Pause, changing the Game camera, resizing or Game detachment clears held input; Resume requires a fresh click.

The Game toolbar’s input-profile icon opens Game Input settings. Explicit v2 bindings support one assigned gamepad, with visible device status and neutral gating. Start releases Game capture without acquiring focus or pausing simulation. Invalid configuration preserves existing input; Stop or save-load replacement clears its binding. [Editor gamepad usage](https://github.com/OvershockStudios/poimaengine/blob/main/docs/GAMEPADS.md#desktop-editor) covers policy, profiles and agent commands. The speaker icon and **Window > Audio** expose opt-in enable/mute/volume controls. Audio follows the selected Game camera independently of input capture and pane docking. [Audio workflow and limits](https://github.com/OvershockStudios/poimaengine/blob/main/docs/EDITOR_AUDIO.md). Automated editor tests use targeted HWND messages and synthetic relative motion; physical raw-mouse feel and cursor confinement require separate hardware qualification.

The older [ImGui frontend](https://github.com/OvershockStudios/poimaengine/blob/main/docs/EDITOR.md) remains a separate optional prototype. Its controls and qualification results should not be assumed to apply to Avalonia.

## Animation controls

Select an imported rig to edit its initial named clip, time, speed, looping and playing state with the usual Apply/Undo workflow. During Play, a separate live panel shows destination playback and transition progress. Pause, load the current state, then seek/hold, play or crossfade to another clip. Each labeled action advances the whole simulation by one tick and leaves authored settings untouched.

Live commands use the observed session/tick. Reload live state after stepping or external changes; stale commands reject without overwriting their fields. Dirty authored drafts also block submission. See [Animation](https://github.com/OvershockStudios/poimaengine/wiki/Animation) for the transition contract and current limits.

## Runtime saves

Open **Window > Saves** or **File > Runtime saves**. Choose an existing folder, inspect a named slot, then save or load while paused. The tool preserves failed requests for retry, rejects stale observations, and offers explicit corruption recovery. Loading preserves authored edits and restores C# state against its original trusted module. [Workflow and limits](https://github.com/OvershockStudios/poimaengine/blob/main/docs/EDITOR_SAVES.md).

## Custom components

The Inspector imports generated component definitions and attaches declared types to selected objects. Authored edits share transactions and Undo with agents. Paused live edits use a separate draft, guarded by session, tick and component revision. Save/Load observations include that revision, and an unapplied live draft blocks replacement. [Setup and limits](https://github.com/OvershockStudios/poimaengine/wiki/Custom-Components).
