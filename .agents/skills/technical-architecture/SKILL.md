---
name: technical-architecture
description: Choose engines and design maintainable game architecture, system boundaries, data models and integrations.
---

# Technical Architecture

Design the smallest architecture that safely supports the game and its next milestones.

## Discovery
Inspect repository, engine/version, build scripts, dependencies, target devices and conventions. If engine choice is open, compare viable candidates by platform, team skills, licensing, deployment, 2D/3D needs, tooling and performance. Verify current official documentation and license terms.

## Architecture method
1. Convert requirements into functional and non-functional requirements.
2. Identify runtime systems, ownership boundaries, data flow and lifecycle.
3. Define interfaces before parallel implementation.
4. Separate authored data from runtime state where practical.
5. Prefer composition and explicit dependencies over hidden coupling.
6. Plan save compatibility, input abstraction, localization and privacy only when required.
7. Document failure modes, migration and technical risks.

## Decision records
For each ADR record title/date/status, context, constraints, options, decision, consequences, risks and revisit triggers.

## Standards
Follow engine-idiomatic scene/component/resource models. Keep configuration discoverable and validated. Avoid premature frameworks and abstractions. Review third-party plugin maintenance, license and compatibility. Never commit secrets or signing keys.

## Deliverables
Provide system map, module responsibilities, interfaces/data contracts, project layout, dependencies, build/test commands, ADRs and incremental migration steps. Label assumptions.