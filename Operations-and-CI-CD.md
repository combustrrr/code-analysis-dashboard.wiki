# Operations and CI/CD

## Continuous integration

Every pull request and push to `main` runs three independent CI lanes:

- service, deployment-contract, and workflow-security tests;
- launcher authentication, queue, and report-contract tests; and
- locked UI installation, dependency audit, unit tests, and production build.

The aggregate `CI` check succeeds only when every lane passes. Branch protection requires
both `CI` and `Scanner compatibility` for ordinary pull requests.

## Continuous delivery

| Changed area | Delivery path | Destination |
|---|---|---|
| `analysis-ui/**` | Pages workflow | GitHub Pages production |
| `analysis-launcher/**` or queue contract | Worker workflow | Cloudflare Worker production |
| Scanner workflows, profiles, adapters, or pins | Validated tooling promotion | Immutable scanner tooling revision |

Documentation-only changes run CI without triggering an application deployment.

## Operational verification

A successful build is not sufficient production evidence. Retain the CI and applicable
deployment run URLs, then verify the public Pages response and the relevant application
health or readiness behavior. Scanner coverage must be checked independently from service
readiness.

## Security boundaries

- CI receives no deployment or scanner-vendor credentials.
- Source-executing jobs receive no vendor or publication credentials.
- Secrets and detected secret values must never appear in public reports or logs.
- Rollbacks use reviewed reverts and the same scoped deployment workflow.

See the authoritative
[CI/CD runbook](https://github.com/combustrrr/code-analysis-dashboard/blob/main/docs/operations/CI-CD.md)
and
[production-readiness guide](https://github.com/combustrrr/code-analysis-dashboard/blob/main/docs/operations/PRODUCTION_READINESS.md).
