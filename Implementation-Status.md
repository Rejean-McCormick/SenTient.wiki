# Implementation Status — December 23, 2026

## Baseline status

The installed candidate engine is **strict-0.3.0** (RGL30). Profile 0.4.0 is prepared in Pack 31, but its installation has not yet been attested. No production activation, exhaustiveness certification or automatic admission. Reports confirm bounded local runs, not a general measure of precision or recall.

| Capability | Status and limitations |
| --- | --- |
| Strict GF FR/EN analysis | Observed for finite construction families; does not cover the entire language |
| Native RGL FR/EN route | Installed candidate; observed compilation and witnesses; competing hypotheses and budgets |
| diK V6, V5.7 FR/EN, R4, Wikidata Lexemes, GF-WordNet | Routes consumed/observed; neither complete coverage nor automatic equivalence |
| Skope Compact | Indexed search and calibrated P31/P279/P37/P50 edges; global reverse completeness and uniqueness not established |
| Strict private native construction | Observed Fable, Italy/official language and work-author cycles in explicitly authorized scopes |
| Typed projection of existing assertions | PROJ25: 20/20 typed GF results on 10 KA, 16/20 primary SemantiK results; distinct from extraction from free text |
| Native RGL projection | Pack 31 delivered; local logic tests pass, Windows execution pending |
| Cross-sentence comprehension | To develop: memory, coreferences, events, links and evidence |
| Literals, qualifiers, time and scope from general text | Partially explored; generalization and checks required |
| General multilingual analysis | FR/EN prioritized; other languages not qualified by these packs |
| Activation / publication | Not performed; candidate profile only |

## Qualification references

| Report | Observed result |
| --- | --- |
| TYPED091 / GF10 / SA11 | Typed native structures; 20/20 GF pilot cases; 4/4 SemantiK pilot cases |
| CYCLE181 / E2E241 | Fable private documentary cycle; qualified relative comparison, not admission |
| PROJ25 | 10 existing assertions, four structures; 8 KA complete across both realization routes, including 6 fresh test cases |
| INTAKE26 | 13 inputs, 10 surface witnesses, 8 with roles, 2 complete candidate chains of previously known content |
| FED272 / REL273 | Lexical federation; 10 relation pairs after calibration across 10,098 tested combinations; 3 new documentary dossiers requiring review |
| DOC274 / BATCH275 | P37 Italy and parameterized private P50 documentary cycles |
| STRICT283 | Candidate profile 0.1.2 installed; dependencies audited; one private Petit Prince KA/KS, GF and SemantiK FR/EN |
| FED29 | Candidate profile 0.2.0 installed; 45 strict pairs across 10 of 16 inputs; all 8 STRICT283 pairs retained |
| RGL30 | Candidate profile 0.3.0 installed; 24 inputs, 45/45 strict pairs retained, 64 RGL pairs across 12 inputs, 15 supported inputs overall, 5 RGL-only, no negative-control violations in the batch |
| Pack 31 (delivered, RGL31 report pending) | Proposed profile 0.4.0; two isolated private trials, Italy documentary quotation and RGL-only Margaret Mitchell fixture; 40 local logic tests, not Windows qualification |

Strict and RGL pair sets overlap. The five new RGL-only inputs are qualification texts, not five independently documented assertions. Exact reports are located in `SenTient-Next/runs` and in the ZIPs produced by the scripts. See [[Validation and Risks|Validation-and-Risks]] for acceptance rules.

---

## Appendix — historical RC3 source review

# Implementation status

**Reviewed:** October 27, 2026, using the supplied SenTient code snapshot.  
**Declared version:** `1.0.0-RC3`. This is metadata, **not** an end-to-end acceptance result.

| Area | Code present | Status / evidence |
| --- | --- | --- |
| Flask Falcon API | Yes | `src/main.py` declares health and disambiguation handlers; needs running model and Elasticsearch |
| Semantic scoring | Yes | Context filtering, ES lookup, embedding cosine similarity, ranking; not benchmarked |
| Solr request | Yes | Async HTTP request code in `SenTientOrchestrator.java`; response parser remains incomplete |
| Java consensus | Yes | Weights 0.40/0.30/0.30 and thresholds in source; not verified end-to-end |
| Java HTTP command API | Dispatcher only | `RefineServlet.java` does not register example reconciliation/rows commands |
| DuckDB adapter | Yes | Create, insert, retrieve, count, feedback methods; no verified full integration run |
| React components | Yes | `VirtualGrid.jsx`, `ConfidenceBar.jsx` exist; complete build entry/config absent |
| JSON contracts | Yes | Logical schema exists, differs from compact Java serialization |
| Test inputs/evaluation | Yes | Scripts and small datasets exist; no measured release qualification |
| Production security/operations | Not verified | Elasticsearch security disabled in development Compose config |

## Core integration blockers

1. `parseSolrResponse` does not populate candidates from the returned JSON.
2. Java command registrations for `/command/core/reconcile` and `/command/core/get-rows` are commented out.
3. Java `sentient.layer1.*` / `sentient.layer2.*` property keys are not supplied by the checked-in YAML-like `config/core/butterfly.properties` document.
4. `Dockerfile.falcon` refers to `data/models/`, which was missing from the supplied snapshot.
5. Complete React build entry/config was not part of the supplied snapshot.
6. No integration/accuracy/latency run was performed during this documentation review.

## What counts as completed

A module having source code is not identical to a passing integration test. Mark a feature "verified" only after recording the environment, exact command, expected output, actual output, and test evidence. Historical targets of precision >0.85, recall >0.80, or sub-second latency remain **targets**, not measurements.

See [[Validation-and-Risks]] and the repository's `Docs/07_QA_AND_VALIDATION.md`.
