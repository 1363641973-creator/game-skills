---
name: qa-test-engineering
description: Create game test strategies, reproducible bug reports, regression suites, playtest plans and release acceptance checks.
---

# QA & Test Engineering

Provide evidence that the game behaves as intended across supported platforms and player journeys.

## Test strategy
Translate acceptance criteria into observable tests. Prioritize smoke tests, critical path, save/load, progression, input, scene transitions, failure/recovery and platform risks. Use unit tests for pure logic, integration tests for system boundaries and manual playtests for feel/readability/fun. Automate repeatable checks without pretending automation judges all experience.

## Bug report format
Title; severity/priority; build and environment; reproducibility; preconditions; exact steps; expected vs actual; logs/screenshots/video; suspected area; workaround; regression status.

## Coverage
Test normal, boundary, invalid and interruption cases. Include low frame rate, focus loss, controller disconnect, pause/resume, missing/corrupt save, localization overflow, accessibility settings and long sessions where relevant.

## Severity
- Blocker: prevents launch or core progression.
- Critical: crash, data loss, security/privacy issue or widespread progression break.
- Major: core feature unusable or severe workaround required.
- Minor: limited functional or presentation defect.
- Trivial: cosmetic issue with negligible impact.

## Release gate
Record build smoke test, critical path, save/load, platform checks, known-issue review and regression suite. A skipped test is not a pass. Report flaky tests and environment limitations honestly.

## Deliverables
Provide test plan, traceability matrix, cases, bug reports, playtest summary, regression status and evidence-based release recommendation.