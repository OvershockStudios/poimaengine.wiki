# Animation

Poima imports supported glTF rig/clip data into ordinary editable entities, samples fixed-tick native animation and renders it through compute skinning. Version 0.0.33 adds timed crossfades, typed initial-state editing and paused live controls. Direct FBX import and Mixamo workflows remain unqualified.

## Author and observe

An imported rig has an `AnimationRig` wrapper, mapped `RigNode` entities and skinned primitive children. Bone transforms form the authored baseline. The desktop Inspector exposes named clips, Rest pose, time, speed, looping and initial playback. Apply commits a guarded authored edit; runtime startup freezes it.

Agents send complete destination states in `runtime.step` animation commands. Optional `blend_ticks` is 0–3600; zero or omission switches immediately. A duration of 30 ticks is half a second. Inspect `runtime.entity` for destination clock state and nullable transition metadata, and inspect mapped nodes or capture the viewport for the resulting pose.

## Transitions

Ordinary crossfades advance both source and destination according to their own playback settings. Blend weight depends on elapsed simulation ticks independently of clip speed. Pausing the simulation holds the fade; holding a clip does not. Translation and scale interpolate locally, while rotation follows the shortest quaternion arc.

Interrupting a fade freezes its currently evaluated pose as the next source, avoiding recursive transition histories. The pose remains continuous at the interruption; velocity, locomotion phase and foot contact are not guaranteed continuous. Completion uses only the exact destination. Failed samples restore clock, transition, pose and physics state with the existing batch rollback.

## Human workflow and scope

During Play, select a rig and pause. The live Inspector can load the current state, seek/hold, start playback or submit a crossfade. Each action explicitly advances the whole simulation one tick. Command drafts retain their observed tick; load again after external changes. These controls use the same native operations as agents.

This is not a layered graph editor or retained animation timeline. C# gameplay controls, blend spaces, masks/additive layers, events, IK, retargeting, root motion and production character performance remain unfinished. Persistent game saves are separate work.

Read the [detailed contract](https://github.com/OvershockStudios/poimaengine/blob/main/docs/RUNTIME_ANIMATION.md) and [0.0.33 evidence](https://github.com/OvershockStudios/poimaengine/blob/main/docs/evidence/m2-animation-blending.json). Native/JSON tests check analytic poses and rollback; GPU captures compare against independently authored reference transforms. Scripted GUI actions are distinct from physical input and full editor visual qualification.
