# Requirements

| ID | Description | Status | Notes |
|---|---|---|---|
| REQ-001 | WAF addon: provision `aws_wafv2_web_acl` (managed rule groups) as a workspace-gated addon, following the `modules/comprehend/` pattern | Open | Reuses `workspace_addons` gating (see Conventions.md); rule list deduped by name before use |
