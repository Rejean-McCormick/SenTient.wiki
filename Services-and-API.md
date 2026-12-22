<!-- koa-sentient-linguistic-20261221:begin -->
> **Orientation linguistique (21 décembre 2026, candidate).** Compréhension linguistique et composition sémantique candidate; ne possède ni le dictionnaire ni le canon. Voir [[SenTient-et-ressources-linguistiques]] pour la cible, les limites et les routes vers les sources propriétaires. La description RC3 ci-dessous est historique; le profil strict et le raccord GF sont à développer/valider indépendamment.
<!-- koa-sentient-linguistic-20261221:end -->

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
