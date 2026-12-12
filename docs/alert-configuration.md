# SSH Brute Force Detection Alert

## Alert Overview

| Setting | Configuration |
|---|---|
| Alert Name | SSH Brute Force Detection |
| Alert Type | Scheduled |
| Severity | Medium |
| Schedule | Every 5 minutes |
| Cron Expression | */5 * * * * |
| Trigger Condition | Number of Results > 0 |
| Trigger Mode | Once |
| Expiration | 24 hours |
| Action | Add to Triggered Alerts |

## Detection Logic

The alert searches for five or more failed SSH authentication
attempts from the same source IP within a rolling 10-minute
search window.

The SPL query is available in:

`../spl/brute-force-detection.spl`

## Validation

The alert was tested using controlled SSH authentication attempts
against the Debian endpoint.

Repeated failed login events were generated using a nonexistent
SSH username.

The alert appeared in Splunk's Triggered Alerts page, confirming
that the scheduled detection was firing.

## Limitations

- The alert uses a source-IP-based threshold.
- It does not independently confirm account compromise.
- The configured action adds the result to Triggered Alerts.
- Email and webhook notifications are not configured.
