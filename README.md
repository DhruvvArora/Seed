# Seed Platform

The data foundation for a marketing personalization platform: identity
resolution, historical migration, event ingestion, audience membership, and
outbound delivery. Five Python 3.12 services on AWS, modeled on Formation's
architecture and built to production standards as a solo project.

Nothing is running right now. Each service was deployed to a dev AWS account,
verified live, and torn down to avoid idle cost.

## Services

| # | Service | Folder | What it does | Status |
|---|---------|--------|--------------|--------|
| 1 | MCI Core | [`mci-core/`](mci-core/) | Maps any external customer ID to a stable internal UUID, with race-safe creation, reverse lookup, and a right-to-be-forgotten Lambda | complete |
| 2 | MCI Backfill | [`mci-backfill/`](mci-backfill/) | Step Function that migrates historical customer IDs from Athena into MCI | complete |
| 3 | Event Ingress | [`event-ingress/`](event-ingress/) | REST API and mParticle webhook that validate, resolve, and route events to Kinesis | complete |
| 4 | Audience Ingress | [`audience-ingress/`](audience-ingress/) | Loads audience membership from S3 CSVs (batch) and Kinesis (streaming) | complete, one producer not wired (see below) |
| 5 | Outbound Connector Engine | [`outbound-egress/`](outbound-egress/) | Delivers offer progress events by webhook, cross-account Kinesis, or JWT OAuth | complete |

"Complete" means built, unit tested, verified in a live AWS run, and torn down,
with the exceptions listed under [Known gaps](#known-gaps).

## How it fits together

```mermaid
flowchart LR
  client[REST clients] -->|POST /event| p3[Event Ingress]
  mp[mParticle] -->|POST /mparticle| p3
  hist[(Athena history)] --> p2[MCI Backfill]
  csv[S3 audience CSV] --> p4[Audience Ingress]
  p2 --> p1[MCI Core]
  p3 --> p1
  p4 --> p1
  p1 --> mci[(DynamoDB index)]
  p3 --> streams[[transactions-internal<br/>action-internal]]
  p3 -.->|not wired yet| ae[[audience-events]]
  ae --> p4
  p4 --> members[(Membership:<br/>DynamoDB and S3 parquet)]
  streams -.-> engine[Offer engine<br/>not in this repo]
  members -.-> engine
  engine -.-> plague[[plague]]
  plague --> p5[Outbound Connector Engine]
  p5 --> dest[Webhook, Kinesis, OAuth]
```

Dotted lines are connections this repo does not implement. The offer engine,
campaign UI, and GraphQL layer are outside its scope, so the connector engine
is exercised with synthetic `plague` records.

Services 2, 3, and 4 all reach MCI through the same invoker client
(`mci.invoker.client`), which invokes the MCI Lambda. That keeps one write path
into the identity table.

## Stack

Lambda, Kinesis, DynamoDB, Step Functions, Athena, S3, API Gateway, EventBridge,
SNS, and KMS, all provisioned with Terraform in `us-east-2`. Checks are ruff,
mypy, and pytest, with moto standing in for AWS.

## Repo layout

Each service is a self-contained Python package with its own `pyproject.toml`,
`src/`, `tests/`, and `terraform/`. CI (`.github/workflows/ci.yml`) runs one job
per service on every pull request and on pushes to `main` and `develop`.

## Running the checks

Python 3.12 is required. No AWS account is needed. From the repo root:

```bash
python3.12 -m venv .venv && source .venv/bin/activate

cd mci-core            # or any other service folder
pip install -e ".[dev]"
ruff check src tests
ruff format --check src tests
mypy src
pytest -m "not integration"
```

`mci-backfill`, `event-ingress`, and `audience-ingress` depend on `mci-core`,
which is not on PyPI. Install both together in those folders:

```bash
pip install -e ../mci-core -e ".[dev]"
```

## Deploying

Deploy `mci-core` first: services 2, 3, and 4 need its function name and ARN.
`outbound-egress` stands alone, but its jq Lambda layer must be published before
the first apply.

- MCI Core: [`terraform/README.md`](mci-core/terraform/README.md)
- MCI Backfill: [`RUNBOOK.md`](mci-backfill/scripts/seed_data/RUNBOOK.md)
- Event Ingress: [live run steps in the README](event-ingress/README.md#live-run-runbook)
- Audience Ingress: [`RUNBOOK.md`](audience-ingress/scripts/seed_data/RUNBOOK.md)
- Outbound Connector Engine: [`RUNBOOK.md`](outbound-egress/scripts/seed_data/RUNBOOK.md)

## Known gaps

- **Audience events from mParticle are not wired end to end.** Event Ingress
  logs and skips `audience_membership_change_request` batches, so nothing
  publishes to `audience-events` yet. The consumer is tested with synthetic
  records. See [`audience-ingress/README.md`](audience-ingress/README.md#cross-project-follow-ups).
- **Lambda aliases (`LIVE`/`CANARY`) do not exist in Terraform.** Callers
  default to `LIVE`, so every dev deploy overrides `mci_function_alias` to
  `$LATEST`. See [`mci-core/terraform/README.md`](mci-core/terraform/README.md).
- **The forget Lambda has no confirmed live run.** It was deployed and is unit
  tested, but has not been verified end to end on AWS.
- **There are no automated integration tests.** Live behavior was checked by
  hand using the runbooks.
