# Splunk SOC Monitoring Lab

A hands-on Security Operations Center (SOC) monitoring lab built using Splunk Enterprise and Splunk Universal Forwarder.

## Objectives

- Collect Linux SSH authentication logs.
- Monitor failed and successful SSH login attempts.
- Detect potential SSH brute-force activity.
- Create scheduled Splunk alerts.
- Correlate repeated failed logins followed by successful authentication.
- Build a SOC monitoring dashboard.

## Lab Environment

| Component | Platform |
|---|---|
| SIEM Server | Ubuntu Linux VM |
| Log Forwarder | Splunk Universal Forwarder |
| Monitored Endpoint | Debian Linux VM |
| Test Client | Arch Linux Host |
| SIEM | Splunk Enterprise |

## Detection Capabilities

- SSH failed-login monitoring
- Source IP analysis
- Targeted username analysis
- Brute-force threshold detection
- Successful login monitoring
- Failed-to-successful login correlation

## Status

Lab implemented and detection tests validated.

More documentation and screenshots will be added.
