# S3 Module

Creates an Amazon S3 bucket.

## Usage

```hcl
module "data_bucket" {
  source = "git::https://github.com/JuanMontoyaP/tf_modules.git//s3"

  bucket_name         = "example-data-bucket"
  bucket_namespace    = "global"
  enable_force_destroy = true
}
```

Bucket names must be globally unique.

## Inputs

| Name | Type | Default | Description |
|---|---|---|---|
| `bucket_name` | `string` | required | S3 bucket name |
| `bucket_namespace` | `string` | `global` | S3 bucket namespace |
| `enable_force_destroy` | `bool` | `true` | Remove bucket objects during destruction |

## Outputs

| Name | Description |
|---|---|
| `bucket_name` | Bucket name |
| `arn` | Bucket ARN |
| `id` | Bucket ID |
| `uri` | Regional bucket domain name |
