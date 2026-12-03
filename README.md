# Game Skills

A modular, engine-agnostic AI game development skill suite: one orchestrator coordinates ten specialist skills from concept through release.

## Included skills

| Skill | Responsibility |
|---|---|
| `autonomous-game-studio` | Orchestrates the full development lifecycle and delegates to specialists |
| `game-design` | Concept, pillars, core loop, mechanics, progression, balancing |
| `technical-architecture` | Engine selection, project structure, systems architecture, technical decisions |
| `gameplay-engineering` | Player controls, combat, interaction, gameplay systems and implementation |
| `art-asset-pipeline` | Visual direction, asset specifications, production pipeline and integration |
| `world-level-design` | World structure, level flow, encounters, pacing and spatial design |
| `game-ai-systems` | NPC behavior, navigation, decision systems, and simulation AI |
| `ui-ux-audio` | Interface, accessibility, feedback, sound and music integration |
| `qa-test-engineering` | Test plans, reproducible bug reports, regression and acceptance testing |
| `performance-optimization` | Profiling, bottleneck analysis, optimization and performance budgets |
| `build-release-engineering` | Builds, packaging, release checks, versioning and delivery |

## Quick start

1. Copy the `.agents/skills/` directory into your project.
2. Invoke `autonomous-game-studio` with a game idea, target platform, preferred engine (if any), and constraints.
3. Let the orchestrator create a milestone plan and delegate focused work to specialist skills.
4. Review generated decisions and test results at each milestone before shipping.

Example request:

> Use autonomous-game-studio to create a small third-person exploration game for Windows. Choose an appropriate engine, build a playable vertical slice first, and keep the project easy to extend.

## Compatibility

The skills use the portable `SKILL.md` format with YAML frontmatter and Markdown instructions. They are designed to be adapted to agent environments that support filesystem-based skills. For Codex, place them under `.agents/skills/`. Other agents may require a different discovery directory; follow that agent's current documentation.

## Working principles

- Prefer a playable vertical slice over a large unfinished feature set.
- Research current engine and tool documentation before relying on version-specific APIs.
- Do not claim a build, test, deployment, or external action succeeded unless it was actually run and verified.
- Ask before spending money, publishing publicly, deleting user data, or using credentials.
- Use original or properly licensed assets; record attribution and license details.
- Keep decisions, assumptions, risks, and next steps visible.

## Repository layout

```text
.agents/skills/
  autonomous-game-studio/SKILL.md
  game-design/SKILL.md
  technical-architecture/SKILL.md
  gameplay-engineering/SKILL.md
  art-asset-pipeline/SKILL.md
  world-level-design/SKILL.md
  game-ai-systems/SKILL.md
  ui-ux-audio/SKILL.md
  qa-test-engineering/SKILL.md
  performance-optimization/SKILL.md
  build-release-engineering/SKILL.md
```

## License

MIT. See [LICENSE](LICENSE).
