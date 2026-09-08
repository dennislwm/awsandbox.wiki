# Requirements

| ID | Description | Status | Notes |
|---|---|---|---|
| REQ-001 | WAF addon: provision `aws_wafv2_web_acl` (managed rule groups) as a workspace-gated addon, following the `modules/comprehend/` pattern | Done | Single Web ACL per workspace (refactored off an initial map-of-Web-ACLs shape that no caller could ever use, since one ALB accepts only one Web ACL association); see `awsandbox@3b4b135`. `waf` currently disabled in `sandbox`'s `workspace_addons` pending next apply; `alb` remains applied |
