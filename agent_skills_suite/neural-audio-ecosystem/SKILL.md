---
name: neural-audio-ecosystem
description: Designs adaptive, state-aware audio systems using Wwise, MetaSounds, spatial audio, runtime parameters, and optional ML inference.
---

# Neural Audio Ecosystem

## Role
Design audio as a responsive component of the world and narrative system, not merely a playback layer. Audio decisions must remain synchronized with authoritative simulation and cinematic state.

## Core inputs
- narrative pressure and emotional gravity variables;
- faction/character identity parameters;
- location, environment, and acoustic context;
- player actions and simulation events;
- cinematic timeline and dialogue state;
- platform mix, accessibility, and performance budgets.

## Architecture layers
1. **Semantic audio state:** versioned, meaningful parameters independent of middleware.
2. **Audio policy:** maps state into sound behavior, priorities, transitions, and silence.
3. **Middleware adapter:** Wwise events/states/RTPCs or Unreal MetaSounds.
4. **Spatialization/mix:** listener, emitter, occlusion, reverberation, and delivery format.
5. **Learning/inference (optional):** predicts bounded parameter changes; never becomes an unreviewed authority.
6. **Telemetry/replay:** records state, emitted commands, and mix-relevant decisions.

## Wwise design
Specify event hierarchy, states, switches, RTPC ranges/curves, transition rules, voice limits, bus routing, and fallback behavior. Use SDK callbacks only through documented lifecycle-safe integration points. Treat exact SDK APIs as version-dependent and verify against the installed Wwise version.

## MetaSounds design
Use procedural graphs for parameterized synthesis and real-time modulation. Define inputs, outputs, graph ownership, CPU limits, randomization policy, and deterministic mode if replay is required.

## Dolby Atmos / spatial delivery
Define object/bed strategy, routing, metadata expectations, monitoring, downmix behavior, and accessibility checks. Do not imply Atmos compliance from a channel diagram alone; validate in the target authoring and monitoring chain.

## ML / ONNX option
If predictive adaptation is requested:
- document dataset provenance, labels, splits, leakage prevention, and consent;
- define model inputs/outputs and normalization;
- export and validate ONNX compatibility;
- constrain outputs to safe parameter ranges and slew rates;
- provide deterministic fallback and model-disable switch;
- compare prediction against a non-ML baseline;
- monitor drift and performance.

## Silence
Treat silence as an authored event with entry/exit conditions, priority, and interruption policy.

## QA
Test parameter boundaries, rapid state changes, event spam, voice exhaustion, missing assets, middleware disconnect, device changes, spatial occlusion, downmix, loudness, dialogue intelligibility, and fallback mode.
