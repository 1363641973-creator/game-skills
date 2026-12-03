# Using the Skill Suite

## Codex-style discovery
Copy the repository's `.agents/skills/` directory into the root of the game project. Confirm that your agent environment supports this discovery path and follows its current skill format.

## Start a project
Prompt the agent with:
> Use autonomous-game-studio. Help me make [game concept] for [platform]. My engine preference is [engine or choose for me]. Constraints: [time/budget/team/accessibility]. First inspect this repository, state assumptions, propose a small playable vertical slice, and create milestone acceptance criteria. Do not claim builds or tests passed unless you run them.

## Invoke specialists
Ask the orchestrator to delegate specific scoped tasks, or invoke a specialist directly for a focused task. Give it the relevant design/architecture context and acceptance criteria.

## Recommended milestone rhythm
1. Concept and risk validation
2. Engine/project skeleton
3. Playable vertical slice
4. Content and progression
5. UX, accessibility and audio
6. Performance and platform validation
7. Release candidate and packaging

## Safe operation
Review changes before merging. Keep credentials out of prompts and repositories. Ask before spending money, publishing, deleting data or accepting legal terms. Track asset licenses and attribution.