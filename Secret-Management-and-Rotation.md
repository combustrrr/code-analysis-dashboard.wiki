# Secret management and rotation

## Current boundary

The service has a centralized, value-free secret governance contract in
[`config/secret-manifest-v1.json`](https://github.com/combustrrr/code-analysis-dashboard/blob/main/config/secret-manifest-v1.json).
It records secret names, authoritative stores, consumers, minimum scope, required state,
rotation cadence, and source-job eligibility. It never contains secret values.

This is not a single secret vault. Values remain in the provider that consumes them:

| Store | Intended contents |
|---|---|
| GitHub repository secrets | Scanner/vendor tokens, R2 workflow credentials, scanner-update token, coordinator `WORKER_API_TOKEN` |
| Protected GitHub `production` Environment | Cloudflare deployment token and account identifier |
| Cloudflare Worker secrets | GitHub OAuth/App material, session key, and Worker `WORKER_API_TOKEN` |
| GitHub built-in token | Ephemeral `GITHUB_TOKEN`; it is never copied into another store |

Source-executing scanner jobs must not receive vendor, publication, deployment, OAuth,
session, R2, or Worker credentials.

## What is automated today

`WORKER_API_TOKEN` deliberately has one GitHub repository-secret copy and one Cloudflare
Worker-secret copy. The checked-in rotation tool:

1. Generates a high-entropy replacement without printing it.
2. Sends `WORKER_API_TOKEN_NEXT` to Cloudflare through stdin.
3. Authenticates a dedicated transition probe.
4. Updates the GitHub repository secret through stdin.
5. Promotes and verifies the Cloudflare primary secret.
6. Removes the transition secret only after the new primary succeeds.

An interrupted transition retains either the previous primary or verified alternate for
recovery. Secret values are never command-line arguments or audit fields.

## What is not automated today

No scheduled workflow invokes rotation. An operator must explicitly run the transition
procedure, and a successful deployment or secret-name audit is not evidence that a live
key was rotated. Sonar, Snyk, R2, GitHub OAuth/App, session, and Cloudflare deployment
credentials continue to use provider-specific procedures. `SESSION_KEY` rotation also
invalidates active sessions and therefore needs a maintenance-window decision.

The 2026-11-01 post-completion audit also found a redundant `WORKER_API_TOKEN` name in
the GitHub `production` Environment. The current workflows consume the repository-secret
copy; the environment copy must not be treated as authoritative or removed without a
reviewed consumer check.

Scheduled rotation, non-secret due/overdue evidence, canonical-store validation, and
safe duplicate cleanup are tracked in
[#202](https://github.com/combustrrr/code-analysis-dashboard/issues/202).

## Operator reference

Use the authoritative
[`SECRET-MANAGEMENT.md`](https://github.com/combustrrr/code-analysis-dashboard/blob/main/docs/operations/SECRET-MANAGEMENT.md)
runbook for prerequisites, commands, recovery, and post-change verification. Never put a
secret value, reusable hash, raw authorization header, or private key into an issue,
wiki page, report, artifact, or log.
