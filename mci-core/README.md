# MCI Core Service (Project 1)

Master Customer Index. Resolves any external customer ID to a stable internal
UUID. Every event, offer, and audience in the platform depends on this, so it
is built first. The CCPA right-to-be-forgotten Lambda also lives here.

This is the Python implementation of Project 1. The original spec is written
for Go; the section below maps that layout onto Python so the structure stays
recognizable.

## Layout

```
mci-core/
  pyproject.toml            Project metadata, pinned dev deps, lint/type/test config
  src/mci/
    handlers/               One module per Lambda entry point (Go: cmd/<lambda>/)
      get_internal_customer_ids.py
      get_external_customer_ids.py
      forget_external_customer_ids.py
    store/dynamodb/         DynamoDB key build, BatchGetItem, conditional PutItem
    model/                  Typed request/response/item shapes
    parallel/               Thread-pool for 20x parallel DynamoDB calls
    invoker/                Client library other services import to call MCI
  tests/
    unit/                   Fast tests, AWS mocked with moto
    integration/            Empty; live behavior is checked by hand
  scripts/load_test.py      Contention, latency, and throughput test against a live deploy
  terraform/                Infra: table, GSI, S3 buckets, three Lambdas, IAM
```

## Go-to-Python mapping

| Spec (Go)            | Here (Python)                  |
|----------------------|--------------------------------|
| `cmd/<lambda>/`      | `src/mci/handlers/<lambda>.py` |
| `internal/store/...` | `src/mci/store/...`            |
| `internal/parallel/` | `src/mci/parallel/`            |
| `internal/model/`    | `src/mci/model/`               |
| `api/invoker/`       | `src/mci/invoker/`             |
| goroutine pool (20x) | `ThreadPoolExecutor` (20)      |
| AWS SDK for Go       | `boto3` (preinstalled in Lambda runtime) |

`boto3` ships inside the Lambda Python runtime, so MCI Core has no native
dependencies to bundle. Later services that need compiled libraries use Lambda
layers: pandas/pyarrow in `audience-ingress`, jq in `outbound-egress`.

## Getting started

```bash
python3.12 -m venv .venv && source .venv/bin/activate
pip install -e ".[dev]"
pytest -m "not integration"     # should pass on a fresh checkout
ruff check src tests
ruff format --check src tests
mypy src
```

## The three Lambdas

- **get-internal-customer-ids**: resolves a batch of `(tenant_id, customer_id)`
  keys and creates a mapping for any that are missing. Creation uses a
  conditional write, so concurrent callers always agree on one UUID. A caller
  may supply the internal ID for a new mapping, which backfill uses.
- **get-external-customer-ids**: reverse lookup from internal UUID to external
  ID, through the `internal-customer-id-index` GSI.
- **forget-external-customer-ids**: right-to-be-forgotten. Deletes the mapping
  and writes an audit record to S3. Data keyed by the internal UUID elsewhere is
  not deleted; MCI just stops resolving it.

Callers reach MCI by Lambda invoke through `mci.invoker.client`. There is no HTTP
endpoint.

## Status

Complete: built, unit tested, deployed to a dev AWS account, and torn down.
`forget-external-customer-ids` was deployed and is unit tested, but has no
confirmed end-to-end live run yet. See `terraform/README.md` to deploy it again, including the known `LIVE`/`CANARY`
alias gap.
