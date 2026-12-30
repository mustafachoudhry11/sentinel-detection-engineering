# Detection engineering review checklist

Use this checklist before promoting a KQL query into a scheduled analytics rule.

## Data and logic
- [ ] Required tables and columns are confirmed in the target workspace.
- [ ] Query time range and execution frequency are aligned.
- [ ] Thresholds are justified using baseline activity.
- [ ] Null, missing, and malformed values are handled.
- [ ] Query has been tested against representative benign and test events.
- [ ] Expected false positives and exclusions are documented.

## Alert quality
- [ ] Alert title and description explain the behaviour detected.
- [ ] Severity reflects likely impact and confidence.
- [ ] Account, IP, host, and other relevant entities are mapped where available.
- [ ] Duplicate alert behaviour and grouping are considered.
- [ ] Investigation steps and escalation criteria are documented.

## Governance
- [ ] MITRE ATT&CK mapping is relevant and not overstated.
- [ ] Data-source dependencies and retention assumptions are documented.
- [ ] Query owner and review date are recorded.
- [ ] Changes are peer-reviewed and version-controlled.
- [ ] No secrets, personal data samples, or production-sensitive details are committed.

## Deployment
- [ ] Rule is first tested in a controlled environment.
- [ ] Automation is not enabled until the alert is validated.
- [ ] Rollback or disablement procedure is known.
- [ ] Rule performance and alert volume will be reviewed after release.
