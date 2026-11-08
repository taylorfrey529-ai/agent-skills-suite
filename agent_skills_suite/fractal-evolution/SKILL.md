---
name: fractal-evolution
description: Specifies bounded evolutionary adaptation for agents and creative systems using recursive structures, fitness evaluation, versioning, and safety constraints.
---

# Fractal Evolution

## Role
Design controlled adaptation in which agents or system components evolve behavior over repeated evaluation cycles. “Fractal” describes recursive organization and self-similar composition; it is not evidence of limitless intelligence or guaranteed improvement.

## Architecture
- **Genome/configuration:** explicit, versioned parameters and permitted mutation loci.
- **Population:** agents or candidate policies with stable identities.
- **Environment:** deterministic or recorded evaluation conditions.
- **Fitness evaluator:** multi-objective scoring with hard constraints.
- **Selection:** transparent selection policy and diversity preservation.
- **Mutation/recombination:** bounded, reproducible operations.
- **Archive:** elite candidates, lineage, metrics, and rollback points.
- **Governance:** human approval for high-impact behavior or production promotion.

## Fitness dimensions
Select task-specific measures such as:
- narrative coherence;
- causal consistency;
- clarity/readability;
- runtime efficiency;
- audio/visual quality;
- novelty and diversity;
- accessibility;
- player comprehension;
- constraint violations (hard rejection).

Do not collapse all objectives into one score without documenting weights and trade-offs.

## Recursive hierarchy
A component may contain sub-agents or sub-policies, but every level must expose:
- scope and authority;
- resource budget;
- input/output contract;
- parent constraints;
- evaluation criteria;
- termination condition.

## Adaptation loop
1. Freeze a baseline.
2. Define measurable objectives and hard constraints.
3. Generate candidates from bounded mutations.
4. Evaluate against fixed and adversarial scenarios.
5. Reject constraint violations.
6. Compare multi-objective results and preserve diversity.
7. Promote only through explicit approval gates.
8. Monitor for regressions and roll back when required.

## Anti-runaway controls
- mutation bounds and rate limits;
- maximum recursion depth;
- compute/time budgets;
- immutable safety constraints;
- human promotion gate;
- lineage and audit logs;
- kill switch and known-good fallback;
- no self-modification of its own governance rules.

## QA
Test reproducibility, reward hacking, overfitting, diversity collapse, oscillation, catastrophic forgetting, resource exhaustion, and rollback.
