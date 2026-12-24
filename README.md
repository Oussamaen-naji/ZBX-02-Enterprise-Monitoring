# ZBX-02 | Enterprise IT Monitoring & Incident Management

Personal infrastructure lab by **Oussama En-Naji**, OFPPT — Digital Infrastructure, Systems & Networks, December 2026.

## Overview
A single-site VMware laboratory implementing centralized monitoring, incident management and network security using Zabbix 7.0 LTS, pfSense, Ubuntu, Debian and Windows Server 2022.

## Architecture
See [network architecture and addressing](architecture/README.md).

## Results
| Indicator | Observed result |
|---|---|
| Available hosts | 4/4 |
| Web services | 2/2 |
| Registered monitoring items | 372 |
| Active incidents displayed before final snapshots | 0 |
| Notification types tested | PROBLEM, UPDATE, RECOVERY |
| Controlled incident acknowledgement | 3m 12s |
| Controlled incident duration | 16m 30s |

These are laboratory observations, not production SLA or statistical MTTR measurements. Individual validation of all 372 items was not performed.

## Technical scope
- VMware segmentation and pfSense filtering
- Zabbix server, MySQL, Nginx and PHP-FPM
- Agent 2 passive monitoring with TLS-PSK, SNMPv2c and ICMP
- Nginx and IIS web monitoring and controlled outage tests
- RBAC, SMTP notifications and native dashboards
- HTTPS-only frontend, host firewalls and backup integrity checks

## Repository
- [Architecture](architecture/README.md)
- [Technical documentation](documentation/README.md)
- [Configuration reference](configurations/README.md)
- [Validation results](tests/README.md)
- [Screenshots](screenshots/README.md)
- [Virtual appliance](virtual-appliance/README.md)

## Limitations
Single site, self-signed certificate, SNMPv2c, no HA, no full restore test, no confirmed post-final-snapshot reboot test. Active Linux collection and dynamic map links are not independently validated. Grafana, Ansible and distributed monitoring are future improvements.

## Publication status
Documentation and media are being prepared for publication. No live credentials or unsanitized appliance should be distributed.
