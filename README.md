# Terraform AWS Modules

Reusable Terraform modules for provisioning AWS infrastructure. Modules can be
consumed directly from this repository without publishing them to a Terraform
registry.

## Requirements

- Terraform 1.0 or later
- AWS provider configured with appropriate credentials and permissions
- An AWS account and region

## Using a module

Reference a module directory from this repository with a Git source URL:

```hcl
module "network" {
  source = "git::https://github.com/JuanMontoyaP/tf_modules.git//network"

  project_name = "example"
  vpc_cidr     = "10.0.0.0/16"
  subnet_count = 2
}
```

To pin a module to a release tag or commit, add a ref:

```hcl
source = "git::https://github.com/JuanMontoyaP/tf_modules.git//network?ref=v1.0.0"
```

Run Terraform after adding a module:

```bash
terraform init
terraform validate
terraform plan
terraform apply
```

## Modules

### `network`

Creates a VPC with public and private subnets, an internet gateway, and one NAT
gateway for each availability-zone subnet pair.

| Input | Type | Default | Description |
|---|---|---|---|
| `project_name` | `string` | required | Project name used for resource naming |
| `vpc_cidr` | `string` | `10.0.0.0/16` | CIDR block for the VPC |
| `subnet_count` | `number` | `2` | Number of public and private subnets |

Key outputs: `vpc_id`, `vpc_arn`, `public_subnet_ids`,
`private_subnet_ids`, `public_cidrs`, `private_cidrs`, `public_azs`, and
`private_azs`.

### `iam_role`

Creates an IAM role, optional inline policies, and optional managed policy
attachments.

| Input | Type | Default | Description |
|---|---|---|---|
| `role_name` | `string` | required | IAM role name |
| `assume_role_policy` | `string` | required | Trust policy document |
| `policies` | `map(string)` | `{}` | Inline policy names and documents |
| `policy_attachments` | `map(string)` | `{}` | Policy names and managed policy ARNs |

Outputs: `name` and `arn`.

### `s3`

Creates an S3 bucket.

| Input | Type | Default | Description |
|---|---|---|---|
| `bucket_name` | `string` | required | S3 bucket name |
| `bucket_namespace` | `string` | `global` | S3 bucket namespace |
| `enable_force_destroy` | `bool` | `true` | Remove objects when destroying the bucket |

Outputs: `bucket_name`, `arn`, `id`, and `uri`.

### `sg`

Creates a security group and configurable ingress and egress rules.

| Input | Type | Default | Description |
|---|---|---|---|
| `sg_name` | `string` | required | Security group name |
| `vpc_id` | `string` | required | VPC where the security group is created |
| `ingress_rules` | `map(object)` | `{}` | Ingress rule configuration |
| `egress_rules` | `map(object)` | allow all outbound | Egress rule configuration |

Outputs: `sg_id`, `sg_name`, `ingress_rule_ids`, and `egress_rule_ids`.

### `rds`

Creates an RDS database instance, DB subnet group, and security group.

| Input | Type | Default | Description |
|---|---|---|---|
| `identifier` | `string` | required | Unique RDS instance name |
| `engine` | `string` | `mysql` | Database engine |
| `engine_version` | `string` | `8.0` | Database engine version |
| `instance_class` | `string` | `db.t3.micro` | RDS instance class |
| `allocated_storage` | `number` | `20` | Initial storage in GB |
| `max_allocated_storage` | `number` | `100` | Maximum autoscaled storage in GB |
| `db_name` | `string` | `mydb` | Initial database name |
| `username` | `string` | required | Master username |
| `password` | `string`, sensitive | required | Master password |
| `subnet_ids` | `list(string)` | required | Subnets for the DB subnet group |
| `vpc_id` | `string` | required | VPC for the database security group |

The module also supports backup, maintenance, encryption, deletion protection,
public access, storage, Multi-AZ, and custom ingress settings. Outputs:
`rds_endpoint`, `rds_address`, and `rds_database`.

### `glue_job`

Uploads a local Python script to S3 and creates an AWS Glue ETL job.

| Input | Type | Default | Description |
|---|---|---|---|
| `scripts_bucket` | `string` | required | Bucket for the uploaded script |
| `script_key` | `string` | required | S3 key for the script |
| `source_script` | `string` | required | Local script path |
| `glue_job_name` | `string` | required | Glue job name |
| `glue_job_role_arn` | `string` | required | IAM role ARN |
| `retry_limit` | `number` | `1` | Maximum retry count |
| `number_of_workers` | `number` | `2` | Number of workers |
| `worker_type` | `string` | `G.1X` | Worker type |
| `execution_class` | `string` | `FLEX` | `STANDARD` or `FLEX` |
| `glue_version` | `string` | `5.1` | AWS Glue version |
| `default_args` | `map(string)` | required | Job default arguments |

Optional VPC connections can be supplied with `connections`. Outputs:
`arn` and `name`.

### `step_function`

Creates a Step Functions state machine with CloudWatch logging and optional X-Ray
tracing.

| Input | Type | Default | Description |
|---|---|---|---|
| `state_machine_name` | `string` | required | State machine name |
| `role_arn` | `string` | required | IAM role ARN |
| `definition_file` | `string` | required | YAML state machine definition |
| `type` | `string` | `STANDARD` | `STANDARD` or `EXPRESS` |
| `publish` | `bool` | `false` | Publish a state machine version |
| `tracing_enabled` | `bool` | `false` | Enable X-Ray tracing |
| `log_level` | `string` | `ALL` | `ALL`, `ERROR`, `FATAL`, or `OFF` |
| `log_retention_in_days` | `number` | `3` | CloudWatch log retention |

Outputs: `sm_arn`, `sm_name`, `cw_lg_arn`, and `cw_lg_name`.

### `iceberg_glue_table`

Creates an Apache Iceberg table in AWS Glue and enables compaction and snapshot
retention optimizers.

| Input | Type | Default | Description |
|---|---|---|---|
| `table_name` | `string` | required | Glue table name |
| `database_name` | `string` | required | Glue database name |
| `catalog_id` | `string` | required | Glue catalog ID |
| `role_arn` | `string` | required | Optimizer IAM role ARN |
| `s3_bucket_name` | `string` | required | Bucket containing table data |
| `s3_bucket_prefix` | `string` | `clean/` | Data location prefix |
| `schema_fields` | `list(object)` | required | Iceberg schema fields |
| `partition_fields` | `list(object)` | `[]` | Optional partition specification |

Compaction defaults to `binpack`, with three snapshots retained for seven days.
Both retention settings and optimizer behavior can be configured through module
inputs. Outputs: `table_name` and `table_arn`.

## Development

Format and validate the Terraform files:

```bash
terraform fmt -recursive
terraform init -backend=false
terraform validate
```

Validation should be run from a configuration that consumes the modules, because
individual module directories do not contain a root module or provider
configuration.

## License

This repository is licensed under the [MIT License](LICENSE).
