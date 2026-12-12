# Lab Architecture

## Overview

This project implements a small SOC monitoring environment using
Splunk Enterprise and Splunk Universal Forwarder.

The lab contains three systems:

| System | Role | IP Address |
|---|---|---|
| Arch Linux Host | SSH test client | 192.168.122.1 (observed source IP) |
| Debian Linux VM | Monitored endpoint | 192.168.122.95 |
| Ubuntu Linux VM | Splunk SIEM server | 192.168.122.66 |

## Log Collection Pipeline

1. The Arch Linux host generates controlled SSH login attempts
   against the Debian endpoint.
2. Debian records SSH authentication events in `/var/log/auth.log`
   through rsyslog.
3. Splunk Universal Forwarder monitors `/var/log/auth.log`.
4. The forwarder sends events to Splunk Enterprise over TCP port 9957.
5. Splunk indexes the events in the `main` index using the
   `linux_secure` sourcetype.

## SIEM Processing

Splunk Enterprise processes the collected authentication events
to support:

- Failed SSH login monitoring
- Successful SSH login monitoring
- Source IP analysis
- Targeted username analysis
- SSH brute-force detection
- Failed-login followed by successful-login correlation

## Network Configuration

| Setting | Value |
|---|---|
| Splunk Web | http://192.168.122.66:8000 |
| Splunk receiving port | 9957 |
| Splunk index | main |
| Sourcetype | linux_secure |
| Monitored log | /var/log/auth.log |

## Security Testing

Controlled tests were performed using:

- A nonexistent SSH username to generate failed login events.
- A valid Debian username to generate a successful login event.
- A sequence of six failed attempts followed by a successful login.

The correlation search identified six preceding failed attempts
from the same observed source IP within ten minutes of a successful
login.

## Notes

The observed source IP was 192.168.122.1, the libvirt network
gateway. It should not be interpreted as the physical host's
independent network address.
