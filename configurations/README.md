# Configuration reference

Sanitized summary, not a full configuration export.

| Source | Destination | Protocol |
|---|---|---|
| ADMIN-PC | ZBX-SRV | TCP 22,443 |
| ADMIN-PC | LNX-SRV | TCP 22 |
| ZBX-SRV | LNX-SRV, WIN-SRV | TCP 10050,80; ICMP |
| LNX-SRV | ZBX-SRV | TCP 10051 |
| ZBX-SRV | PF-FW | UDP 161; ICMP |
| Internal networks | PF-FW | DNS 53 TCP/UDP, NTP 123 UDP |
| ZBX-SRV | SMTP service | TCP 587 |

Agent 2 passive connections use TLS-PSK. Generate unique secrets locally. SNMPv2c is a lab exception. HTTPS uses a self-signed certificate. Same-subnet traffic is not necessarily filtered by pfSense; anti-lockout and SMTP rules remain broader than production requirements.

Never commit real PSKs, community strings, private keys, SMTP credentials, database dumps or raw configuration archives.

## Detailed references
- [Agent 2](agents.md)
- [Monitoring and incident management](monitoring.md)
- [Security and backups](security.md)

These are reconstructed, sanitized references, not exact configuration exports or independently retested scripts.
