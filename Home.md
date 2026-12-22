<!-- koa-sentient-linguistic-20261221:begin -->
> **Orientation linguistique (21 décembre 2026, candidate).** Compréhension linguistique et composition sémantique candidate; ne possède ni le dictionnaire ni le canon. Voir [[SenTient-et-ressources-linguistiques]] pour la cible, les limites et les routes vers les sources propriétaires. La description RC3 ci-dessous est historique; le profil strict et le raccord GF sont à développer/valider indépendamment.
<!-- koa-sentient-linguistic-20261221:end -->

# SenTient

**Semantic Entity Intelligent Transformation** — a hybrid entity-reconciliation and contextual disambiguation project aimed at Wikidata/Wikibase knowledge graphs.

**Declared version:** `1.0.0-RC3` (`package.json`, `config/orchestration/environment.json`)  
**Snapshot reviewed:** October 27, 2026  
**Status:** Components implemented in source, **end-to-end integration not verified**. No production-readiness or benchmark guarantee is implied by the version label.

SenTient is more than a conceptual design: this source snapshot includes a Flask semantic service, Java reconciliation/scoring classes, a DuckDB storage adapter, Solr/OpenTapioca assets, JSON schemas, and React components. It is also **not** a demonstrated fully integrated release. This wiki describes what the snapshot actually contains and explicitly marks gaps.

## Architecture

The intended reconciliation path is:

1. **Entity discovery:** Solr/OpenTapioca-style candidate lookup from raw text.
2. **Contextual disambiguation:** Flask/Sentence Transformers scores candidates against Elasticsearch descriptions and may infer a Wikidata property.
3. **Adjudication:** Java combines popularity (40%), Falcon context (30%), and normalized spelling similarity (30%).
4. **State and persistence:** OpenRefine-derived `Cell`/`Recon` models and DuckDB sidecar tables track candidate state and feedback.
5. **UI:** a React virtual grid and confidence bar are present as components, pending verification of a complete frontend.

**Important:** the Java Solr response parser currently returns an empty list, and SenTient's servlet command handlers are not registered in the supplied source. The design is therefore **not an operational end-to-end pipeline in this snapshot**.

See [[Architecture-and-Data-Flow]] for source-by-source implementation details.

## Current source-level capabilities

| Component | Available code | Not yet demonstrated |
| --- | --- | --- |
| Falcon service | `GET /api/v1/health`, `POST /api/v1/disambiguate` in `src/main.py` | End-to-end deployed service with indexed Elasticsearch and reproducible QA |
| Solr/OpenTapioca | Solr configuration, tagging requests, bundled OpenTapioca source | A populated index and working Java candidate parser |
| Java orchestrator | Async requests, consensus scoring, matching threshold branches | Functional registered HTTP commands and successful integration |
| DuckDB sidecar | Tables, inserts, row reads, feedback-log method | Persisted/rehydrated UI flow tested at scale |
| React UI | Virtual grid and confidence bar source components | Complete build, server connectivity, production security |

## Version and maturity

Older technical documents labelled the architecture `1.0.0-FINAL` and `IMPLEMENTED`, while the root README and project metadata declare `1.0.0-RC3`. Neither label alone proves operational readiness. We use **`1.0.0-RC3` as the declared metadata version** and describe individual modules as *implemented in source* or *integration pending*. Accuracy, recall, throughput and latency have **not** been measured or established from this archive.

## Getting started safely

1. Read the root repository `README.md` and the capitalized `Docs/` directory.
2. Inspect `docker-compose.yml` and run `docker compose config` before any experimental build.
3. Check known issues: missing `data/models/` needed by a Dockerfile `COPY`, unregistered Java command handlers, incomplete Solr response parsing, and missing root frontend entry/build files in this snapshot.
4. Do not expose the development services publicly: the checked-in Compose file disables Elasticsearch security.
5. If a Falcon service runs, use `GET /api/v1/health`, and check **`elasticsearch_connected`** rather than trusting only the static `healthy` field.

## Wiki pages

- [[Implementation-Status]] — verified source features and gaps
- [[Architecture-and-Data-Flow]] — modules, scoring, data contracts and sidecar
- [[Services-and-API]] — routes, config, ports and setup cautions
- [[Validation-and-Risks]] — tests, priorities, and release gates

The repository documentation provides more detailed implementation references: `Docs/00_ARCHITECTURE_BLUEPRINT.md` through `Docs/07_QA_AND_VALIDATION.md` (capital **D**). This wiki is a guide to the project; it is not a substitute for the code or reproducible test results.
