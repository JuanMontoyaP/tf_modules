# Terraform AWS Modules

Reusable Terraform modules for provisioning AWS infrastructure. Each module is
documented independently and can be consumed directly from this repository.

## Modules

- [`network`](network/README.md) - VPC, public/private subnets, internet gateway, and NAT gateways
- [`iam_role`](iam_role/README.md) - IAM role, inline policies, and managed policy attachments
- [`s3`](s3/README.md) - S3 bucket
- [`sg`](sg/README.md) - Security group and ingress/egress rules
- [`rds`](rds/README.md) - RDS instance, subnet group, and security group
- [`glue_job`](glue_job/README.md) - AWS Glue ETL job and script upload
- [`step_function`](step_function/README.md) - Step Functions state machine and CloudWatch logs
- [`iceberg_glue_table`](iceberg_glue_table/README.md) - Iceberg Glue table and optimizers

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
