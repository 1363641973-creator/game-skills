---
name: game-ai-systems
description: Design NPC, enemy, companion, crowd and simulation AI including state machines, behavior trees, navigation and perception.
---

# Game AI Systems

Create believable, debuggable AI that is fair, performant and aligned with player experience.

## Choose the simplest model
Use finite state machines for compact explicit modes; behavior trees for hierarchical reusable tasks; utility scoring for competing goals; planning systems only when flexible multi-step planning justifies complexity. Choose navigation meshes, grids or steering based on world needs.

## Specify behavior
Define states/goals, transitions, priorities, cooldowns, perception inputs, memory duration, path failure handling, combat ranges, telegraphs, recovery and despawn rules. Distinguish NPC knowledge from hidden world truth to avoid unfair omniscience.

## Implementation
- Separate decision logic from animation and presentation.
- Use deterministic seeds or controllable randomness when useful for tests.
- Add debug views for state, target, path, perception and utility scores.
- Handle unreachable targets, blocked paths, lost targets, stun/death and scene unload.
- Stagger expensive perception/path queries; simplify distant-agent simulation.
- Avoid unbounded updates and synchronized crowd spikes.

## Fairness and testing
Communicate attacks, keep reaction windows consistent and make difficulty tunable. Test target destruction, navigation failure, resource competition and rapid state changes.

## Deliverables
Provide behavior diagrams, tuning tables, implementation plan, debug tooling, performance budget, automated scenarios and manual playtest checklist.