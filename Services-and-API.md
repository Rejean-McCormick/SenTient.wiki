# Services, API and Local Usage

## Current strict engine

The entry point is the local Python module from the SenTient repository root. This is not yet a production HTTP service. Native GF and existing databases are resolved through the sealed profile.

PowerShell 7 example; adjust to the actual installed paths:

```powershell
Set-Location "C:\mycode\SenTient\SenTient"
$profile = "C:\mycode\SenTient-Research\SenTient-Next\profiles\strict-0.3.0\profile.json"
$inputFile = "C:\mycode\SenTient-Research\input.json"
$out = Join-Path "C:\mycode\SenTient-Research\SenTient-Next\runs" ("analysis-" + [guid]::NewGuid().ToString("N"))
py -3 -B -m src.sentient_linguistic analyze --profile $profile --input $inputFile --out $out
```

In profile 0.3.0, `analyze` runs strict and RGL; `--strict-only` is available. The output directory must be new and outside protected roots. Do not pass wiki files to the engine as though they were qualification inputs.

### Input

```json
{
  "format": "sentient.linguistic.input/1",
  "rows": [
    {"id": "trial-fr", "language": "fr", "text": "Victor Hugo a écrit Les Misérables."},
    {"id": "trial-en", "language": "en", "text": "Italian is the official language of Italy."}
  ]
}
```

This batch format accepts bounded rows (observed profile: at most 24 rows and 500 characters per row). Analyzing multiple rows together does not mean that their cross-sentence discourse is understood. An optional source field enables verification of a quotation and its provenance under `contracts.py`. A sentence without a source can be analyzed as text; it does not automatically become a fact.

### Outputs / selection

- `CANDIDATES.json`: strict observations, RGL hypotheses, statuses and alternatives.
- `RGL_ANALYSIS.json`: native witnesses, roles, scopes and compilation/binding results.
- `LEXICAL_FEDERATION.json` and `WORDNET_SUPPLY.json`: resource observations and their limits.
- `private-cycle`: exact source and explicit private selection, mandatory native checks; no canon changes.

In profile 0.3.0, private selection is limited to the strict route. Pack 31 adds the `sentient.linguistic.private-selection/2` contract (RGL route, native witness, Q/P/Q, source_scope, private_only). Treat it as an installed profile contract only after RGL31 qualification. The author test is a separately and explicitly authorized fixture, not documentary evidence.

The CLI and owner sources are authoritative: read `Docs/SENTIENT_STRICT_RUNTIME.md` and [[AI Navigation|Navigation-IA]] before running or evolving contracts. For future document processing, see [[Discourse Comprehension|Comprehension-du-discours]]; do not artificially reuse the row contract to claim a qualified document graph.

---

## Appendix — historical RC3 HTTP services

# Services, APIs, and configuration

## Development services

`docker-compose.yml` exposes the following host ports on loopback in the supplied snapshot:

| Service | Host port |
| --- | ---: |
| Solr | 8983 |
| OpenTapioca | 8080 |
| Elasticsearch | 9200 |
| Redis | 6379 |
| Falcon | 5005 |
| Java core | 3333 |

The React development script in `package.json` requests port **3000**, but no complete frontend entry/config exists in this snapshot. None of these ports should be treated as a guarantee that the corresponding service starts successfully.

## Python Falcon routes

`GET /api/v1/health` responds with a `status` string and an `elasticsearch_connected` boolean. **Inspect the boolean:** a static `healthy` status does not mean Elasticsearch is ready.

`POST /api/v1/disambiguate` consumes:

```json
{
  "surface_form": "Paris",
  "context_window": ["hotel", "expensive"],
  "candidates": ["Q90", "Q47796"],
  "limit": 2
}
```

It returns `inferred_property` and `ranked_candidates` objects with `id`, `falcon_score`, and `semantic_reason` (values depend on model/index state). The configuration caps the number of candidates processed at **3**.

## Java API boundary

A generic `/command/{module}/{action}` routing pattern exists in `RefineServlet.java`, but the example `reconcile` and `get-rows` commands are **commented out**. Thus neither the `/command/core/get-rows` request seen in the React component nor the example reconciliation command is verified operational.

## Configuration cautions

- Compose service/container DNS differs from local machine `127.0.0.1`.
- The Java code expects `sentient.layer1.solr.url` and `sentient.layer2.falcon.url`; their correct runtime assignment is not demonstrated by the checked-in YAML-like `config/core/butterfly.properties` file.
- `Dockerfile.falcon` attempts to copy `data/models/`, absent from this code snapshot.
- The Compose configuration disables Elasticsearch security: it is **development-only** until hardened.

See repository `Docs/05_WIRING_AND_CONFIG.md` and `Docs/06_API_AND_FRONTEND.md` before attempting integration or deployment.
