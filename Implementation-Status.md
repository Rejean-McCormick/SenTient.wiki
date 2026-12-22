<!-- koa-sentient-linguistic-20261221:begin -->
> **Orientation linguistique (21 décembre 2026, candidate).** Compréhension linguistique et composition sémantique candidate; ne possède ni le dictionnaire ni le canon. Voir [[SenTient-et-ressources-linguistiques]] pour la cible, les limites et les routes vers les sources propriétaires. La description RC3 ci-dessous est historique; le profil strict et le raccord GF sont à développer/valider indépendamment.
<!-- koa-sentient-linguistic-20261221:end -->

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
