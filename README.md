# Cloud Architect Skill Pack

**Five reviews a cloud architect runs over and over, written as AI skills.**

Not "review my architecture and give feedback" — that produces a paragraph of encouragement.
These encode the actual checklists: the eight CAF design areas, the Well-Architected pillars,
STRIDE per element, the FinOps lifecycle, and the IaC misconfigurations that actually get
exploited.

Every skill enforces the same three rules:

- **Evidence or nothing.** No finding without a file, line, or resource. Missing evidence is
  reported as "not assessed", never assumed to be fine.
- **Ranked by blast radius**, not by checklist order.
- **No padding.** Five real findings beat twenty generic ones.

## The skills

| Skill | Use it when |
|---|---|
| **landing-zone-review** | Assessing the foundation before workloads land on it — tenancy, identity, network, governance, platform automation |
| **terraform-security-review** | Reviewing Terraform / OpenTofu / Bicep before apply — exposure, IAM, secrets, encryption, logging, state |
| **well-architected-review** | Production-readiness of a single workload across six pillars, with an explicit trade-off register |
| **threat-model** | STRIDE model of a system, including prompt injection and excessive agency for AI components |
| **finops-review** | Cost work in the right order — visibility, then waste, then rightsizing, then commitments |

## What the output looks like

Abridged from a `terraform-security-review` run:

```
## IaC Security Review — platform/network

| # | Severity | Finding                                        | Location            |
|---|----------|------------------------------------------------|---------------------|
| 1 | Critical | Storage account allows public blob access      | storage.tf:34       |
| 2 | High     | NSG allows 0.0.0.0/0 on 3389                   | nsg.tf:71           |
| 3 | High     | Service principal holds Contributor at sub scope| rbac.tf:12          |
| 4 | Medium   | No diagnostic settings on the key vault        | keyvault.tf:8       |

1. Storage account allows public blob access — Critical
   `allow_blob_public_access = true` (storage.tf:34), and the container ACL is
   `container`. Anything written here is world-readable with no credential.
   Blast radius: every consumer of this account, including the diagnostics sink.
   Fix:
       allow_blob_public_access = false
   Then add a private endpoint and set `public_network_access_enabled = false`.

### Clean
- Encryption at rest with CMK, correctly scoped (storage.tf:41)
- Remote state encrypted, versioned and lock-enabled (backend.tf)

### Not verifiable from code
- Whether the break-glass accounts are excluded from conditional access
- Actual effective permissions after inherited role assignments
```

## Install

### Claude Code

```bash
git clone https://github.com/harshgoyal1/cloud-architect-skills
cp -r cloud-architect-skills/skills/* ~/.claude/skills/
```

Then ask normally — *"run a landing zone review on this repo"*, *"threat model this design"*,
*"where is the waste in this bill"*.

### Any other assistant

Each `skills/<name>/SKILL.md` is plain markdown. Paste the body into Cursor, Codex, Gemini CLI,
Copilot Chat, or save it as a project rule. The YAML frontmatter is Claude-specific; the rest
is assistant-agnostic.

## Sources

Built from public frameworks — Microsoft Cloud Adoption Framework and Azure Well-Architected
Framework, AWS Well-Architected Framework, CIS Benchmarks, Microsoft STRIDE, OWASP, and the
FinOps Foundation lifecycle. Cloud-neutral where the frameworks agree; named per-cloud where
they differ.

No proprietary, client or employer material.

## Honest limits

- These are **review harnesses, not scanners.** They direct an assistant's attention; they do
  not replace `tfsec`, `checkov`, Defender for Cloud, Security Hub or a paid FinOps platform.
  Use both — the tools find the known patterns, these find the design problems.
- Output quality tracks input quality. Point them at real IaC and real cost exports, not a
  diagram.
- An assistant can be confidently wrong. Every finding cites evidence precisely so you can
  check it. Check it.

## Related

- [audit-truth](https://github.com/harshgoyal1/audit-truth) — `threat-model` here covers what could go
  wrong with an agent; Audit Truth covers whether you could prove what did.
- [ground-truth](https://github.com/harshgoyal1/ground-truth) — the same evidence-first stance, pointed at yourself.

## Contributing

Useful additions: GCP and OCI specifics, sector overlays (PCI, HIPAA, NESA/UAE IA, ADHICS),
Kubernetes-specific review, per-cloud evidence-gathering commands. Open a PR.

## License

MIT
