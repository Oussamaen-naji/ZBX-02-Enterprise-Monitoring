# Agent 2 reference
Sanitized reconstruction of the lab settings, not a raw export or independently retested deployment script.

| Setting | LNX-SRV | WIN-SRV |
|---|---|---|
| Server | 192.168.50.10 | 192.168.50.10 |
| Hostname | LNX-SRV | WIN-SRV |
| ListenIP | 192.168.20.10 | 192.168.20.20 |
| ListenPort | 10050 | 10050 |
| TLSConnect / TLSAccept | psk | psk |
| TLSPSKIdentity | ZBX02-LNX-SRV | ZBX02-WIN-SRV |
| TLSPSKFile | /etc/zabbix/lnx-srv.psk | C:\Program Files\Zabbix Agent 2\win-srv.psk |
| ServerActive | 192.168.50.10 | Not configured |

Generate unique PSKs locally and configure matching identities and keys in Zabbix. Restrict inbound TCP 10050 to 192.168.50.10. Disable broad installer firewall rules. Passive encrypted monitoring was validated; active Linux collection was configured but not independently demonstrated.
