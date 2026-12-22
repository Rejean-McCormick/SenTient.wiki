<!-- koa-sentient-linguistic-20261221:begin -->
> **Orientation linguistique (21 décembre 2026, candidate).** Compréhension linguistique et composition sémantique candidate; ne possède ni le dictionnaire ni le canon. Voir [[SenTient-et-ressources-linguistiques]] pour la cible, les limites et les routes vers les sources propriétaires. La description RC3 ci-dessous est historique; le profil strict et le raccord GF sont à développer/valider indépendamment.
<!-- koa-sentient-linguistic-20261221:end -->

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
