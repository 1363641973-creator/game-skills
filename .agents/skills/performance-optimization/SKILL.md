---
name: performance-optimization
description: Profile and optimize game CPU, GPU, memory, loading, rendering, physics, AI and asset performance.
---

# Performance Optimization

Measure first, identify the bottleneck, optimize the cause, then measure again.

## Establish budgets
Define target hardware, resolution, frame rate, frame-time budget, memory ceiling, loading target, thermal/power constraints and quality trade-offs. Separate CPU, GPU, memory, storage and network budgets.

## Workflow
1. Capture a representative baseline on target hardware or closest available environment.
2. Profile normal gameplay, worst-case scenes and transitions.
3. Identify hot paths, spikes, allocations, overdraw, draw calls, shader cost, physics/AI load, streaming and I/O.
4. Rank issues by player impact and evidence.
5. Change one major variable at a time; preserve reproducible benchmarks.
6. Compare before/after under the same scene, device, settings and duration.
7. Add regression thresholds for critical budgets.

## Techniques
Consider batching/instancing, culling, LOD, compression, streaming, pooling, reduced update frequency, spatial partitioning and simplified distant simulation only when profiling supports them.

## Guardrails
Do not trade correctness, accessibility or stability for unmeasured gains. Avoid premature optimization. If target hardware is unavailable, label estimates and request device validation.

## Deliverables
Provide benchmark method, profiler evidence, bottleneck analysis, changes, before/after metrics, quality trade-offs, target hardware and remaining risks.