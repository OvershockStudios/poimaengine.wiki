# Contributing

Contributions are most useful when they improve a concrete workflow and provide a way to verify it. Start with the [repository contribution guide](https://github.com/OvershockStudios/poimaengine/blob/main/CONTRIBUTING.md) and the subsystem's current contract.

For substantial architecture changes or new dependencies, discuss the intended behavior and tradeoffs in an issue or draft pull request first. A roadmap entry does not mean the interface is ready to extend.

## Development baseline

```sh
cmake --preset headless
cmake --build --preset headless
ctest --preset headless
```

Use `runtime-headless` for simulation changes, and follow the relevant graphics/editor guide for those configurations. Keep build output under `build/` and downloaded tools under `.cache/`. Avoid machine-specific paths.

Authoring behavior belongs in the native service so the CLI, desktop and external agents share it. Preserve atomic failure behavior, stable identity, authored/runtime separation, revision guards and documented retry semantics. Keep optional dependencies optional.

## Submit a reviewable change

Explain the problem, resulting behavior, validation and material limitations. Include a minimal reproducer for fixes. Use real application captures for visual changes when possible, and label mockups or untested interactions clearly.

New dependencies need a reason, pinned provenance where supported, and preserved licenses/notices. Use synthetic or redistributable fixtures. Do not commit credentials, private project content, SDK archives or local build logs. Review screenshots and evidence for private information.

A useful issue includes the engine version/commit, OS, build options, reproduction steps and expected versus actual behavior. Graphics reports should also identify the GPU/driver and diagnostic output. Redact private data.

No AI tool is required. Agent-assisted contributions receive the same review, licensing checks and verification as other contributions. See [issues](https://github.com/OvershockStudios/poimaengine/issues) and [pull requests](https://github.com/OvershockStudios/poimaengine/pulls).
