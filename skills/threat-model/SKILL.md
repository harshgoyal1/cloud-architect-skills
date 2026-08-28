---
name: threat-model
description: Build a STRIDE threat model for a cloud architecture or application — trust boundaries, data flows, threats per element, and prioritised mitigations. Use when the user asks for a threat model, security design review, STRIDE analysis, attack surface assessment, or asks how a system could be attacked.
---

# Threat Model (STRIDE)

Model the system as it is, not as documented. If code and diagram disagree, the code wins.

## Method

1. **Scope** — one system or bounded context. Note what is explicitly out of scope.
2. **Decompose** — list external entities, processes, data stores, and data flows.
3. **Draw trust boundaries** — internet↔edge, edge↔app, app↔data, tenant↔tenant,
   workload↔platform, human↔system, and any boundary where authority changes.
4. **Apply STRIDE per element**, not per system.
5. **Rate** likelihood × impact. Prioritise by exploitability, not novelty.
6. **Map mitigations** to existing controls first; only then propose new ones.

## Element applicability

| Element | S | T | R | I | D | E |
|---|---|---|---|---|---|---|
| External entity | ✔ | | ✔ | | | |
| Process | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ |
| Data store | | ✔ | ✔ | ✔ | ✔ | |
| Data flow | | ✔ | | ✔ | ✔ | |

## Prompts per category

**Spoofing** — can identity be forged? Token replay, missing audience/issuer validation,
weak service-to-service auth, unauthenticated internal endpoints, DNS or SNI confusion.

**Tampering** — can data or code be modified in flight or at rest? Unsigned artifacts,
mutable image tags, missing integrity checks, writable IaC state, parameter and
mass-assignment issues, cache poisoning.

**Repudiation** — can an actor deny an action? Missing or mutable audit logs, shared
accounts, actions performed by a service identity with no attribution to the human behind it.

**Information disclosure** — what leaks? Verbose errors, metadata endpoints, public storage,
over-broad API responses, logs containing secrets or PII, side channels, unencrypted
internal traffic, backup and snapshot exposure.

**Denial of service** — what exhausts? Unbounded queries, missing rate limits and quotas,
retry storms and amplification, expensive endpoints reachable unauthenticated, noisy-neighbour
in shared tenancy, dependency timeouts cascading.

**Elevation of privilege** — how does an attacker gain authority? Over-broad IAM, privilege
escalation via role assignment or policy write, container escape and host mounts, SSRF into
the metadata service, deserialization, dependency confusion, CI/CD as a path to production.

## For AI and agentic components, add
- Prompt injection through any content the model reads, including tool output and file names
- Tool boundary: what can the agent actually invoke, and with whose authority?
- Confused deputy — agent acting on behalf of a user with more privilege than that user
- Excessive agency: mutating actions without an approval gate or rollback path
- Output handling: model output flowing into a shell, SQL, or a browser unescaped
- Data exfiltration through model context, embeddings or logs

## Output

```
## Threat Model — <system>

### Scope and assumptions
### Trust boundaries
### Data flow inventory

| # | Element | Boundary | STRIDE | Threat | Likelihood | Impact | Existing control | Gap | Mitigation |
|---|---|---|---|---|---|---|---|---|---|

### Top 5 by exploitability
### Accepted risks
### Open questions
```

Every threat needs a plausible attacker path — who, from where, with what access.
Drop anything you cannot write a path for.
