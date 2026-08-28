---
name: well-architected-review
description: Run a Well-Architected review of a workload across reliability, security, cost optimization, operational excellence, performance efficiency and sustainability. Use when the user asks for a WAF review, architecture assessment, production-readiness check, design review before go-live, or wants to know if a workload is fit for production.
---

# Well-Architected Review

Assess one **workload**, not a whole estate. Pillars trade against each other —
name the trade-offs the design has already made, and whether they were deliberate.

## Method

1. Establish the workload's criticality tier, RPO/RTO, and expected load. Without these,
   most pillar questions have no correct answer — ask first.
2. Assess each pillar against the questions below.
3. Rate: **Strong / Adequate / Weak / Not assessed.**
4. Finish with the trade-off register: what this design sacrifices, and whether the
   sacrifice matches the business requirement.

## Reliability
- Single points of failure across compute, data, network, identity and DNS
- Availability zone and region strategy; is the failover tested or theoretical?
- RPO/RTO defined per tier and evidenced by an actual restore test
- Health modelling: what "healthy" means, and how the system knows
- Retry, timeout, circuit-breaker and back-off on every external dependency
- Graceful degradation: what still works when a dependency is down
- Capacity headroom and autoscaling limits; what happens at the ceiling
- Dependency on any single team, key, or subscription/account quota

## Security
- Identity as the primary perimeter; workload identities not static credentials
- Least privilege actually enforced, not aspirational
- Network segmentation and private connectivity to data services
- Encryption at rest and in transit; key ownership and rotation
- Secrets lifecycle: issuance, rotation, revocation
- Input validation and injection defence at every trust boundary
- Detection: are the logs that would reveal a breach actually collected?
- Patch and vulnerability management for the whole stack, including base images

## Cost optimization
- Right-sizing evidence, not guesswork; utilisation data reviewed
- Commitment coverage (reserved/savings plans) matched to steady-state baseline
- Autoscaling scales **down**, and non-production shuts off out of hours
- Storage tiering and lifecycle policies for cold data
- Egress cost paths identified — usually the surprise line item
- Cost attribution by tag; a named owner per component
- Cost of resilience stated explicitly (what multi-region actually costs)

## Operational excellence
- Everything deployed from code; no manual production changes
- Deployment strategy: blue/green, canary or rolling — with a tested rollback
- Observability covers the three signals plus business KPIs
- Alerts are actionable and tied to user-visible symptoms, not raw resource metrics
- Runbooks exist for the top failure modes and have been used
- On-call: rotation, escalation, and a blameless postmortem practice
- Change failure rate and lead time known, not guessed

## Performance efficiency
- Performance targets defined (latency percentiles, throughput), not "fast"
- Load tested at and beyond expected peak; the breaking point is known
- Data access patterns match the store chosen; indexes and partitions verified
- Caching strategy with an explicit invalidation rule
- Async and queue-based decoupling where latency budgets allow
- Cold-start and connection-pool behaviour under burst

## Sustainability
- Workload placement and scheduling relative to demand
- Resource utilisation targets; idle capacity treated as waste
- Data retention proportionate to actual need
- Managed services preferred over self-hosted where they consolidate utilisation

## Output

```
## Well-Architected Review — <workload>

Criticality: <tier>   RPO: <x>   RTO: <y>

| Pillar | Rating | Headline |
|---|---|---|
| Reliability | | |
| Security | | |
| Cost optimization | | |
| Operational excellence | | |
| Performance efficiency | | |
| Sustainability | | |

### Top risks before production
1. <risk> — likelihood, impact, mitigation, effort

### Trade-off register
| Trade-off | Chosen | Deliberate? |

### Not assessed
```

If the workload is not production-ready, say so in the first line.
