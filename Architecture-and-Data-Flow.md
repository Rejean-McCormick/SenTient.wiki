# Architecture and Data Flow

## Target architecture and current state

The strict/RGL linguistic engine is the main direction of the redesign. The RC3 services in the appendix are reconciliation history, not mandatory dependencies.

```mermaid
flowchart TD
    T["Text + provenance"] --> A["GF / RGL: trees and surface witnesses"]
    L["diK / GF-WordNet: forms and senses"] --> A
    A --> F["Frames, roles, operators, alternatives"]
    F --> C["Lexical context / Skope graph"]
    C --> M["Discourse memory — planned"]
    C --> R["Candidate dossier, source and scope"]
    M -.-> R
    R --> V{"Explicit selection and checks"}
    V -->|Qualified private scope| K["Kristalizer + Kit / Framework"]
    K --> S["SemantiK / GF"]
    S --> O["FR / EN realization"]
    V -->|Ambiguous or unsupported| D["Defer and preserve evidence"]
```

The connections to discourse memory represent a development target, not a delivered module. Strict private cycles have been observed; private projection from RGL witnesses awaits Pack 31 qualification. Textual output alone does not establish semantic equivalence.

## Current pipeline

1. Preserve exact text, its identifier, language and, when supplied, the source and offsets.
2. Analyze using the finite strict engine and native GF/RGL; retain competing trees, scopes and budget limits.
3. Bind roles to lexical observations and identity candidates without inferring a QID/KQ from a lexical identifier.
4. Verify relevant Skope edges in read-only mode. RGL30's calibrated relations are P31, P279, P37 and P50, not the full set of Wikidata properties.
5. Return hypotheses and provenance. No candidate in a bounded search does not prove global absence.
6. For an explicit private selection and an eligible source: verify bytes and native contracts, construct a private graph, then realize and reanalyze FR/EN. Unprojected values and qualifiers remain in the evidence.
7. Any production admission must go through the responsible authorities and applicable checks; analysis never implies admission.

## Strict engine code locations

Within the SenTient repository (resolve the actual installed root through C0 and the profile):

| Code | Role |
| --- | --- |
| `src/sentient_linguistic/__main__.py`, `contracts.py` | CLI, inputs and evidence |
| `engine.py`, `syntax.py` | Orchestration and strict constructions |
| `resources.py`, `normalizer.py` | Indexed access to Skope and diK V6 |
| `federation.py`, `wordnet_supply.py` | Lexical resources and competing senses |
| `rgl_bridge.py`, `rgl_native.py`, `rgl_parse.py`, `rgl_semantics.py` | Native GF-RGL route and semantic hypotheses |
| `private_cycle.py`, `native_builder.py`, `realization.py`, `transport.py` | Private native cycle and realization |
| `rgl_projection.py` | Delivered in Pack 31: private RGL selection, qualification pending |

The semantic discourse memory design is detailed in [[Discourse Comprehension|Comprehension-du-discours]]. Do not create another dictionary, a new 121.8-million-entity index or a second canonical knowledge format for this layer.

---

## Appendix — historical RC3 prototype (October 27, 2026 review)

These observations are preserved for potential RC3 maintenance and do not describe the current strict route.

# Architecture and data flow

## Intended reconciliation funnel

```mermaid
flowchart TD
    Input[Text / cell input] --> Java[Java orchestrator]
    Java --> Solr[Solr candidate tagging]
    Solr --> Ambiguous{Multiple candidates?}
    Ambiguous -->|Yes| Falcon[Flask Falcon API]
    Ambiguous -->|No| Rank[Java weighted consensus]
    Falcon --> Rank
    Rank --> Recon[Recon judgment]
    Recon --> Sidecar[(DuckDB sidecar)]
    Sidecar -.-> UI[React virtual grid]
```

This is the **intended** flow, not a verified running trace. The Java Solr response mapping and HTTP command registration are incomplete in the provided source.

## Important code locations

- `server/solr/sentient-tapioca/`, `opentapioca/`: candidate discovery assets.
- `src/main.py`: live route declarations, ES lookups, Sentence Transformer scoring.
- `src/falcon/pipeline.py`: a separate pipeline class not directly called from the Flask handler in this snapshot.
- `modules/core/src/com/google/refine/SenTientOrchestrator.java`: async coordination, weighted judgment logic.
- `modules/core/src/com/google/refine/model/{Cell,Recon}.java`: compact persisted state and transient candidates.
- `modules/core/src/com/google/refine/storage/DuckDBStore.java`: sidecar tables and methods.
- `src/components/`: React view components without a demonstrated full build.

## Scoring semantics

Java applies **40%** sigmoid-normalized Solr popularity, **30%** Falcon semantic similarity, and **30%** spelling similarity. In the source, `Matched` is selected at >=0.85, `Ambiguous` at >=0.40, else `None`. The model and results are not calibrated or accuracy-qualified in the provided snapshot.

Falcon returns a per-candidate `falcon_score` (0–1); it is **not** the full consensus score. The configured `all-MiniLM-L6-v2` model is not the 768-dimensional model described by earlier documentation.

## Data model boundary

The logical JSON Schema (`schemas/data/smart_cell.json`) expects named fields such as `raw_value`, `fingerprint`, `status`, and `consensus_score`, whereas Java `Cell` serializes `v`, `r`, `id`, `fp`. `Recon` holds `j`, `m`, `score`; heavy candidates/features are transient or stored in DuckDB. A verified mapping layer is required to claim schema conformity.

For full technical detail, see repository `Docs/00_ARCHITECTURE_BLUEPRINT.md`, `Docs/03_CORE_LAYER.md`, and `Docs/04_DATA_DICTIONARY.md`.
