# rag-on-azure

A production-shaped Retrieval-Augmented Generation application on Microsoft Azure, built as a reference implementation of LLMOps discipline: Bicep IaC, FastAPI + LangGraph, and multi-tenant via JWT-driven OData filters. No long-lived secrets in the deployed runtime. Intended for portfolio reviewers and LLMOps practitioners studying production patterns; forks are welcome as architectural reference.

## Live demo

The deployed dev stack runs at `https://rag-dev-ca.ashybay-7602179f.swedencentral.azurecontainerapps.io`. Auth-free probes are public; `/query` requires a JWT minted via [`scripts/mint-token.py`](scripts/mint-token.py).

**Quickest verification** — chains healthz → readyz → signed `/query` against the live stack:

```bash
make smoke
```

Or step-by-step:

```bash
FQDN="https://rag-dev-ca.ashybay-7602179f.swedencentral.azurecontainerapps.io"

# Liveness — auth-free
curl -s "$FQDN/healthz"
# {"status":"ok"}

# Readiness — auth-free, pings each runtime client
curl -s "$FQDN/readyz"
# {"status":"ready","checks":{"openai":"ok","search":"ok","key_vault":"ok"}}

# Prometheus exposition — auth-free, public per design (see docs/security.md)
curl -s "$FQDN/metrics" | head -20

# Real query — admin-or-tenant JWT required
TOKEN=$(python scripts/mint-token.py demo)
curl -s "$FQDN/query" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"question":"What does PS26/3 say about commission disclosure?","top_k":5}' \
  | jq .
```

## Architecture

```mermaid
flowchart TB
    subgraph GH[GitHub]
        Repo[rag-on-azure repo]
        CI[GitHub Actions ci.yml<br>8 jobs]
        GHCR[(GHCR<br>container registry)]
    end

    subgraph Azure[Azure — rg-dev — Sweden Central]
        AAD[(Microsoft Entra ID<br>OIDC federation)]
        CAE[Container Apps Environment]
        CA[Container App<br>FastAPI + LangGraph]
        AOAI[(Azure OpenAI<br>gpt-4o + text-embedding-3-small)]
        AISearch[(Azure AI Search<br>corpus index)]
        KV[(Key Vault<br>jwt-signing-key)]
        LAW[(Log Analytics<br>+ Application Insights)]
        MI[Managed Identity]
    end

    User[Client<br>JWT bearer] -->|POST /query| CA
    CA -->|MI: Cognitive Services User| AOAI
    CA -->|MI: Search Index Reader| AISearch
    CA -->|MI: Key Vault Secrets User| KV
    CA --> LAW

    Ingest[ingest pipeline<br>fetch / chunk / index] -->|MI: Search Contributor| AISearch
    Ingest -->|MI: embeddings| AOAI

    CI -->|OIDC<br>no secrets| AAD
    AAD -->|Owner on RG| Azure
    CI -->|build + push| GHCR
    GHCR -->|sha-pinned image| CA
```

CI runs eight jobs on every push to `main`:

