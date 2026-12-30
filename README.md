# Microsoft Sentinel Detection Engineering

A practical, lab-focused portfolio demonstrating detection engineering with Microsoft Sentinel and Kusto Query Language (KQL).

## Objectives

- Build readable, maintainable KQL detections.
- Map detection logic to MITRE ATT&CK techniques.
- Document data-source requirements, tuning guidance, and investigation steps.
- Treat detections as code and support repeatable peer review.

> **Safety and scope:** This repository contains generic examples for authorised lab environments. Queries use illustrative schemas and synthetic indicators. Validate table and column names against your own workspace before deployment. Do not upload real customer, employer, or production telemetry.

## Repository structure

| Path | Purpose |
|---|---|
| `detections/` | KQL analytics-rule examples |
| `docs/` | Data-source, tuning, and validation guidance |
| `docs/detection-review-checklist.md` | Review checklist for new detections |

## Detection catalogue

| Detection | Data source | ATT&CK mapping | Intent |
|---|---|---|---|
| Repeated failed sign-ins | `SigninLogs` | T1110 – Brute Force | Identify accounts with repeated authentication failures |
| Successful sign-in after failures | `SigninLogs` | T1078 – Valid Accounts; T1110 | Surface a successful authentication following a burst of failures |

These are starting points, not production-ready rules. Thresholds, exclusions, entity mappings, and alert grouping should be tuned to the environment.

## Getting started

1. Confirm that Microsoft Entra ID sign-in logs are being ingested into the Sentinel workspace.
2. Open **Microsoft Sentinel → Logs**.
3. Review the KQL files in `detections/`.
4. Adjust time windows, thresholds, and field names to match your data.
5. Test against a representative historical period and document expected false positives.
6. Only then create an analytics rule, with an owner, severity, entity mappings, and response procedure.

## Engineering principles

- Prefer explicit time windows and meaningful grouping keys.
- Avoid hard-coded tenant-specific identifiers and secrets.
- Include comments explaining thresholds and assumptions.
- Test query output before enabling alert generation.
- Review detections after changes to identity flows or logging pipelines.

## Disclaimer

Examples are educational and must be validated before operational use. They do not guarantee detection of every attack or replace incident response procedures, threat intelligence, or layered security controls.
