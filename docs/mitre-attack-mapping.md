# MITRE ATT&CK mapping

This page records the intended behaviour and scope of the example detections. ATT&CK mappings describe the behaviour a detection may help identify; they do not prove that a technique occurred.

| Detection | Technique | Tactic | Rationale | Important limitation |
|---|---|---|---|---|
| Repeated failed sign-ins | [T1110 – Brute Force](https://attack.mitre.org/techniques/T1110/) | Credential Access | Repeated authentication failures may indicate password guessing or brute-force activity. | User error, expired passwords, and misconfigured applications can also create failure bursts. |
| Successful sign-in after failures | [T1078 – Valid Accounts](https://attack.mitre.org/techniques/T1078/); [T1110 – Brute Force](https://attack.mitre.org/techniques/T1110/) | Initial Access; Credential Access | A successful authentication shortly after repeated failures can warrant investigation for possible credential compromise. | The sequence is a triage signal only. It does not establish that the successful sign-in was malicious. |

## Investigation context

For an alert, review:

- Whether the account is expected to authenticate from the observed source and location.
- Whether the failures and success share an IP address, application, device, or other context.
- Conditional Access outcomes and authentication details available in the tenant.
- Recent password resets, MFA changes, risky sign-in indicators, and helpdesk activity.
- Whether other accounts show similar patterns.

## Mapping maintenance

Review mappings when query logic changes. Use the current MITRE ATT&CK website as the source of truth for technique names and identifiers.
