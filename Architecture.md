# Architecture

The service keeps source execution, vendor access, publication credentials, and public
report delivery in separate trust boundaries.

```mermaid
flowchart LR
  user[Authorized collaborator] --> ui[GitHub Pages UI]
  ui --> worker[Cloudflare Worker]
  worker --> state[Durable Object state]
  worker --> reports[Cloudflare R2 reports]
  worker --> actions[GitHub Actions coordinator]
  actions --> scanners[Isolated scanner jobs]
  scanners --> reports
  scanners -->|read exact SHA| source[Configured source repository]
```

## Core guarantees

- Analysis targets an immutable Git SHA.
- Source jobs receive no publication or vendor credentials.
- Vendor jobs receive a credentialless source snapshot.
- Failed scanners do not erase healthy sibling evidence.
- Publication is fenced so an older revision cannot replace newer accepted evidence.
- Missing or corrupt assets are reported as unavailable, never converted into zero findings.

## Main components

| Component | Responsibility |
|---|---|
| React UI | Projects, overview, issues, coverage, reports, provenance, and launch controls |
| Cloudflare Worker | GitHub authentication, authorization, report delivery, and queue API |
| Durable Object | Sessions, analysis requests, leases, fencing, and duplicate suppression |
| Cloudflare R2 | Temporary producer evidence and current report assets |
| GitHub Actions | Coordination, isolated scanner execution, validation, and publication |

The authoritative design is maintained in the
[system architecture document](https://github.com/combustrrr/code-analysis-dashboard/blob/main/docs/architecture/SYSTEM_OVERVIEW.md).
