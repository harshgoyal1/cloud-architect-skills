# Contributing

These are review harnesses. A good contribution makes a review catch something real
that it currently misses, or stops it producing noise.

## Good contributions

- **Checks that come from incidents**, not from a vendor checklist. If you have seen
  it break something, it belongs here.
- **Per-cloud specifics** — GCP and OCI equivalents where the pack is currently
  Azure/AWS-leaning.
- **Sector overlays** — PCI-DSS, HIPAA, NESA / UAE IA, ADHICS, SAMA. Keep them as
  separate overlays, not baked into the core reviews.
- **Kubernetes and platform-engineering reviews.**
- **Evidence-gathering commands** — the CLI one-liners that produce the input each
  review needs.

## Please don't

- Add checks a scanner already does better. These reviews exist for design problems;
  `tfsec`, `checkov`, Defender for Cloud and Security Hub own the known patterns.
- Add scoring or maturity percentages. Ratings are per design area for a reason —
  a single number invites gaming.
- Weaken the evidence rule. No finding without a file, line or resource.
- Add padding. Five real findings beat twenty generic ones, and every skill says so.

## Before opening a PR

Run the changed skill against real infrastructure code or a real cost export.
If it produced a finding you would not raise in a design review, it is noise.
