# Requirements

| ID | Description | Status | Notes |
|---|---|---|---|
| REQ-001 | WAF addon: provision `aws_wafv2_web_acl` (managed rule groups) as a workspace-gated addon, following the `modules/comprehend/` pattern | Done | Single Web ACL per workspace; `waf` takes the ALB's ARN via `module.alb.arn` (added `modules/alb/outputs.tf`) instead of a name-based `data "aws_lb"` lookup, so a one-pass apply gets a real dependency edge instead of racing a data source against the ALB's creation; see `awsandbox@3b4b135`, `awsandbox@7385e75`. Both `alb` and `waf` currently disabled in `sandbox`'s `workspace_addons` |
| REQ-002 | WAF logging: new `cloudwatch` addon module provisions the `aws-waf-logs-`-prefixed log group (AWS naming requirement) that `aws_wafv2_web_acl_logging_configuration` writes to | Done | Single log group per workspace, no multi-consumer/list shape (YAGNI — no second consumer exists yet). `waf` takes `cwlog_arn` as a hard dependency via `module.cloudwatch.arn`, same pattern as `alb_arn`; `cloudwatch` must be enabled whenever `waf` is. See `awsandbox@92ebfd1`. Currently disabled in `sandbox`'s `workspace_addons` |
