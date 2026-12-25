# Security and backup reference
Sanitized summary; not a complete firewall export.

- ZBX-SRV: nftables default-drop input/forward; allow established traffic, loopback, required ICMPv6, admin 192.168.50.254 TCP 22/443 and Linux agent 192.168.20.10 TCP 10051.
- LNX-SRV: default-drop input/forward; admin SSH; ZBX-SRV HTTP, ICMP and TCP 10050.
- WIN-SRV: scoped inbound HTTP, ICMP and TCP 10050 from ZBX-SRV; broad Agent 2 installer rule disabled.
- pfSense: MONITORING 192.168.50.0/24 and SERVERS 192.168.20.0/24; DNS/NTP to firewall; scoped monitoring flows; internet web access and SMTP submission. Anti-lockout and SMTP destination scope are lab exceptions.
- Frontend: HTTPS only, TLS 1.2/1.3, self-signed certificate with IP/DNS SAN; HTTP port 80 closed on ZBX-SRV.
- SSH: root login disabled, MaxAuthTries 3, X11 forwarding and empty passwords disabled; password authentication retained in lab.
- MySQL: local zabbix database and database-scoped user; no remote database exposure.
- Backup: compressed mysqldump and configuration tar archive under /var/backups/zbx02, root-only permissions. gzip and tar integrity checks passed; restore not tested. Archives contain secrets and must remain private.
