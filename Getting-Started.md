# Getting started

## Browse existing evidence

1. Open the [production dashboard](https://combustrrr.github.io/code-analysis-dashboard/).
2. Sign in with GitHub.
3. Use **Projects** as the workspace home and select a configured project.
4. Review **Overview**, **Issues**, **Coverage**, and **Reports** without starting a scan.
5. Check the revision and channel coverage before relying on a report.

## Request analysis

Use **Fast analysis** to repeat your last project selection and scanner scope. Without
prior history, it selects the preferred branch and all ready approved scanners.

Use **Configure analysis** when you need a branch, pull request, exact commit, or a
specific scanner selection. The service resolves the selection to a full immutable SHA
before accepting the request.

An accepted request initially shows **Preparing**. Scanner lanes execute independently,
and the previous valid report remains visible until the new request publishes. Partial
results may be published while incomplete channels remain clearly identified.

## Interpret the result

- Confirm the project and 40-character revision.
- Review scanner coverage before judging the absence of findings.
- Filter issues by severity, scanner, rule, file, directory, or source location.
- Treat scanner overlap as supporting evidence, not proof of a shared root cause.
- Download a report only after choosing the intended revision and filter scope.

For the full operator workflow, see the repository's
[read-only analysis runbook](https://github.com/combustrrr/code-analysis-dashboard/blob/main/docs/operations/READ_ONLY_ANALYSIS.md).
