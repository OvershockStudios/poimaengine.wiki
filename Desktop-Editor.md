# Desktop editor

The optional Windows desktop is a C#/Avalonia frontend over the same native world service used by agents. It has a native Vulkan Scene/Game viewport, dockable panels and separate floating windows. Its familiar layout does not imply Unity feature parity or Unity project compatibility.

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
- **Window:** reset the layout or save/restore dock arrangements. Layout preferences are separate from world content.

Single selection is supported. Multiselect, drag-and-drop imports and complete animation/VFX authoring interfaces are unfinished. Some components use a clearly labeled JSON Inspector fallback.

## Default sky

New projects include an editable procedural sky and directional Sun. **GameObject → Environment and Sky** adds the same setup to an existing scene or selects its existing environment. The Environment Inspector controls ambient fill, exposure, sky colors, horizon falloff, Sun selection and disk size/brightness. Apply commits the draft; Undo restores the previous state. Rotate the Sun to move its disk and direct illumination.

Older worlds retain their background. For an existing environment without a sky, use **Configure sky**, enable it, then Apply. This is an artistic background, not atmospheric scattering, reflections or a day/night system. See the [sky contract](https://github.com/OvershockStudios/poimaengine/blob/main/docs/LIGHTING.md#procedural-sky).

## Play and Game view

**Play** starts the fixed-step native simulation. **Pause/Resume**, **Step** and **Stop** control it; Stop discards runtime changes and preserves authoring. Local authoring requires stopping simulation.

**Game** displays a Camera entity using the same world/runtime. **Scene** restores the free inspection camera. Game suppresses Scene navigation, picking and gizmos. During Play, click a CharacterController's camera view to engage keyboard/mouse controls; Escape or Tab releases them. Default bindings are W/A/S/D, Space to jump, E to use and relative mouse look. The Game toolbar's input-profile icon loads custom bindings. Focus loss, Pause, changing view or detachment clears held input; Resume requires a fresh click.

Editor gamepad input and audio output remain unfinished. The separate [native player](https://github.com/OvershockStudios/poimaengine/blob/main/docs/PLAYER.md) supplies those paths. Automated editor tests use targeted HWND messages and synthetic relative motion; physical raw-mouse feel and cursor confinement require separate hardware qualification.

The older [ImGui frontend](https://github.com/OvershockStudios/poimaengine/blob/main/docs/EDITOR.md) remains a separate optional prototype. Its controls and qualification results should not be assumed to apply to Avalonia.
