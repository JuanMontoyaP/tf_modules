# Iceberg Glue Table Module

Creates an Apache Iceberg table in AWS Glue and enables compaction and snapshot
retention optimizers.

## Usage

```hcl
module "orders_table" {
  source = "git::https://github.com/JuanMontoyaP/tf_modules.git//iceberg_glue_table"

  table_name      = "orders"
  database_name   = "analytics"
  catalog_id      = data.aws_caller_identity.current.account_id
  role_arn        = aws_iam_role.glue_optimizer.arn
  s3_bucket_name  = "example-data-lake"
  s3_bucket_prefix = "clean/"

  schema_fields = [
    { id = 1, name = "order_id", required = true, type = "string" },
    { id = 2, name = "created_at", required = false, type = "timestamp" }
  ]

  partition_fields = [
    { name = "created_at", source_id = "2", transform = "day" }
  ]
}
```

## Inputs

| Name | Type | Default | Description |
|---|---|---|---|
| `table_name` | `string` | required | Glue table name |
| `database_name` | `string` | required | Glue database name |
| `catalog_id` | `string` | required | Glue catalog ID |
| `role_arn` | `string` | required | Optimizer IAM role ARN |
| `compaction_strategy` | `string` | `binpack` | Compaction strategy |
| `snapshot_retention_period_in_days` | `number` | `7` | Snapshot retention period |
| `number_of_snapshots_to_retain` | `number` | `3` | Snapshots to retain |
| `clean_expired_files` | `bool` | `true` | Remove expired files |
| `s3_bucket_name` | `string` | required | Bucket containing table data |
| `s3_bucket_prefix` | `string` | `clean/` | S3 data prefix |
| `schema_fields` | `list(object)` | required | Iceberg schema fields |
| `partition_fields` | `list(object)` | `[]` | Partition specification |

## Outputs

| Name | Description |
|---|---|
| `table_name` | Glue table name |
| `table_arn` | Glue table ARN |
