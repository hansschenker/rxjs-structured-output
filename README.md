# RxJS — Structured Output

> From human-readable reactive intention to a schema-constrained, inspectable semantic interpretation.

**Workstream:** SO-01–SO-07 · **Target:** RxJS 7.8.2 · TypeScript  
**Established:** 2026-12-13 · **Status:** SO-01 conceptual baseline, awaiting review; implementation not started.

Created by **Hans Schenker with ChatGPT (OpenAI)**, which contributed the interpretation architecture, schema-boundary design, and milestone plan.

## Mission

The RxJS Construction Engine (CSE) needs both knowledge of reactive behavior and a reliable way to express an interpretation of that behavior. Reactive Knowledge Units (RKUs) supply semantic knowledge; Structured Outputs constrain the representation of the LLM's interpretation. Neither guarantees that the interpretation matches the business intention.

This repository investigates and prototypes a provider-independent interpretation boundary, initially using [OpenAI Structured Outputs](https://developers.openai.com/api/docs/guides/structured-outputs). Its output is a candidate, not an accepted RIM, executable workflow, or proof.

## Architecture

```mermaid
flowchart TD
    B["Business intention / Reactive BDD"] --> SO["Structured interpretation"]
    K["Vocabulary / RKU / CF knowledge"] --> SO
    S["Versioned schema derived from canonical contracts"] --> SO
    SO --> C["Candidate semantic elements and evidence"]
    C --> V["Normalize / resolve / validate with RIL and semantic knowledge"]
    V -->|Unresolved or unsupported| B
    V -->|Supported| R["Canonical RIM"]
    R --> P["Construction Grammar / Pipeline Plan"]
    P --> E["CSE / RxJS 7.8.2"]
    E --> T["Independent behavioral verification"]
```

This follows the existing [CSE plan](https://github.com/hansschenker/rxjs-cse-plan): the interpretation front end feeds the typed RIL and evidence-based resolution stages before an accepted RIM is available. For a supported profile, a provider response can also carry a direct RIM-shaped candidate; it must still be normalized and validated. RIL is typed construction infrastructure and RIM is the semantic objective. This workstream does not replace either or prescribe a new ordering for their internal implementation.

## Responsibility boundaries

| Component | Responsibility |
| --- | --- |
| rxjs-vocabulary | Canonical topology, family, strategy and parameterization |
| rxjs-rag / rxjs-rku | Machine-readable and human-readable reactive knowledge |
| rxjs-cf | Conceptual foundations and verification contracts |
| rxjs-rim | Canonical versioned semantic representation |
| rxjs-ril | Typed behavioral and construction infrastructure |
| **rxjs-structured-output** | **Schema adaptation, constrained interpretation, candidate diagnostics, provider benchmarks** |
| rxjs-semantic-topology | Semantic relationships and admissible compositions |
| rxjs-cse | Accepted intention to workflow construction and verification |

No independent semantic vocabulary, competing RIM schema, new DSL, or direct LLM-to-operator-chain generator. Research adapters and benchmarks live here; production integration belongs in the modular CSE implementation.

## Correctness boundaries

1. A completed, non-refusal response using a supported strict schema conforms to that schema.
2. Local runtime validation checks the provider representation and canonical model contract.
3. Semantic resolution checks evidence, relationships, compatibility and unresolved decisions.
4. Construction and independent verification check executable behavior, including time, lifetime and cancellation.

Refusal, incomplete response, invalid schema, API/transport failure, ambiguity, conflict and unsupported behavior are different outcomes. No silent behavior-changing defaults; no automatic execution of generated code.

## Existing RIM profiles

The [RIM repository](https://github.com/hansschenker/rxjs-rim) already defines two distinct profiles:

- [v0.1 concurrency reference](https://github.com/hansschenker/rxjs-rim/blob/main/spec/rim.schema.json) — four manually interpreted concurrency cases.
- [v0.2 linear workflow](https://github.com/hansschenker/rxjs-rim/blob/main/spec/linear-workflow.schema.json) — array source, projections and prefix retention with explicit nodes and symbolic bindings.

Neither is a universal RIM schema. SO-02 will audit these contracts, pin their revisions and define a loss-aware provider representation. No canonical model changes are implied.

## Documentation

- [SO-01 — Conceptual Foundations](docs/SO-01.md): purpose, semantic boundaries, reactive policies and examples.
- [SO roadmap](docs/ROADMAP.md): SO-01 through SO-07, deliverables, dependencies and acceptance gates.

## Related repositories

- [RxJS Knowledge Web](https://github.com/hansschenker/rxjs-knowledge-web) — central navigation hub.
- [CSE Plan](https://github.com/hansschenker/rxjs-cse-plan) — architectural decisions and integration roadmap.
- [CSE](https://github.com/hansschenker/rxjs-cse) — construction and execution.
- [RIM](https://github.com/hansschenker/rxjs-rim) · [RIL](https://github.com/hansschenker/rxjs-ril) — canonical intention and typed infrastructure.
- [Vocabulary](https://github.com/hansschenker/rxjs-vocabulary) · [Semantic Topology](https://github.com/hansschenker/rxjs-semantic-topology) — terminology and relationships.
- [RAG](https://github.com/hansschenker/rxjs-rag) · [RKU](https://github.com/hansschenker/rxjs-rku) · [Conceptual Foundations](https://github.com/hansschenker/rxjs-cf) — machine and human knowledge, and system-level semantics.

## Development discipline

SO-01 records the design only. Continue OP-05 and the OP-xx knowledge work as planned. Adopt no provider or API model as a permanent dependency until SO-02 and the bounded SO-03 experiment have established compatibility. Functional TypeScript, class-free application logic, explicit Observable lifetimes, Vitest, and reproducible benchmarks are the intended implementation style.

**Semantic knowledge determines meaning. Structured output constrains representation. CSE constructs the behavior.**