`lint` → `gitleaks` → `bicep-validate` → `unit-tests` → `integration-tests` → `build` → `bicep-whatif` → `deploy`. The Azure jobs run only when the `AZURE_DEPLOYED` variable is `true`. See [CI variables](#ci-variables). OIDC-federated; no service principal secret in repo settings. Full topology in [`docs/architecture.md`](docs/architecture.md).

## Quick start

```bash
git clone git@github.com:berkayildi/rag-on-azure.git && cd rag-on-azure
az login                                            # tenant + sub the dev RG lives in
make plan                                           # az deployment group what-if; read-only
make apply                                          # azd provision; ~3 min for a fresh RG
cd ingest && python -m ingest all && cd ..          # seed the corpus into AI Search
make smoke                                          # verify end-to-end (healthz + readyz + signed /query)
```

That's the five-line summary. The real day-1 runbook (OIDC bootstrap, JWT key plumbing and CI variables) lives in [`docs/deployment.md`](docs/deployment.md).

## Tech stack

| Layer | Components |
|---|---|
| **Azure platform** | Container Apps (scale-to-zero), Azure AI Search (Free SKU, hybrid BM25 + HNSW vector), Azure OpenAI (`gpt-4o@2024-11-20` + `text-embedding-3-small`), Key Vault (RBAC), Log Analytics + Application Insights, system-assigned Managed Identity |
| **Application** | FastAPI 0.115+ (async-first), LangGraph 2.x (linear `understand → retrieve → generate`), Pydantic v2 models throughout, `prometheus-client` for `/metrics`, `pyjwt[crypto]` RS256 verification |
| **Infrastructure** | Bicep (modular, 6 modules), GitHub Actions (8 jobs), OIDC federation to Microsoft Entra ID (no long-lived service principal secret), Release Please for versioning |
| **Observability** | `prometheus-client` `/metrics` endpoint with retrieval/generation/total histograms (LLM-tuned buckets, not HTTP defaults), Application Insights for traces and logs, structured logging with `run_id` correlation on `/ingest` |
| **Security tooling** | `gitleaks` (pre-commit + CI step, version-pinned), GitHub secret scanning + push protection, `mypy --strict` |

## Project structure

```
rag-on-azure/
├── .github/workflows/ci.yml      # 8-job pipeline: lint, test, build, deploy
├── infra/                        # Bicep (main + 6 modules: search, openai, containerapp, keyvault, monitor)
├── app/                          # FastAPI + LangGraph; production code path
│   ├── src/rag_on_azure/         # api/, nodes/, clients/, metrics, settings, auth, key_vault
│   └── tests/                    # unit + integration; 168 tests pass
├── ingest/                       # corpus pipeline (fetch + chunk + index); idempotent content-hash sweep
│   ├── src/ingest/               # CLI + 4 modules
│   └── corpus_manifest.yaml      # 9 sources: FCA Policy Statements / Consultations / Finalised Guidance + HMRC guidance
├── scripts/                      # bootstrap-oidc.sh, mint-token.py, seed-corpus.sh
└── docs/
    ├── architecture.md           # onboarding-grade reference (Mermaid + components)
    ├── deployment.md             # day-1 runbook
    ├── security.md               # threat model + secret inventory + per-route auth posture
    └── design/rag-on-azure.md    # full design spec, single source of truth
```

## Documentation

- [`docs/architecture.md`](docs/architecture.md) — request-flow diagram, component boundaries, audit-grade invariants
- [`docs/deployment.md`](docs/deployment.md) — clean-checkout to first green CI
- [`docs/security.md`](docs/security.md) — threat model, secret inventory, per-route auth posture, hardening upgrades
- [`docs/design/rag-on-azure.md`](docs/design/rag-on-azure.md) — full design spec (canonical source of truth, ~600 lines)
- [`AGENTS.md`](AGENTS.md) — operational quirks (the things that cost 10+ minutes the first time) plus working notes for AI agents (Claude Code) that contribute to this repo

## API surface

- `POST /query` — admin-or-tenant JWT, the only route that touches the LangGraph
- `GET /healthz` — auth-free liveness probe
- `GET /readyz` — auth-free readiness probe; pings each runtime client
- `GET /metrics` — auth-free Prometheus exposition (counters + LLM-tuned histograms + standard process collectors)
- `POST /ingest` — admin-only (`tenant_admin` JWT claim); schedules the corpus pipeline as a background task and returns 202 + `run_id`

Full route specifications including auth posture and metric definitions in [`docs/design/rag-on-azure.md`](docs/design/rag-on-azure.md) §3.4.

## Roadmap

Items deferred from v1 and tracked for a future v0.x release:

- **Azure Pipelines mirror.** The original v1 spec called for an `azure-pipelines.yml` mirror of the GitHub Actions pipeline (target audience: Azure DevOps shops). Deferred because GitHub Actions is now the canonical CI (8 jobs, OIDC) and a partial mirror would be worse than none. Full rationale in [`docs/design/rag-on-azure.md`](docs/design/rag-on-azure.md) §6.2.
- **Two-app-registration split for CI federated identity.** Today, one AAD app holds both `:ref:refs/heads/main` and `:pull_request` federated credentials. Branch protection is the load-bearing control. Production posture splits into a PR-scoped Reader app and a main-scoped Owner app. See [`docs/security.md`](docs/security.md).
- **Multi-tenant scaling.** `queries_total` is labelled by `tenant_id`. Cardinality grows linearly with tenant count; demo has one. Documented to revisit at >100 tenants.
- **`GET /ingest/{run_id}`** status endpoint for the admin pipeline. Run IDs flow into structured logs today; a polling endpoint adds operational ergonomics for long-running ingests.
- **Container Apps Job for `/ingest`.** Scheduling the corpus pipeline as a FastAPI `BackgroundTasks` callback works for the demo but is susceptible to scale-to-zero kill mid-run (idempotent retry recovers, but a Job is the prod-grade move).

## CI variables

`ci.yml` reads these repository variables. None are secrets: Azure login uses OIDC federation. The Azure jobs run only when `AZURE_DEPLOYED` is `true`. Otherwise CI runs lint, tests and build only.

| Variable                | Used by                    | Value                                                      |
| ----------------------- | -------------------------- | ---------------------------------------------------------- |
| `AZURE_DEPLOYED`        | `bicep-whatif`, `deploy`   | `true` to run the Azure jobs. Unset or `false` skips them  |
| `AZURE_CLIENT_ID`       | Azure login                | Client ID of the OIDC-federated Entra app                  |
| `AZURE_TENANT_ID`       | Azure login                | Entra tenant ID                                            |
| `AZURE_SUBSCRIPTION_ID` | Azure login                | Subscription that holds the resource group                 |
| `AZURE_RESOURCE_GROUP`  | `bicep-whatif`, `deploy`   | Target resource group, e.g. `rg-dev`                       |
| `AZURE_LOCATION`        | `bicep-whatif`, `deploy`   | Azure region, e.g. `swedencentral`                         |

`scripts/bootstrap-oidc.sh` creates the Entra app and prints the commands for the five `AZURE_*` IDs. Set `AZURE_DEPLOYED` by hand. Runtime settings for the app are in [`.env.example`](.env.example).

## Licence

Released under the [MIT Licence](LICENSE).
