# Discourse Comprehension and Semantic Memory

**Target design — December 23, 2026. Not implemented or qualified in profile 0.3.0.** Analyzing several sentences in one batch, sharing lexical resources or querying existing relations does not demonstrate cross-sentence comprehension.

## Purpose

SenTient must be able to progressively read a paragraph, article or entire document and connect the knowledge in its sentences. Every observation must remain connected to the passage motivating it, other observations used to interpret it, and competing interpretations. The engine must work without an LLM or learned model at runtime.

Teaching example (not a qualified current extraction):

> Victor Hugo was a French writer. He wrote Les Misérables. This novel was published in 1862.

| Passage | Expected candidate interpretation |
| --- | --- |
| Victor Hugo was a French writer. | Introduce a person referent; analyze occupation and nationality descriptor without imposing an uncalibrated property |
| He wrote Les Misérables. | Link "He" to that referent if the constraints and context support it; introduce a work referent and an author role |
| This novel was published in 1862. | Link "This novel" to a compatible work referent and represent the publication event with its date and precision |

The target model must not invent a Wikidata identity for an unresolved referent, assign a date more precise than the given year, or confuse the work with an edition. Occupation, nationality and publication properties, their value types and qualifiers require calibration and verification before projection.

## Proposed architecture integrated into SenTient

```mermaid
flowchart TD
    DOC["Document, revision, language"] --> SEG["Segmentation + absolute offsets"]
    SEG --> GF["GF/RGL analysis + lexical observations"]
    GF --> IR["Frames, mentions, events, operators"]
    IR --> MEM["Document semantic memory"]
    MEM --> CO["Coreferences and contextual constraints"]
    CO --> MEM
    MEM --> G["Candidate graph with evidence"]
    DIK["diK / Skope: read-only enrichment"] --> CO
    G --> REVIEW["Checks and explicit selection"]
    REVIEW --> KR["Private native projection, then separate admission"]
    KR --> REA["GF / SemantiK realization"]
```

Do not introduce a second canonical authority: the memory is local, reproducible and versioned working state. Its intermediate representation must reuse and extend current semantic frames, not create a parallel proprietary Kristal format. Its projection targets existing native contracts.

### 1. Document boundary

Retain source bytes, identity and revision, language, paragraphs, sentences, exact character spans and their correspondence with trees. Normalization must not erase mention provenance. Reuse the current documentary contract, then define an explicit extension for multi-sentence documents and analysis budgets.

### 2. Discourse referents distinct from external identities

Assign a **document-local** identifier to each candidate referent or event. One referent may have multiple mentions and multiple possible QIDs/KQs; a coreference candidate is neither an external identity nor an accepted crosswalk. Separate mentions, mention groups, external entities/records and candidate assertions.

### 3. Deterministic coreference resolution

Evaluate possible antecedents using morphology (person, gender, number), GF categories and roles, syntax, attested type constraints, discourse topic, proximity and document structure. Retain and explain alternatives using identifiable rules and evidence. Recency alone does not justify resolution.

Progressively cover personal, possessive and demonstrative pronouns, definite and nominal descriptions, repetitions, aliases, ellipses, anaphora and cataphora. Impersonal pronouns and nonexistent referents must be identified without inventing an entity.

### 4. Events and discourse relations

Track events, participants, times, values, qualifiers and relations, distinguishing what the text states from what the system infers. Recognize sequence, contrast, causation, attribution and conditional connectives only where semantically supported. Juxtaposition or sentence order does not establish causation or event chronology.

Maintain negation, doubt, modality, interrogation, quotation and reported-speech scopes; prevent a proposition subordinate to these scopes from becoming an unconditional affirmative assertion.

### 5. Composition and revision of understanding

A new sentence can clarify or contradict an earlier interpretation. Propagate compatible constraints, retain alternatives and materialize conflicts instead of overwriting them. Rules must be deterministic, bounded, auditable and independent of learned models. Preserve the connection between each hypothesis and its supporting passages and rules. An existing Skope assertion may support an interpretation but cannot fabricate one without textual evidence.

### 6. Transition to knowledge and back

Project through Kristalizer/Kit only covered structures selected within an authorized scope. Preserve distinct sources, context, roles and operators. Textual output may be realized from multiple connected assertions with coherent references; pronoun selection during realization must itself avoid ambiguity. Paragraph composition from multiple Kristals is also a target requiring qualification.

## Proposed working contract (conceptual, not a current API)

| Element | Data to retain |
| --- | --- |
| Document / segments | Identity, revision, language, fingerprint, text and offsets |
| Mentions / referents | Spans, morphology, types, candidates, groups and evidence |
| Events / frames | Participants, operators, temporality, qualifiers and alternatives |
| Links | Link type, local sources and targets, constraints and reasons |
| Observations / projection | Textual entailment to qualify, observed edges, status, explicit selection, native sources |
| State and budgets | Grammar/profile version, limits, unresolved ambiguities, conflicts, diagnostics |

Define the precise contract against actual interfaces in force. Do not present it as a published Framework schema.

## Minimum qualification before integration

1. FR/EN development corpus, then an independent paragraph corpus with expected references, mentions, events, roles and scope.
2. Positive cases: simple anaphora and context that resolves a genuine ambiguity, repeated mentions, shared events, preserved dates and qualifiers.
3. Difficult/negative cases: two compatible antecedents (remain unresolved), "it is raining" (no person), competing work and edition, topic change, negation, attribution, condition, contradiction, unstated causation.
4. Measure annotated coverage, precision and recall of coreference links, resolution/deferral rates, preservation of alternatives, scope errors, projection accuracy, provenance and budgets. Separate these measurements from earlier sentence-level pack results.
5. Reproducibility and strict/RGL non-regression checks; no candidate becomes canon through testing.
6. Demonstrate at least one genuinely independent paragraph with cross-sentence resolution and a private native composition, followed by its multilingual semantic round trip. Then extend to longer documents with a local window/state and controlled revision.

**Final success criterion:** the engine can explain why two mentions or events are connected, what it knows, what it does not know, and exactly which passages and resources support each piece of knowledge. Discourse comprehension becomes a core engine capability, not another demonstrator alongside SenTient.

See [[Validation and Risks|Validation-and-Risks]], [[Implementation Status|Implementation-Status]] and [[Architecture and Data Flow|Architecture-and-Data-Flow]].
