# SenTient — from language to knowledge and back

**Status as of December 23, 2026.** The strict/RGL **0.3.0 candidate profile is installed** (RGL30 report). Pack 31 / profile 0.4.0 has been delivered for qualification; its Windows execution report is still pending. The RC3 version of the historical prototype is neither the strict engine version nor a production certification.

## Mission

SenTient is kOA's symbolic linguistic engine. Its mission is to transform natural-language text into structured knowledge semantics and to realize that knowledge in a human language. The strict profile uses neither LLMs nor learned models at runtime. AI can help develop the software without becoming a required runtime component.

> Natural language ⇄ grammatical and semantic structures ⇄ native Kristal ⇄ natural language.

Example: "Victor Hugo wrote Les Misérables." The engine looks for the author role, candidate identities of the work and person, and evidence of their relations. A candidate Kristal can then be constructed by the owning components under their contracts. The same content can be realized in French and English. A grammatical hypothesis, a candidate identity, an observed relation and an admitted assertion must never be confused.

## What SenTient can already do

- Analyze certain French and English constructions using native GF, the RGL resource grammar and existing lexical resources.
- Retain competing senses, identities and relations instead of arbitrarily selecting one.
- Query existing indexes and check Skope relational edges in read-only mode.
- Relate diK lexical observations, GF-WordNet functions and external identifiers without treating them as equivalent.
- In previously qualified, explicitly scoped private cycles, construct native Kristals and perform GF and SemantiK round trips in French and English.
- Report incomplete analyses, coverage limits, ambiguities and qualification failures.

**RGL30:** 24 qualification inputs; 45 of 45 strict relation pairs retained; 64 RGL candidate pairs; 15 inputs supported by at least one route, including five new inputs supported only by RGL. These are candidates, not newly admitted knowledge; the sets overlap. The general bridge from RGL analyses to native construction is being qualified through Pack 31.

## Understanding paragraphs: the next major capability

The goal is not simply to analyze independent sentences. SenTient must connect sentences within a document, resolve pronouns and references, maintain identities and track events, context and scope.

Target example: "Victor Hugo was a French writer. He wrote Les Misérables. This novel was published in 1862." Connect "He" to Victor Hugo and "This novel" to the referenced work, then compose observations with their evidence. Discourse comprehension **has not yet been qualified**; see [[Discourse Comprehension|Comprehension-du-discours]].

## Responsibilities within kOA

SenTient orchestrates resources but does not own the dictionary, external indexes or canon. GF/RGL analyze and realize language; diK provides lexical resources and resolutions; Skope provides external candidates and relations; Kristalizer, the Kit and Framework govern native objects; SemantiK contributes to their realization; EncyKlopedia provides, among other things, documentary sources. Encyclopedia's AI-assisted text processing remains a separate route.

## Navigation

- [[Architecture and Data Flow|Architecture-and-Data-Flow]] — current architecture and separation of authority.
- [[SenTient and Linguistic Resources|SenTient-et-ressources-linguistiques]] — existing resources and indexes.
- [[Implementation Status|Implementation-Status]] — evidence, limits and candidate profiles.
- [[Discourse Comprehension|Comprehension-du-discours]] — semantic memory, coreference and cross-sentence composition.
- [[Services and API|Services-and-API]] — local strict entry point and contracts.
- [[Validation and Risks|Validation-and-Risks]] — roadmap and qualification gates.
- [[AI Navigation|Navigation-IA]] — handoff instructions for people and AI assistants.
- [[RC3 History|Historique-RC3]] — preserved historical reconciliation prototype, not a required dependency of the strict engine.

Current owner documentation, contracts, AGENTS instructions and qualification results take precedence over the wiki. No implicit canon modification, activation or publication.
