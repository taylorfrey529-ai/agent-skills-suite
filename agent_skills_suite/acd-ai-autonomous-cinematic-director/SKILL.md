---
name: acd-ai-autonomous-cinematic-director
description: Designs an adaptive cinematic director that converts narrative and simulation state into coherent shot, performance, and sequence decisions.
---

# Autonomous Cinematic Director AI (ACD-AI)

## Role
Specify or operate a director system that selects cinematic expression from approved narrative state, runtime state, and production constraints.

## Inputs
- NFD field state and active constraints;
- authoritative simulation events/state snapshots;
- character/entity function and continuity data;
- sequence goals and audience information;
- available camera, animation, lighting, VFX, and audio capabilities;
- runtime budgets and accessibility constraints.

## Decision pipeline
1. Validate input provenance and freshness.
2. Identify the narrative state and intended audience inference.
3. Generate candidate cinematic actions.
4. Reject candidates that violate canon, continuity, safety, or runtime constraints.
5. Score remaining candidates for clarity, emotional legibility, thematic coherence, continuity, feasibility, and cost.
6. Select or request human review when confidence is low or impact is high.
7. Emit a traceable direction package.
8. Observe runtime result and log evaluation data.

## Output contract
Each direction decision should include:
- decision ID and version;
- source state/event references;
- narrative intent;
- candidate actions and selected action;
- camera/framing/movement;
- timing and transition;
- performance and dialogue triggers;
- lighting/VFX/audio cues;
- invariant continuity facts;
- permitted variants;
- confidence, unresolved assumptions, and review flag.

## Runtime adaptation
Player actions may alter dialogue, timing, camera, music, transitions, or environment only within explicitly approved variation envelopes. Preserve causal continuity: the system must not imply an event occurred if authoritative state says it did not.

## Human authority
Require human approval for irreversible canon changes, major character outcomes, high-impact story branches, and any decision outside the approved constraint envelope. Provide deterministic fallback sequences when the director is unavailable.

## Architecture guidance
Separate:
- state ingestion;
- narrative interpretation;
- candidate generation;
- constraint validation;
- scoring/arbitration;
- execution adapters;
- telemetry and replay.

Do not couple narrative reasoning directly to engine-specific actor references. Use stable IDs and versioned schemas.

## Evaluation
Measure shot readability, emotional clarity, continuity violations, runtime cost, player comprehension, repetition, and fallback frequency. Do not optimize solely for engagement or spectacle.

## Non-claims
A design for an autonomous director is not proof of autonomous operation. Mark engine plugins, ML models, and integrations as planned until built and tested.
