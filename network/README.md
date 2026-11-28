# Network Module

Creates a VPC with public and private subnets, an internet gateway, and NAT
gateways.

## Usage

```hcl
module "network" {
  source = "git::https://github.com/JuanMontoyaP/tf_modules.git//network"

  project_name = "example"
  vpc_cidr     = "10.0.0.0/16"
  subnet_count = 2
}
```

## Inputs

| Name | Type | Default | Description |
|---|---|---|---|
| `project_name` | `string` | required | Project name used for resource naming |
| `vpc_cidr` | `string` | `10.0.0.0/16` | CIDR block for the VPC |
| `subnet_count` | `number` | `2` | Number of public and private subnets |

## Outputs

| Name | Description |
|---|---|
| `vpc_arn` | VPC ARN |
| `vpc_id` | VPC ID |
| `public_subnet_ids` | Public subnet IDs |
| `private_subnet_ids` | Private subnet IDs |
| `public_cidrs` | Public subnet CIDR blocks |
| `private_cidrs` | Private subnet CIDR blocks |
| `public_azs` | Public subnet availability zones |
| `private_azs` | Private subnet availability zones |
