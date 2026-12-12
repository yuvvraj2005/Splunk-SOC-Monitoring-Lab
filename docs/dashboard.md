# SOC Monitoring Dashboard

## Overview

The SOC Monitoring Dashboard provides visibility into SSH
authentication activity collected from the Debian endpoint.

## Dashboard Panels

| Panel | Visualization | Purpose |
|---|---|---|
| SSH Failed Login Attempts | Column Chart | Displays failed SSH attempts over time |
| Top Source IPs | Bar Chart | Identifies IPs generating failed logins |
| Most Targeted Usernames | Bar Chart | Identifies usernames targeted by failed attempts |
| Successful SSH Logins | Statistics Table | Displays successful usernames and source IPs |
| SSH Brute-Force Detection | Statistics Table | Highlights IPs exceeding the configured threshold |
| Failed Attempts Followed by Successful Login | Statistics Table | Correlates repeated failures with subsequent successful logins |

## Data Source

- Index: main
- Sourcetype: linux_secure
- Source: /var/log/auth.log

## Detection Coverage

The dashboard supports investigation of:

- Repeated SSH authentication failures
- Suspicious source IP activity
- Targeted accounts
- Successful authentication events
- Potential brute-force activity
- Failed-login-to-successful-login sequences

## Limitations

The dashboard is based on SSH authentication logs from a single
Debian endpoint. It is a lab implementation, not a production
enterprise SOC deployment.
