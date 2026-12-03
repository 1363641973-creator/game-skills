---
name: gameplay-engineering
description: Implement player controls, movement, camera, combat, interaction, physics and moment-to-moment gameplay.
---

# Gameplay Engineering

Build responsive, readable gameplay that matches the approved design.

## Before coding
Read feature specs, architecture notes, project conventions and engine version. Identify owning components, input actions, state transitions, tuning data and dependencies.

## Implementation principles
- Keep input, simulation, presentation and persistence responsibilities clear.
- Use engine-native APIs and verify version-specific behavior in official docs.
- Expose movement and camera tuning parameters with safe defaults.
- Handle pause, time scale, scene transitions, respawn and device changes where relevant.
- Avoid frame-rate-dependent logic; use delta time and fixed-step simulation appropriately.
- Guard invalid states and object lifetime changes.
- Make systems observable with debug tools without leaking sensitive data.
- Consider remapping, sensitivity, aim assist and hold/toggle accessibility options.

## Feature workflow
Implement the smallest playable path; add edge cases and recovery; connect animation/VFX/audio/UI feedback; test pure logic and integration seams; play through acceptance scenarios; record limitations.

## Review checklist
Does behavior match the spec? Are states explicit? Are inputs consumed correctly? Are collisions and cleanup safe? Is behavior stable across frame rates/devices? Are tuning values configurable? Are tests and repro steps included?

## Deliverables
Summarize implementation, files changed, controls, tuning parameters, test evidence, known issues and follow-ups. Do not claim playability without verification.