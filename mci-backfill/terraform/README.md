# Terraform: MCI Backfill Pipeline (Project 2)

Provisions the tenant registry table, the Athena workgroup and temp bucket, the
four backfill Lambdas, both IAM roles (Lambda execution and Step Function
execution), and the Step Function itself, rendered from
`../step_function/backfill.asl.json`.

## Before you `apply`

These inputs must be supplied:

- `mci_get_internal_function_arn` (and `mci_get_internal_function_name`): the
  ARN/name of mci-core's `get-internal-customer-ids` Lambda. Read these from
  the mci-core Terraform module's own outputs.
- `source_data_s3_bucket_arns`: the S3 bucket(s) backing the 4 pre-existing
  Glue tables (`action_events`, `audience_membership`, `ingested_attributes`,
  `transactions`) that `CollectCustomerIDs` reads from. This module does not
  own or create that data, only reads it. Leaving this empty means the IAM
  policies skip the S3 read statement entirely, and `CollectCustomerIDs` will
  fail with an S3 access-denied error even though Athena/Glue permissions are
  otherwise correct, worth remembering if the first live run fails oddly.
- `athena_source_database`: the Glue database holding those 4 tables.
- `mci_function_alias`: override to `$LATEST`. It defaults to `LIVE`, which
  does not exist yet (see `mci-core/terraform/README.md`).

## Building the Lambda deployment zip

Unlike mci-core's zip, this one must contain both `mci-backfill` and its
`mci-core` path dependency, since Lambda has no pip install step at runtime:

```bash
rm -rf build
pip install --target build/ ../mci-core .
(cd build && zip -r ../build/mci-backfill.zip .)
```

Do not use `-e` here. An editable install writes only `.pth` files pointing at
your local source, so the zip would contain no code.

`var.lambda_zip_path` defaults to `build/mci-backfill.zip`, relative to
`terraform/`. The commands above write to `mci-backfill/build/`, so pass
`-var="lambda_zip_path=../build/mci-backfill.zip"`.

## Verification

The pipeline was run end to end against a small seeded dataset in a dev AWS
account, then destroyed. To repeat it, follow `../scripts/seed_data/RUNBOOK.md`.

## Layout

```
provider.tf, versions.tf, variables.tf, outputs.tf   # module scaffolding
dynamodb.tf         # tenant registry table
athena.tf           # workgroup + temp bucket (with lifecycle expiry)
lambda.tf           # the 4 backfill Lambdas
iam.tf              # Lambda execution role + Step Function execution role
step_function.tf    # renders and deploys ../step_function/backfill.asl.json
```
