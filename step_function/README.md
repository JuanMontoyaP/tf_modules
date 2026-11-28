# Step Function Module

Creates an AWS Step Functions state machine with CloudWatch logging and optional
X-Ray tracing.

## Usage

```hcl
module "workflow" {
  source = "git::https://github.com/JuanMontoyaP/tf_modules.git//step_function"

  state_machine_name = "example-workflow"
  role_arn           = aws_iam_role.step_function.arn
  definition_file    = file("${path.module}/workflow.asl.yaml")
  type               = "STANDARD"
  tracing_enabled    = true
}
```

The definition must be valid AWS Step Functions YAML or JSON. The module passes
it through `yamldecode` and `jsonencode`.

## Inputs

| Name | Type | Default | Description |
|---|---|---|---|
| `state_machine_name` | `string` | required | State machine name |
| `role_arn` | `string` | required | Execution role ARN |
| `type` | `string` | `STANDARD` | `STANDARD` or `EXPRESS` |
| `publish` | `bool` | `false` | Publish a state machine version |
| `definition_file` | `string` | required | State machine definition |
| `tracing_enabled` | `bool` | `false` | Enable X-Ray tracing |
| `log_retention_in_days` | `number` | `3` | CloudWatch log retention |
| `include_execution_data` | `bool` | `true` | Include execution data in logs |
| `log_level` | `string` | `ALL` | `ALL`, `ERROR`, `FATAL`, or `OFF` |

## Outputs

| Name | Description |
|---|---|
| `sm_arn` | State machine ARN |
| `sm_name` | State machine name |
| `cw_lg_arn` | CloudWatch log group ARN |
| `cw_lg_name` | CloudWatch log group name |
