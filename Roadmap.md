# Roadmap

The roadmap is future work, not a promise that a feature is currently available.

## Priorities

1. Keep exact-SHA publication, scanner coverage, and read-only boundaries reliable.
2. Add auditable triage and false-positive suppression.
3. Expand scanner coverage through isolated, contract-tested adapters.
4. Improve compliance and remediation-SLA views.
5. Consider DAST, API, and mobile analysis only after authorization, isolation, and quota acceptance.
6. Add governed secret-rotation scheduling and canonical-store enforcement under [#202](https://github.com/combustrrr/code-analysis-dashboard/issues/202).

## Delivery milestones

The broad priorities are split into independently closable waves. Dates are planning
targets, not permission to weaken evidence, authorization, or security gates.

| Milestone | Due | Scope |
|---|---:|---|
| P1.1 - Onboarding and scanner applicability | 2026-12-05 | Authorized admission, capability detection, catalog research, and scanner benchmarking |
| P1.2 - Credential brokerage and rotation | 2026-12-19 | Vendor/BYOK governance, scoped capabilities, canonical secret placement, and rotation |
| P1.3 - Quotas, observability and acceptance | 2027-01-02 | Hard ceilings, safe telemetry, cost reconciliation, and independent-owner acceptance |
| P2.1 - Incident evidence and correlation | 2027-01-09 | Sanitized incident intake and exact-source correlation |
| P2.2 - Sandboxed diagnosis and RCA | 2027-01-23 | Evidence-state diagnosis and root-cause investigation |
| P2.3 - Remediation and reconciled reporting | 2027-02-06 | Minimal validated proposals and one cross-format report model |
| P3.1 - Mobile, accessibility and visual regression | 2027-02-20 | Route-wide responsive/accessibility repair and retained visual evidence |
| P3.2 - SEO, docs and scanner-profile polish | 2027-03-06 | Search metadata, current docs, and portable/configured profile reconciliation |
| Program - Cross-workstream completion | 2027-03-20 | Final epic reconciliation and acceptance |
| Post-release - Authorized institutional branding | No date | External approval, original assets, wording, disclaimers, and implementation |
| Post-release - Upstream Kavach onboarding | No date | Owner-approved provider/security configuration and upstream onboarding |

The no-date post-release milestones keep external prerequisites visible without making
them look like committed engineering dates. The automated Dependency Dashboard is not a
delivery issue and remains unmileestoned.

## Guiding constraints

- Preserve exact provenance for every report.
- Keep incomplete scanner evidence explicit.
- Avoid source-repository writes from observer analysis.
- Validate new scanners against the same normalization and publication contracts.
- Keep operational cost and retention within documented service limits.

Track current detail in the repository's
[version-controlled roadmap](https://github.com/combustrrr/code-analysis-dashboard/blob/main/docs/roadmap/ROADMAP.md).
