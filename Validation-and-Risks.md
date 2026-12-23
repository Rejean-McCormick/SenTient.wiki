# Validation, Risks and Roadmap

## Invariant final goal

**A permanent symbolic linguistic engine for knowledge comprehension and realization, able to progressively process whole documents without learned models in the strict runtime profile.**

Converge toward this goal rather than multiplying independent pilots or building a parallel system. AI that develops the code must not become SenTient's interpretation engine.

## Convergence sequence

| Stage | Work and exit gate |
| --- | --- |
| A — Consolidation | RGL30 installed candidate: retain 45/45 strict pairs and five RGL-only inputs; qualify Pack 31 with private native cycles and separate fixture provenance checks |
| B — Typed semantics | Connect projection of literals and qualifiers previously explored in PROJ25 to source analysis; preserve negation, questions, modality, time, quantities and n-ary relations without invention |
| C — Discourse comprehension | Develop local document semantic memory, coreferences, events and cross-sentence links. See [[Discourse Comprehension|Comprehension-du-discours]]. Make cross-sentence tests a first-class requirement |
| D — Independent qualification | FR/EN documentary corpora distinct from development examples; assess analyses, identities, roles, links, provenance, abstentions, ambiguity, round trips and costs |
| E — Operation | Stabilize contracts, budgets and sealed caches, logs, authority review and integration into the existing system; activate only by explicit decision |

Stages B and C can share the same intermediate semantic representation; do not accumulate incompatible private conversions. No stage should replace owner resources with unauthorized copies.

## Risks and safeguards

- A label match or lexical sense is not an identity. An external edge does not establish that the sentence asserts that relation.
- A negative, uncertain, hypothetical, interrogative or reported statement must not become an unconditional affirmative assertion outside its scope.
- Ambiguous resolution retains alternatives. Budget exhaustion is distinct from a missing result.
- A quotation with verified bytes is not by itself evidence of entailment, truth or documentary credibility.
- A qualification fixture must remain in a separate private scope and must not be presented as an external source.
- A surface round trip is not general semantic equivalence; test roles and operators.
- Lock versions, paths, read-only index access, permissions and fingerprints. On drift, inspect the delta; do not erase owner edits or disable safeguards.
- Avoid building massive indexes; verify existing query plans, limits and runtime cost.
- A missing result in a bounded batch or route is not negative evidence at graph scale.
- Production allocation, admission, publication or activation are separate operations, not performed by private qualification.

## What constitutes qualification

Identified inputs, profiles, compilers and data; reproducible commands; expected and actual outcomes; negative controls; independent corpus comparisons; source receipts and native evidence. Distinguish observed results, architectural proposals and delivered components not yet executed.

Do not convert the 15 supported inputs among 24 RGL30 corpus entries into precision or general language-coverage rates. Development examples are not an independent benchmark.

---

## Appendix — historical RC3 maintenance requirements

# Validation, risks, and next steps

## Evidence level

This wiki was refreshed by comparing a **source-code snapshot** with existing project documentation. It was **not** verified against a running production installation, populated search index, Java build, or benchmark run.

## Highest-priority verification work

1. Make `SenTientOrchestrator.parseSolrResponse` produce real `ReconCandidate` records and test with known Solr JSON fixtures.
2. Register and test concrete Java HTTP commands (`reconcile`, `get-rows`) with correct request/response shapes.
3. Reconcile Java property keys and correct inter-container Solr/Falcon endpoint URLs.
4. Fix the Falcon container's missing `data/models/` build source and verify its model/index startup.
5. Provide the missing complete frontend build entry/config, then test virtual-grid API calls.
6. Compare logical SmartCell JSON Schema to serialized Java `Cell`/`Recon`, including score units and judgments.
7. Add integration, security, and performance gates before considering a production deployment.

## Benchmarks

The bundled `datasets/` files are **small samples**. The old documentation described a 5,000+-question LC-QuAD file and specific precision/recall/latency goals, but the provided source does not establish those dataset sizes or performance results. Use versioned fixtures, explicit data splits, and reproducible measurements.

## Security

The development Compose file binds services to the host loopback but disables Elasticsearch authentication. Do not publish these ports directly or describe this as a production-safe deployment without authentication, authorization, and network review.

## Release statement

Project metadata declares `1.0.0-RC3`. This is a repository label, **not** independent evidence of a production-ready release. Older `FINAL` / `IMPLEMENTED` headings must not be used as operational certification.

See [[Implementation-Status]], repository `Docs/07_QA_AND_VALIDATION.md`, and the code paths listed there.
