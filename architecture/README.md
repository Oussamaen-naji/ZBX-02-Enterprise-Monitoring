# Network architecture

```mermaid
flowchart TD
 WAN[VMware NAT] --- PF[PF-FW / pfSense]
 PF --- M[MONITORING 192.168.50.0/24]
 PF --- S[SERVERS 192.168.20.0/24]
 M --- Z[ZBX-SRV .50.10]
 M --- A[ADMIN-PC .50.254]
 S --- L[LNX-SRV .20.10]
 S --- W[WIN-SRV .20.20]
```

| Host | OS | IP | Gateway |
|---|---|---|---|
| ZBX-SRV | Ubuntu 24.04 | 192.168.50.10/24 | 192.168.50.1 |
| LNX-SRV | Debian 12 | 192.168.20.10/24 | 192.168.20.1 |
| WIN-SRV | Windows Server 2022 Core | 192.168.20.20/24 | 192.168.20.1 |
| PF-FW | pfSense CE | 192.168.50.1 / 192.168.20.1 | VMware NAT |
| ADMIN-PC | Windows host | 192.168.50.254/24 | Host-specific |

MONITORING uses VMnet5; SERVERS uses VMnet2. Total VM allocation: 6 vCPU, 7 GB RAM, 130 GB maximum virtual disk capacity.

```mermaid
flowchart LR
 A[Administrator] -->|HTTPS| F[Nginx / PHP frontend]
 F --> D[(MySQL)]
 Z[Zabbix server] --> D
 F -. Runtime communication .-> Z
 Z -->|TCP 10050 TLS-PSK| L[Linux and Windows agents]
 Z -->|SNMP / ICMP| P[pfSense]
 Z -->|HTTP| W[Nginx / IIS]
 Z -->|SMTP STARTTLS| E[Email notifications]
```
