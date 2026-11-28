# RDS Module

Creates an RDS database instance, DB subnet group, and associated security group.

## Usage

```hcl
module "database" {
  source = "git::https://github.com/JuanMontoyaP/tf_modules.git//rds"

  identifier  = "application-db"
  engine      = "mysql"
  engine_version = "8.0"
  instance_class = "db.t3.micro"

  db_name  = "application"
  username = "admin"
  password = var.database_password

  subnet_ids = module.network.private_subnet_ids
  vpc_id     = module.network.vpc_id
}
```

Protect `password` with a sensitive Terraform variable or secret manager.

## Inputs

| Name | Type | Default | Description |
|---|---|---|---|
| `identifier` | `string` | required | Unique RDS instance name |
| `engine` | `string` | `mysql` | Database engine |
| `engine_version` | `string` | `8.0` | Database engine version |
| `instance_class` | `string` | `db.t3.micro` | RDS instance class |
| `allocated_storage` | `number` | `20` | Initial storage in GB |
| `max_allocated_storage` | `number` | `100` | Maximum autoscaled storage in GB |
| `storage_type` | `string` | `gp3` | Storage type |
| `db_name` | `string` | `mydb` | Initial database name |
| `username` | `string` | required | Master username |
| `password` | `string`, sensitive | required | Master password |
| `port` | `number` | engine-specific default | Database port |
| `subnet_ids` | `list(string)` | required | Subnets for the DB subnet group |
| `vpc_id` | `string` | required | VPC for the security group |
| `multi_az` | `bool` | `false` | Enable Multi-AZ |
| `backup_retention_period` | `number` | `7` | Backup retention in days |
| `backup_window` | `string` | `null` | Preferred backup window |
| `maintenance_window` | `string` | `null` | Preferred maintenance window |
| `deletion_protection` | `bool` | `false` | Enable deletion protection |
| `skip_final_snapshot` | `bool` | `true` | Skip the final snapshot on destroy |
| `publicly_accessible` | `bool` | `false` | Make the instance publicly accessible |
| `storage_encrypted` | `bool` | `false` | Enable storage encryption |
| `apply_immediately` | `bool` | `false` | Apply modifications immediately |
| `ingress_rules` | `map(object)` | `{}` | Custom database ingress rules |

## Outputs

| Name | Description |
|---|---|
| `rds_endpoint` | RDS endpoint including port |
| `rds_address` | RDS hostname |
| `rds_database` | Initial database name |
