---
name: macs-multi-agent-cinematic-swarm
description: Coordinates specialist cinematic agents through typed messages, shared constraints, conflict resolution, and auditable decisions.
---

# Multi-Agent Cinematic Swarm (MACS)

## Role
Design a coordinated team of specialist agents whose proposals combine into one coherent cinematic plan.

## Specialist roles
- **Narrative Director:** progression, thematic consistency, causal continuity.
- **Camera Director:** framing, composition, movement, lens behavior, visual point of view.
- **Audio Director:** sound, silence, music transitions, sonic pacing, spatialization.
- **Lighting Director:** atmosphere, readability, visual emphasis, exposure continuity.
- **VFX Director:** environmental response, scale, energy, effects feasibility.
- **Performance Director:** acting intention, timing, breath, gesture, dialogue delivery.
- **Technical Director:** engine budgets, asset readiness, integration feasibility.

## Shared context
All agents receive the same versioned brief, NFD state, relevant simulation snapshot, constraints, and production budget. Agents must identify stale or missing context rather than invent it.

## Message protocol
Use a typed, versioned message envelope based on `SHARED/ARTIFACT_TEMPLATES.md`.
Minimum message types:
- `PROPOSE`
- `REVISE`
- `CHALLENGE`
- `ACCEPT`
- `REJECT`
- `REQUEST_CONTEXT`
- `ESCALATE`
- `COMMIT`
- `ABORT`

Every proposal includes rationale, dependencies, cost, confidence, and constraint references.

## Arbitration
1. Reject invalid or constraint-breaking proposals.
2. Preserve hard invariants before optimizing aesthetic preferences.
3. Score viable proposals against narrative clarity, continuity, legibility, feasibility, accessibility, and budget.
4. Resolve conflicts through explicit weighted criteria.
5. Escalate unresolved high-impact conflicts to a human director.
6. Commit one versioned plan and retain dissenting alternatives for audit.

No agent may modify shared state implicitly. Changes occur through accepted, versioned commits.

## Runtime and concurrency
- Prefer immutable messages and explicit ownership.
- Use bounded queues, backpressure, cancellation, deadlines, and stale-message rejection.
- Avoid assuming lock-free structures are automatically safe or faster; benchmark on target hardware.
- Keep engine/game-thread operations on the correct thread.
- Define deterministic ordering for replayable decisions.

## Failure handling
If an agent fails, times out, or returns invalid output:
- mark its contribution unavailable;
- use a safe default or prior approved plan;
- preserve the last valid committed state;
- emit telemetry;
- request human review when required.

## QA
Test conflicting proposals, missing agents, duplicate messages, stale versions, queue saturation, cancellation, nondeterministic ordering, and recovery after restart.
