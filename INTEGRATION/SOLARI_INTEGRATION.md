# Solari ↔ Agent Skills Suite Integration Contract

**Integration ID:** SOLARI-AGENT-SUITE-001  
**Contract version:** 1.0.0  
**Status:** SPECIFIED — documentation committed; runtime adapter not yet implemented.

## 1. Purpose

Connect the Agent Skills Suite as the cross-domain reasoning/orchestration layer to Solari Cinematic Skills as the domain-specific cinematic production workflow. Preserve both repositories' existing responsibilities and validation rules.

- Agent Skills Suite: narrative field reasoning, orchestration, specialist coordination, deterministic-state discipline, audio architecture, and production governance.
- Solari: Solari canon, tension initialization, Golden Master identity lock, IP scan, shot-ladder grammar, storyboard QC, and export tooling.

Neither repository replaces the other.

## 2. Authority and ownership

| Concern | Authority | Integration rule |
|---|---|---|
| Narrative pressure and entity functions | NFD | Produce a narrative field charter before cinematic execution. |
| Solari core tension, constraints, forbidden outcomes, scale, sacred source | Solari Gateway | Treat as the Solari-specific cinematic constraint profile; it must satisfy, not silently override, the NFD charter. |
| Solari canon, Sunwell/Moonwell, Solari names, palette | Solari references | Solari-specific canon remains authoritative for Solari projects. |
| Character visual identity | Solari Golden Master | lockPrompt and identity fields are immutable inputs to later frames. |
| Cinematic orchestration | CCL | Selects workflow and coordinates skills; does not bypass Solari gates. |
| Director decisions | ACD-AI | Proposes shots, timing, coverage, and transitions within approved constraints. |
| Specialist proposals | MACS | Optional camera/audio/lighting/VFX/performance/technical coordination; no implicit shared-state writes. |
| Shot grammar | Solari cinematic-storyboard | Ten-rung ladder and one-step adjacency validation are mandatory. |
| Export | Solari cinematic-storyboard-export | Export only after ladder QC passes or a user-authorized forced export is explicitly recorded. |
| Simulation facts | LATTUS / declared authoritative source | Cinematic systems observe versioned state; they do not mutate gameplay truth. |
| Sound design | Neural Audio Ecosystem | Emits sound cue/parameter recommendations against approved shot and narrative states. |

## 3. Canonical workflow

1. Intake: CCL identifies deliverable, source material, platform, scope, and locked decisions.
2. Narrative field: NFD defines emotional gravity, tension behavior, entity functions, and reality constraints.
3. Solari initialization: Solari Gateway defines coreTension, constraints, forbiddenOutcomes, scale, and sacredSource.
4. Constraint reconciliation: Check that Solari constraints do not contradict the NFD charter. Conflicts are returned for explicit resolution; do not silently merge.
5. IP/canon gate: Run Solari ip_scan.py; retain approved Solari terms including Sunwell and Moonwell; resolve blocked tokens before identity/prompt creation.
6. Identity gate: Create/validate the Golden Master. Preserve lockPrompt verbatim in every downstream image prompt.
7. Direction: ACD-AI creates a traceable direction brief. MACS may contribute specialist proposals and arbitrate under the shared constraints.
8. Board: Solari cinematic-storyboard converts approved direction into a rung-coded board. Each adjacent shot must move at most one rung unless ruleBreak and a specific reason are supplied.
9. QC: Run validate_golden_master.py, ip_scan.py where applicable, and validate_ladder.py. A failed gate blocks downstream release.
10. Audio/technical plan: Neural Audio Ecosystem and Technical Director annotate the approved board without changing its narrative or simulation authority.
11. Export: Solari cinematic-storyboard-export generates only requested formats after QC. Record manifest and validation results.
12. Evidence: Report each artifact as SPECIFIED / IMPLEMENTED / BUILT / TESTED / ACCEPTED. Do not infer execution from documentation.

## 4. Handoff envelope

The following JSON is the logical cross-skill handoff. It is a contract example, not a claim that a runtime adapter currently exists.

