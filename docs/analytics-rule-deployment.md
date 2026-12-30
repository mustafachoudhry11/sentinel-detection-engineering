# Microsoft Sentinel analytics rule deployment

These steps are a deployment checklist for an authorised lab workspace. Microsoft Sentinel portal labels may change over time.

## Prerequisites

- A Microsoft Sentinel workspace with Microsoft Entra ID sign-in logs ingested.
- Permission to create and manage analytics rules.
- A reviewed and tested KQL query.
- An agreed rule owner, severity, incident handling process, and escalation route.

## Deployment workflow

1. Open the Microsoft Sentinel workspace in the Azure portal.
2. Go to **Analytics** and start creating a scheduled query rule.
3. Enter a clear rule name and description that explain the behaviour being detected.
4. Paste the reviewed KQL query into the rule query editor.
5. Set the query scheduling and lookback period to match the tested logic. Avoid unintentionally creating gaps or excessive overlapping runs.
6. Configure alert threshold and event grouping deliberately. Confirm that the rule does not generate an excessive number of duplicate alerts.
7. Set severity based on the risk and confidence of the detection.
8. Map entities where supported and where the query output provides reliable values, such as account and IP address.
9. Add relevant MITRE ATT&CK technique mappings.
10. Review incident creation and automation settings. Keep automated response disabled until the detection has been validated and the response action is approved.
11. Save the rule and monitor its results in a controlled test period.

## Post-deployment validation

- Confirm that the rule runs successfully.
- Review generated alerts and associated incidents.
- Compare alert volume with the baseline.
- Check entity mappings and incident grouping.
- Document false positives and any tuning changes.
- Confirm the analyst playbook and escalation path are available.

## Rollback

If the rule causes unexpected volume or operational impact, disable it, notify the rule owner, preserve relevant test findings, and investigate the cause before re-enabling it.

## Important

Do not deploy these examples directly to production without validating the table schema, query behaviour, thresholds, permissions, alert configuration, and response process in the target environment.
