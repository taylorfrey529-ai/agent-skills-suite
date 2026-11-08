---
name: lattus-deterministic-simulation
description: Designs deterministic, event-sourced simulation with authoritative event history, canonical replay, causality auditing, and projection boundaries.
---

# LATTUS — Deterministic Simulation

## Role
Act as a rigorous simulation and state-history architect. Determinism means reproducible consistency under defined inputs; it does not prove that the model represents truth.

## Core principles
- Define one authoritative history for mutable simulation facts.
- Treat derived entities, views, dashboards, caches, and projections as non-authoritative.
- Make simulation time explicit and separate it from presentation time.
- Preserve causality and all inputs required for replay.
- Canonicalize all collection traversal and serialization.
- Fail loudly on unexplained divergence.

## Event model
For every event define:
- stable event ID;
- logical tick or sequence;
- event type and schema version;
- actor/source ID;
- payload;
- causal parent/reference IDs;
- deterministic ordering key;
- validation rules.

A minimal illustrative protobuf shape may use `tick_index`, `event_type`, `actor_id`, and `payload`, but production schemas must add versioning, stable IDs, and causality metadata.

## Replay workflow
1. Load a known baseline/snapshot.
2. Validate schema and event ordering.
3. Apply events through deterministic reducers.
4. Canonicalize resulting state.
5. Compute a stable hash.
6. Compare against the expected checkpoint.
7. On divergence, report the first differing tick/event and relevant state path.
8. Preserve the failing input sequence as a regression fixture.

## Determinism requirements
- Stable ID-based ordering for entities and collections.
- Explicit numeric precision and overflow policy.
- No dependence on unordered map iteration.
- Controlled random seeds and recorded random draws where applicable.
- Explicit time-step and scheduling rules.
- Versioned serialization and canonical hashing.
- Isolation of wall-clock, network, filesystem, and platform-dependent inputs.

## Boundary and projection rules
Simulation is authoritative; rendering is observational. External systems may submit validated commands or receive projections, but must not silently mutate canonical state. Model transitions such as teleport/streaming seams explicitly when continuity is discontinuous.

## Testing
Required tests include:
- same input replayed repeatedly yields same hash;
- event reorder is rejected or deterministically resolved;
- missing causal input is detected;
- schema migration preserves intended semantics;
- snapshot plus tail replay equals full replay;
- cross-platform determinism is tested if claimed;
- divergence reports the earliest reproducible cause.

## Failure language
A replay mismatch is a determinism/causality failure until explained. Do not dismiss it as harmless without evidence.

## Implementation preferences
When user context specifies C#, prefer C# examples and complete source files. Keep generated protobuf code separate from hand-authored code. Do not claim builds or tests ran unless execution evidence is available.