~~~json
{
  "contract": "solari-agent-suite/1.0",
  "project": {"id": "project-id", "title": "project-title", "universe": "Solari"},
  "source": {"type": "brief|script|pdf|existing-board", "id": "source-id", "version": "source-version"},
  "narrativeField": {
    "charterRef": "nfd-charter-id",
    "coreTension": "two forces that cannot both win",
    "constraints": [],
    "forbiddenOutcomes": [],
    "scale": "personal|civic|mythic",
    "entityFunctions": [],
    "realityRules": []
  },
  "solari": {
    "sacredSource": "the Sunwell",
    "paletteRef": "evermore-palette",
    "ipScan": {"status": "NOT_RUN|PASS|FAIL", "hits": [], "kept": ["Sunwell", "Moonwell"]},
    "goldenMaster": {"id": "golden-master-id", "version": "1", "validation": "NOT_RUN|PASS|FAIL", "lockPrompt": "verbatim identity lock"}
  },
  "direction": {"directorDecisionId": "decision-id", "specialistPlanRef": null, "approvedVariants": [], "invariants": []},
  "board": {"id": "storyboard-id", "version": "1", "status": "NOT_CREATED|DRAFT|QC_PASS|QC_FAIL", "shots": []},
  "simulation": {"authority": "external-authoritative-source", "snapshotRef": null, "tick": null},
  "audio": {"cuePlanRef": null, "parameterPlanRef": null},
  "exports": {"formats": [], "manifestRef": null},
  "validation": {"ipScan": "NOT_RUN|PASS|FAIL", "goldenMaster": "NOT_RUN|PASS|FAIL", "shotLadder": "NOT_RUN|PASS|FAIL", "exportManifest": "NOT_RUN|PASS|FAIL"}
}
~~~

## 5. Conflict rules

- Solari-specific canon and identity locks are not overwritten by generic agent suggestions.
- NFD is the broad narrative model; Solari tension fields are a constrained project profile. A contradiction blocks progression until reconciled.
- ACD-AI/MACS may recommend camera and performance choices but cannot bypass shot-ladder validation.
- Golden Master lockPrompt is copied verbatim, not paraphrased.
- A shot-ladder violation cannot be labeled QC_PASS.
- Audio, camera, VFX, and lighting cannot fabricate or mutate authoritative simulation events.
- Missing source facts remain unknown; agents must request context or mark assumptions.
- Human approval is required for canon changes, identity-lock changes, irreversible narrative outcomes, or explicit exception to validation gates.

## 6. Failure behavior

| Failure | Required response |
|---|---|
| NFD/Solari tension conflict | Stop and request reconciliation. |
| IP scan fails | Block prompt/identity handoff until rewritten. |
| Golden Master validation fails | Block frame generation using that master. |
| Ladder validation fails | Block normal export; legalize or record user-authorized exception. |
| Director/specialist unavailable | Use last approved plan or request human direction. |
| Simulation snapshot missing/stale | Do not invent state; request a current authoritative snapshot. |
| Export manifest incomplete | Mark export incomplete; do not report delivery as complete. |

## 7. Compatibility scenarios

1. Valid Solari birth sequence: NFD charter → Solari tension → Golden Master → board → ladder QC → export.
2. Illegal ladder jump: ACD proposes rung 0 → 7; Solari validator rejects unless a deliberate, specifically justified ruleBreak is authored.
3. Identity drift: image prompt paraphrases the Golden Master lock; reject and restore the verbatim lock.
4. IP collision: source includes blocked franchise names; IP scan must be resolved before prompt generation.
5. Stale simulation: director receives an outdated tick; no cinematic event may be represented as current until refreshed.
6. Audio conflict: audio specialist proposes a cue contradicting a forbidden outcome; constraint gate rejects it.

## 8. Implementation boundary

Current integration status is SPECIFIED. Repository documentation defines the handshake and ownership model. A live adapter, shared schema validator, automated cross-repository CI, and end-to-end runtime test remain future implementation work.
