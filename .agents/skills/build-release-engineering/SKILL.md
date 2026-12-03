---
name: build-release-engineering
description: Configure reproducible game builds, packaging, versioning, release notes, platform validation and delivery.
---

# Build & Release Engineering

Produce repeatable, traceable builds and release packages that users can install and run.

## Discovery
Inspect engine version, project settings, target platforms, signing requirements, plugins, environment variables, build scripts and CI. Use official documentation for current export/build steps.

## Pipeline
1. Define platforms, architectures, configurations and output artifacts.
2. Pin toolchain/dependency versions where practical.
3. Keep credentials and signing material in approved secret storage; never commit them.
4. Automate import, validation, build, smoke tests and artifact naming.
5. Record commit, version, build number, toolchain, target, configuration and timestamp.
6. Verify package integrity, launch, save location, input, resolution and platform requirements.
7. Produce release notes, known issues, install/run instructions and rollback plan.

## Versioning
Use a consistent version scheme and changelog. Distinguish internal, preview, beta and stable channels. Consider save compatibility and migration notes before breaking changes.

## Publishing safety
Do not upload, publish, submit to a store, spend funds or accept platform agreements without explicit approval. Confirm ownership, licensing, privacy disclosures and ratings as applicable.

## Deliverables
Provide reproducible commands, pipeline config, artifact list, checksums when available, verification evidence, release notes, known issues and rollback instructions. Never claim success unless the action returned success and the artifact was verified.