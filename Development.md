# Development

The [build guide](https://github.com/OvershockStudios/poimaengine/blob/main/docs/BUILD.md) describes supported configurations. Subsystem contracts and the [implementation evidence](https://github.com/OvershockStudios/poimaengine/blob/main/docs/IMPLEMENTATION_STATUS.md) record current behavior and validation limits.

## Build and verification

The smallest development configuration is:

```sh
cmake --preset headless
cmake --build --preset headless
ctest --preset headless
```

`runtime-headless` adds simulation. Graphics and desktop configurations have separate prerequisites and test harnesses. Build output lives under `build/`; downloaded tools live under `.cache/`.

Native authoring services provide shared behavior for the CLI, desktop and external agents. Changes to those services preserve stable identity, atomic failure behavior, revision guards and documented retry semantics.

Validation records identify the configuration, tested behavior and remaining limits. Headless tests, semantic GUI actions, viewport captures and full-window visual review are separate forms of evidence. Small fixtures do not establish production performance.

The [repository development guide](https://github.com/OvershockStudios/poimaengine/blob/main/CONTRIBUTING.md) records coding, dependency and review conventions.
