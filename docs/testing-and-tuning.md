# Detection testing and tuning

## Purpose

Use this guide to validate the example KQL detections before considering deployment as Microsoft Sentinel analytics rules.

## 1. Confirm the data source

- Confirm that Microsoft Entra ID sign-in logs are connected to the Sentinel workspace.
- Check that the `SigninLogs` table contains recent records.
- Confirm the availability and types of fields used by the queries, including `TimeGenerated`, `UserPrincipalName`, `IPAddress`, `ResultType`, and `AppDisplayName`.
- Validate how successful and failed results are represented in the workspace. The examples treat `ResultType == "0"` as success; confirm this against actual records and the connector schema.

## 2. Establish a baseline

Run the query over a representative period. Review normal failure volumes by account, application, source IP, and time of day. Identify expected authentication failures caused by mistyped passwords, stale credentials, service accounts, or application configuration.

## 3. Tune thresholds and time windows

The example thresholds are illustrative only:

- Repeated failures: 8 failures in 1 hour.
- Success after failures: 5 or more failures, followed by a success within 30 minutes, inside a 2-hour lookback.

Adjust these values based on observed activity, account risk, and operational capacity. Avoid broad exclusions that could hide malicious behaviour.

## 4. Validate test cases

| Test case | Expected outcome |
|---|---|
| One or two isolated failures | Normally below the example threshold |
| Repeated failures for one account | Candidate alert from the failed-sign-in detection |
| Repeated failures followed by success within 30 minutes | Candidate alert from the sequence detection |
| Success with no preceding failure burst | No sequence alert |
| Multiple accounts with unrelated failures | Separate account-level results |

The CSV in `samples/synthetic-signin-events.csv` is illustrative test data only. It is not a Sentinel table export and must not be represented as real telemetry.

## 5. Review alert quality

Record the number of results, false positives, missed test cases, query duration, and any schema adjustments. Ensure the alert includes enough context for an analyst to investigate without exposing unnecessary personal data.

## 6. Record changes

For each change, document the reason, previous and new threshold, test results, reviewer, and date. Re-test after changes to identity logging, sign-in policies, or query logic.
