<!-- koa-sentient-linguistic-20261221:begin -->
> **Orientation linguistique (21 décembre 2026, candidate).** Compréhension linguistique et composition sémantique candidate; ne possède ni le dictionnaire ni le canon. Voir [[SenTient-et-ressources-linguistiques]] pour la cible, les limites et les routes vers les sources propriétaires. La description RC3 ci-dessous est historique; le profil strict et le raccord GF sont à développer/valider indépendamment.
<!-- koa-sentient-linguistic-20261221:end -->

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
