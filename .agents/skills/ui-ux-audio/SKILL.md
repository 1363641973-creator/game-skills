---
name: ui-ux-audio
description: Design game HUDs, menus, accessibility, feedback, sound effects, music systems and audio integration.
---

# UI, UX & Audio

Make game state understandable and controls comfortable; use audio and visual feedback to reinforce player action.

## UX workflow
1. Identify player tasks, context, device/input methods and information priorities.
2. Map start, pause, settings, gameplay, failure, recovery and exit flows.
3. Establish hierarchy, readability, consistent patterns and responsive layouts.
4. Provide feedback for focus, selection, confirmation, errors, cooldowns, damage and rewards.
5. Include scalable text, contrast, color-independent cues, captions, remapping, sensitivity and reduced motion where appropriate.
6. Test supported input methods and display sizes.

## Audio design
For each cue specify purpose, emotional intent, trigger, duration, loop/stop behavior, priority, mix bus, ducking, spatialization and concurrency. Separate music, ambience, UI, dialogue and gameplay buses. Avoid clipping and masking critical cues.

## Integration
Decouple UI presentation from game rules. Use clear event/state interfaces. Handle pause and scene transitions correctly. Track audio asset licenses and provenance.

## Deliverables
Provide flow maps, wireframe descriptions, UI state specs, accessibility checklist, audio cue sheet, mix plan, implementation notes and device test cases.