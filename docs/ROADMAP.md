# Structured Output workstream — SO-01–SO-07

**Established:** 2026-12-13 · **Target:** TypeScript and RxJS 7.8.2. This complementary research workstream does not replace M01–M09, RIL-xx or OP-xx. Continue OP-05 next; return to SO-02 when the semantic knowledge and supported profile scope justify it.

| ID | Milestone | Deliverable | Acceptance gate | Status |
| --- | --- | --- | --- | --- |
| SO-01 | Conceptual Foundations | README, conceptual contract, roadmap, hub registration and CSE proposal | Responsibility boundaries, canonical model ownership and limitations reviewed | Documented; review pending |
| SO-02 | Schema Contract | Audit and pin supported RIM profiles; derive strict wire schema or explicit mapping; versioned diagnostic envelope | Positive/negative fixtures, canonical runtime validation, no silent semantic loss, explicit unsupported cases | Planned |
| SO-03 | OpenAI Adapter | Functional TypeScript, one bounded BDD-to-candidate or authored intention-to-candidate slice, lazy Observable request | Mocked lifecycle and failure tests; opt-in live API check with configured compatible model and no embedded credentials | Planned |
| SO-04 | Semantic Knowledge Integration | Retrieve relevant RKU, vocabulary and CF context with stable provenance | Evidence links validated locally, irrelevant knowledge excluded where practical, untrusted context separated from instructions | Planned |
| SO-05 | Interpretation Benchmark | Human-verified expected normalized semantics; positive, negative and ambiguous cases; repeatable runs | Report structural validity, semantic accuracy, ambiguity detection, latency, cost and failure rates, with pinned inputs | Planned |
| SO-06 | Semantic Diagnostics | Missing, contradictory, unsupported and ungrounded behavior detection | No unsupported required behavior reaches construction; explicit review for assumptions; traceable diagnostics | Planned |
| SO-07 | CSE Integration | Provider-independent interpreter integrated with existing RIL, evidence resolution, RIM, Pipeline Plan and verification | Verified bounded vertical slice from authored requirement to executable workflow; no implicit subscription or effects | Planned |

## Starting point

SO-02 audits the existing [v0.1 concurrency](https://github.com/hansschenker/rxjs-rim/blob/main/spec/rim.schema.json) and [v0.2 linear workflow](https://github.com/hansschenker/rxjs-rim/blob/main/spec/linear-workflow.schema.json) contracts rather than inventing a universal schema. Record the source commit, canonical version, provider schema version and transformation limitations. Select the smallest viable profile for SO-03.

Proposed implementation areas (create when needed): schema adaptation, prompts, provider adapters, interpretation, validation, diagnostics, benchmarks and tests. Keep implementation functional and class-free except SDK-owned types. Use Vitest and virtual-time testing where appropriate; retain a deterministic mock suite independent of paid API access.

## Benchmarks

Begin with DoubleNumbers and the four independent concurrency reference cases. Then introduce Live Search and Drag and Drop when timing/lifetime coverage permits; Snake and Mario are later multi-workflow benchmarks. Compare semantically normalized representations, not literal JSON ordering or operator names. Include counterexamples and unresolved decisions. Separate model stochasticity, schema coverage and semantic validator coverage; no finite suite proves universal correctness.

## Definition of Done

Each milestone records scope, acceptance evidence, limitations, versioned dependencies and any unresolved decisions. Document actual test results, distinguish live and mocked evidence, and link accepted integration decisions to [CSE plan](https://github.com/hansschenker/rxjs-cse-plan). Future provider adapters are optional; no provider-specific type leaks into canonical RIM.

See [SO-01](SO-01.md) and the [Knowledge Web](https://github.com/hansschenker/rxjs-knowledge-web).
