# Glue Job Module

Uploads a local Python script to S3 and creates an AWS Glue ETL job.

## Usage

```hcl
module "glue_job" {
  source = "git::https://github.com/JuanMontoyaP/tf_modules.git//glue_job"

  scripts_bucket = "example-glue-assets"
  script_key     = "jobs/transform.py"
  source_script  = "${path.module}/scripts/transform.py"

  glue_job_name        = "example-transform"
  glue_job_description = "Transforms source data"
  glue_job_role_arn    = aws_iam_role.glue.arn

  default_args = {
    "--enable-metrics" = ""
  }
}
```

## Inputs

| Name | Type | Default | Description |
|---|---|---|---|
| `scripts_bucket` | `string` | required | Bucket containing the job script |
| `script_key` | `string` | required | S3 object key |
| `source_script` | `string` | required | Local script path |
| `glue_job_name` | `string` | required | Glue job name |
| `glue_job_description` | `string` | required | Glue job description |
| `glue_job_role_arn` | `string` | required | Valid IAM role ARN |
| `retry_limit` | `number` | `1` | Maximum retry count |
| `number_of_workers` | `number` | `2` | Number of workers |
| `worker_type` | `string` | `G.1X` | `Standard`, `G.1X`, or `G.2X` |
| `execution_class` | `string` | `FLEX` | `STANDARD` or `FLEX` |
| `command` | `object` | Glue ETL, Python 3 | Glue command configuration |
| `glue_version` | `string` | `5.1` | AWS Glue version |
| `max_concurrent_runs` | `number` | `1` | Maximum concurrent runs |
| `default_args` | `map(string)` | required | Glue job arguments |
| `connections` | `list(string)` | `[]` | Glue connection names |

## Outputs

| Name | Description |
|---|---|
| `arn` | Glue job ARN |
| `name` | Glue job name |
