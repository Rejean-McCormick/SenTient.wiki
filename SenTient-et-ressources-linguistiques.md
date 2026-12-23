# SenTient and Linguistic Resources

**December 23, 2026 — candidate state.** The engine reuses existing resources; it owns neither the dictionary nor the canon. Its target is the bidirectional transition text ⇄ semantics ⇄ Kristal, without learned models at runtime in the strict profile.

## Resources and responsibilities

| Resource | Usage / status |
| --- | --- |
| GF Core 3.12 | Native analysis, linearization and verification of syntactic witnesses; FR/EN |
| GF-RGL | Resource grammar; native route integrated in Pack 30 from a sealed commit, with bounded qualification of constructions and operators in the corpus |
| GF-WordNet | Functions, grammatical categories, expression groups, competing senses; do not confuse function, synset, PWN offset and ILI |
| WordNet / CILI / VerbNet | Semantic resources and bridges observed in earlier audits; roles and mappings need extension/qualification, without assuming complete coverage |
| diK V6 | Native direct Q/P label resolution, explicit modes and locale; reuse sealed source |
| diK Collection V5.7 | FR/EN lemmas/forms and UIDs, access to existing indexes; UID ≠ QID/KQ |
| diK R4 | Candidate sense federation, read-only; retain locale, provenance and alternatives |
| Wikidata Lexemes | Lemmas/forms and candidate lexeme/sense links; FR/EN/SQ in the resource, FR/EN in qualification |
| Skope Compact | External graph and candidates; 121,780,373 entities processed according to index metadata; calibrated relation reads, no automatic merging |
| EncyKlopedia | Documentary resources and sources, indexes and mirrors; qualify access source by source |
| Kristalizer / Kit / Framework | Construction, validation and contracts for native objects, separating private scope from canon |
| SemantiK | Realization from knowledge; bounded FR/EN native tests |

## Existing indexes: do not rebuild

The D: drive audit disproved the assumption that a large reverse index of Skope needed to be rebuilt: the `name` table includes `idx_name_norm`. In read-only mode, the packs observed indexed query plans for labels, identifiers and edges. Earlier `SCAN entity` plans on label columns in the entity table could not establish the absence of every reverse index.

Examples of observed paths (resolve through the actual profile; do not hardcode these paths as universal requirements):

- `D:/EncyKlopedia/30_working/wikidata/wikidata.compact.sqlite`
- `D:/diK/lexical/collection-v57/fr.sqlite3` and `en.sqlite3`
- `D:/EncyKlopedia/30_working/lexical/wikidata/wikidata.lexemes.fr-en-sq.sqlite`
- R4 and V6: exact paths, fingerprints and scopes are recorded in the local profile.

Reverse-index producer normalization is not fully qualified. A bounded search without a hit is not proof of absence and exact global coverage has not been established. The `mul` code is neutral; it does not attest a French or English translation. Lexical sources deferred because of sidecars or their contracts are not declared production-usable.

## Open-source foundations

OpenRefine, OpenTapioca and Falcon informed the RC3 reconciliation prototype. Ninai, Udiron, GF-Core, GF-RGL, GF-WordNet and Wikidata-Toolkit are among the research resources cloned by the owner; local presence does not imply that every resource has been integrated into the engine. Do not reintroduce learned-model dependencies or transform SenTient into a RAG engine. Respect source versions, licenses and contracts.

## Handoff order

Read [[AI Navigation|Navigation-IA]], [[Architecture and Data Flow|Architecture-and-Data-Flow]], [[Implementation Status|Implementation-Status]] and [[Discourse Comprehension|Comprehension-du-discours]]. Historical research and qualifications remain available in the reports, and owners remain the authorities. Maintain the distinction between observed source, candidate, documentary evidence, existing assertion and admission.
