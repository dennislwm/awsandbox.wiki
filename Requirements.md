# Requirements

| ID | Description | Status | Notes |
|---|---|---|---|
| REQ-001 | WAF addon: provision `aws_wafv2_web_acl` (managed rule groups) as a workspace-gated addon, following the `modules/comprehend/` pattern | Done | Applied in `sandbox` workspace: ALB (`modules/alb/`) and WAF+association (`modules/waf/`) both live. Required a two-phase apply — see Conventions.md — since WAF's `data "aws_lb"` lookup needs the ALB already applied, not just planned, in the same run |
