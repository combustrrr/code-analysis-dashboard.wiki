# Roadmap

The roadmap is future work, not a promise that a feature is currently available.

## Priorities

1. Keep exact-SHA publication, scanner coverage, and read-only boundaries reliable.
2. Add auditable triage and false-positive suppression.
3. Expand scanner coverage through isolated, contract-tested adapters.
4. Improve compliance and remediation-SLA views.
5. Consider DAST, API, and mobile analysis only after authorization, isolation, and quota acceptance.
6. Add governed secret-rotation scheduling and canonical-store enforcement under [#202](https://github.com/combustrrr/code-analysis-dashboard/issues/202).

## Guiding constraints

- Preserve exact provenance for every report.
- Keep incomplete scanner evidence explicit.
- Avoid source-repository writes from observer analysis.
- Validate new scanners against the same normalization and publication contracts.
- Keep operational cost and retention within documented service limits.

Track current detail in the repository's
[version-controlled roadmap](https://github.com/combustrrr/code-analysis-dashboard/blob/main/docs/roadmap/ROADMAP.md).
