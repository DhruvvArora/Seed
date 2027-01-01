# Outbound Connector Engine (Project 5)

Fan out and delivery layer. Consumes the plague Kinesis stream (offer
progress events: activated, achieved, completed), looks up which connectors
a tenant has configured, applies an optional JQ transformation, and delivers
to the configured destination: webhook, cross-account Kinesis, or a JWT
OAuth protected endpoint.

This is the Python implementation of Project 5. The original spec was
written against Go; the platform standard is Python 3.12, so all Lambda
handlers, models, and delivery logic here are Python.

## Why no mci-core dependency

Unlike mci-backfill, event-ingress, and audience-ingress, this package does
not call MCI. By the time an event reaches the plague stream it has already
been identity-resolved upstream (by the offer state machine, which sits
after MCI in the pipeline), so aqueduct-distributor works entirely in terms
of internal customer UUIDs already present on the event.

## The jq dependency and its custom layer

The JQ transformation step uses the `jq` PyPI package (real libjq C
bindings), not a pure-Python JSON transform library, to match the spec's JQ
semantics exactly. AWS has no managed layer for it (unlike AWSSDKPandas for
pyarrow), so it ships as a self-built Lambda layer.

Verified before building: the `jq` package's manylinux wheel for cp312
x86_64 statically links libjq and oniguruma (confirmed via `ldd` on the
compiled extension, which showed only standard glibc dependencies). That
means the layer is just `pip install jq --target python/` zipped up, no
from-source manylinux Docker build required. The layer ARN is stored as a
Terraform variable (see `terraform/variables.tf`), the same pattern used for
the AWSSDKPandas layer in audience-ingress, except this one has no default
since it is self-published, not an AWS-managed ARN.

**This layer needs to be rebuilt and republished whenever the `jq` package
version changes, or whenever the Lambda runtime moves off cp312/Amazon
Linux 2023.**

## The three Lambdas

- **aqueduct-distributor**: the plague stream consumer. Per BatchProgress
  message, processes progress events sequentially (to preserve per-customer
  ordering) and fans out to that event's connectors concurrently via
  ThreadPoolExecutor. Owns the invocation-scoped KMS DecryptCache (created
  fresh per invocation, never at module scope) and the module-scope
  OAuthTokenCache (safe at module scope, unlike the decrypt cache; see
  crypto/kms.py and deliver/oauth.py for why these two are scoped
  differently). Retries RetryableDeliveryError up to 3 times across all
  three destination types; isolates NonRetryableDeliveryError and exhausted
  retries per connector so one bad connector never blocks the batch.
- **aqueduct-writer**: CRUD for connectors, invoked by the GraphQL API
  layer. CreateConnector, CreateIntegration (fans one integration out into
  one row per offer state), UpdateConnector, DeleteConnector (single row),
  DeleteIntegration (every row for one integration, distinct from
  DeleteConnector), ListConnectors, ListIntegrations.
- **aqueduct-reader**: a thin, read-only, batch-oriented Lambda for other
  internal AWS services that need connector configs without going through
  GraphQL. Never decrypts; returns the same destination-omitting summary
  view aqueduct-writer's reads return.

## Layout

```
src/outbound_egress/
  handlers/
    aqueduct_distributor.py   # plague stream consumer, fan out + deliver
    aqueduct_writer.py        # connector CRUD, invoked by GraphQL layer
    aqueduct_reader.py        # internal connector config loader
  model/                      # Connector, Destination, BatchProgress, etc.
  store/                      # DynamoDB access for connectors, transformations
  crypto/                     # KMS encrypt/decrypt + the invocation-scoped decrypt cache
  transform/                  # JQ transformation application
  progress/                   # BatchProgress parsing
  deliver/                    # webhook, kinesis, oauth delivery implementations
tests/unit/                   # one file per module, 61 tests total
terraform/                    # plague stream, DynamoDB tables, KMS key, 3 Lambdas, IAM
scripts/seed_data/            # RUNBOOK.md + fixtures for the live deploy-verify-destroy cycle
```

## Checks (what CI runs)

```bash
pip install -e ".[dev]"
ruff check src tests
ruff format --check src tests
mypy src
pytest -m "not integration"
```

## Deploying and verifying against real AWS

See `terraform/README.md` for the Terraform module itself (including how to
build and publish the jq layer, which must happen before the first
`terraform apply`), and `scripts/seed_data/RUNBOOK.md` for the live
deploy-verify-destroy cycle, which walks through the spec's three manual
verification scenarios: a BatchProgress event reaching a real webhook,
disabling a connector and confirming delivery stops, and creating an
mParticle integration and confirming 3 connector rows land in DynamoDB.

## Status

Complete: built, unit tested, verified live, and torn down.
