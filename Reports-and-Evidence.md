# Reports and evidence

## Overview

The project overview provides a revision-specific triage objective, immediate review
counts, scanner coverage, severity distribution, scanner support, active rules, source
areas, and suggested investigation clusters. Every shortcut opens matching evidence in
the Issues view.

## Issues

Issues are canonical findings assembled from retained scanner observations. Available
filters include severity, category, scanner, rule, file, directory, source location,
scanner overlap, and text search. Filters are preserved in the URL where applicable.

## Coverage

Coverage shows whether each configured channel completed, failed, was deferred, was not
selected, or was not applicable. A partial report is useful evidence, but it must not be
presented as complete analysis.

## Reports and downloads

Threat reports add deterministic explanations, potential impact, remediation guidance,
limitations, and provenance without changing the underlying scanner evidence. Reports
can be downloaded as JSON, Markdown, or a locally generated PDF. Apply the required
issue filters before producing a scoped download.

## Review discipline

1. Verify the project and immutable revision.
2. Check channel coverage and limitations.
3. Inspect the exact file and line.
4. Confirm inputs, reachability, runtime behavior, and configuration.
5. Record confirmed work separately from accepted risk and false positives.

See the canonical
[reports and coverage guide](https://github.com/combustrrr/code-analysis-dashboard/blob/main/docs/current/REPORTS_AND_COVERAGE.md)
and
[threat report guide](https://github.com/combustrrr/code-analysis-dashboard/blob/main/docs/current/THREAT_REPORTS.md).
