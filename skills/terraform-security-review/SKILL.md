---
name: terraform-security-review
description: Security review of Terraform, OpenTofu or Bicep infrastructure code — public exposure, IAM over-permission, secrets, encryption, logging, network reachability and state security. Use when the user asks to review IaC for security, check Terraform before apply, audit infrastructure code, or find misconfigurations in a cloud module.
---

# IaC Security Review

Read the code. Follow the data path. Report only what the code actually does.

## Method

1. Map what is created: compute, storage, data, network, identity.
2. For each, ask: **who can reach it, who can act on it, what is logged, what is encrypted.**
3. Trace variables to their defaults — a permissive default is a real finding.
4. Check the plan if available; code and plan can diverge via conditionals and modules.
5. Rate: **Critical / High / Medium / Low**, judged by exploitability and data exposure.

## Exposure
- Resources with public IPs, public endpoints, or `0.0.0.0/0` inbound
- Storage buckets/accounts allowing anonymous or public read
- Databases reachable from the internet or from the whole VNet/VPC
- Security groups / NSGs with wide ranges, `any` protocol, or management ports open
- Load balancer and ingress TLS: version floor, cipher policy, redirect from HTTP
- Missing private endpoints where the provider supports them

## Identity and permissions
- Wildcard actions or resources in policies (`*`), `Owner`/`Contributor` where a narrower role fits
- Roles assigned at subscription/account scope when resource-group scope suffices
- Service principals or IAM users with long-lived static credentials
- `AssumeRole` / federation trust policies with overly broad principals or missing conditions
- Privilege escalation paths: identities that can grant themselves more (`iam:*`, role assignment writes)
- Cross-account/cross-tenant trust without external ID or condition constraints

## Secrets
- Hardcoded credentials, keys, tokens, connection strings, certificates
- Secrets in `variables.tf` defaults, `terraform.tfvars`, or committed `.auto.tfvars`
- Secrets passed as plain environment variables to compute
- Sensitive outputs not marked `sensitive`
- Vault references present but with unrestricted access policies

## Data protection
- Encryption at rest: enabled, and customer-managed keys where the data class requires
- Encryption in transit enforced (TLS minimum version, `https_only`, no plaintext ports)
- Public snapshot/image sharing
- Backup configured; retention meets requirement; deletion protection on production data
- Soft delete / purge protection on key vaults and storage

## Logging and detection
- Audit/activity logging enabled and shipped off the resource
- Flow logs on network boundaries
- Diagnostic settings on data services
- Log retention explicit, not provider default
- Immutable or write-once storage for audit trails where compliance requires

## State and pipeline
- Remote state backend: encrypted, versioned, access-restricted, locking enabled
- State not in the repo; no `.tfstate` committed
- Provider versions pinned; module sources pinned to a tag or commit, not a moving branch
- CI identity federated (OIDC) rather than a stored key
- Plan output not exposed in public pipeline logs

## Output

```
## IaC Security Review — <repo/module>

| # | Severity | Finding | Location |
|---|---|---|---|
| 1 | Critical | | file:line |

For each: what the code does, why it is exploitable, the fix (with the corrected
snippet), and any blast-radius note.

### Clean
<controls you verified as correctly implemented — say what is right, briefly>

### Not verifiable from code
<anything requiring runtime or console access>
```

No finding without a file and line. If a check does not apply, omit it rather than
writing "N/A".
