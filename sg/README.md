# Security Group Module

Creates an AWS security group and configurable ingress and egress rules.

## Usage

```hcl
module "web_security_group" {
  source = "git::https://github.com/JuanMontoyaP/tf_modules.git//sg"

  sg_name = "web"
  vpc_id  = module.network.vpc_id

  ingress_rules = {
    https = {
      description = "Allow HTTPS"
      from_port   = 443
      to_port     = 443
      ip_protocol = "tcp"
      cidr_ipv4   = "0.0.0.0/0"
    }
  }
}
```

## Inputs

| Name | Type | Default | Description |
|---|---|---|---|
| `sg_name` | `string` | required | Security group name |
| `vpc_id` | `string` | required | VPC where the security group is created |
| `ingress_rules` | `map(object)` | `{}` | Ingress rules |
| `egress_rules` | `map(object)` | allow all outbound | Egress rules |

Each rule supports `description`, `from_port`, `to_port`, `ip_protocol`,
`cidr_ipv4`, and `referenced_security_group_id`.

## Outputs

| Name | Description |
|---|---|
| `sg_id` | Security group ID |
| `sg_name` | Security group name |
| `ingress_rule_ids` | Ingress rule IDs |
| `egress_rule_ids` | Egress rule IDs |
