# IAM Role Module

Creates an IAM role, optional inline policies, and optional managed policy
attachments.

## Usage

```hcl
module "application_role" {
  source = "git::https://github.com/JuanMontoyaP/tf_modules.git//iam_role"

  role_name = "application-role"
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Action    = "sts:AssumeRole"
      Effect    = "Allow"
      Principal = { Service = "ec2.amazonaws.com" }
    }]
  })

  policies = {
    logging = jsonencode({
      Version = "2012-10-17"
      Statement = [{
        Action   = ["logs:CreateLogGroup", "logs:CreateLogStream", "logs:PutLogEvents"]
        Effect   = "Allow"
        Resource = "*"
      }]
    })
  }
}
```

## Inputs

| Name | Type | Default | Description |
|---|---|---|---|
| `role_name` | `string` | required | IAM role name |
| `assume_role_policy` | `string` | required | Trust policy document |
| `policies` | `map(string)` | `{}` | Inline policy names and JSON documents |
| `policy_attachments` | `map(string)` | `{}` | Names and managed policy ARNs |

## Outputs

| Name | Description |
|---|---|
| `name` | IAM role name |
| `arn` | IAM role ARN |
