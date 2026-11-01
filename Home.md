# Code Analysis Dashboard

The Code Analysis Dashboard is an external, read-only analysis service for reviewing
scanner evidence from explicitly configured GitHub repositories. It combines a React
dashboard, Cloudflare authentication and report storage, GitHub Actions orchestration,
and isolated scanner jobs.

## Start here

- [Open the production dashboard](https://combustrrr.github.io/code-analysis-dashboard/)
- [Browse the source repository](https://github.com/combustrrr/code-analysis-dashboard)
- [Get started](Getting-Started)
- [Understand the architecture](Architecture)
- [Review reports and evidence](Reports-and-Evidence)
- [Operate CI/CD and deployments](Operations-and-CI-CD)
- [Understand secret management and rotation](Secret-Management-and-Rotation)
- [See the roadmap](Roadmap)

## What the service provides

- Exact-SHA analysis with source, target, workflow, attempt, tooling, and profile provenance.
- Independent scanner channels whose complete, failed, deferred, and unavailable states remain explicit.
- Canonical issues with severity, scanner, rule, file, directory, source-location, and overlap filters.
- Threat-report JSON, Markdown, and locally generated PDF downloads.
- Read-only source analysis: scanner jobs do not push commits, edit refs, or publish findings to analyzed repositories.

## Current system boundary

The dashboard serves a reviewed registry of trusted projects. Authorized collaborators
can inspect current evidence and explicitly request analysis. Repository administrators
control the registry and deployment configuration.

The source repository remains authoritative. Start with its
[documentation index](https://github.com/combustrrr/code-analysis-dashboard/blob/main/docs/README.md)
and
[system overview](https://github.com/combustrrr/code-analysis-dashboard/blob/main/docs/architecture/SYSTEM_OVERVIEW.md)
when exact implementation or operational details matter.

## Important evidence rule

Scanner findings are observations, not automatically confirmed defects. Verify the exact
source location, reachable control flow, runtime configuration, and scanner limitations
before deciding impact or remediation.
