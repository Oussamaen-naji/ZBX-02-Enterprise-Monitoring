# Monitoring and incident settings
Sanitized reference reconstructed from lab observations.

- Linux: Linux by Zabbix agent; Windows: Windows by Zabbix agent.
- pfSense: Network Generic Device by SNMP, UDP 161, SNMPv2c on LAN only; community omitted. ICMP monitoring also enabled.
- Nginx process item: proc.num[nginx], 30s; High trigger: last(/LNX-SRV/proc.num[nginx])=0.
- Windows W3SVC: existing template service.info["W3SVC",state], 1m; Average trigger: min(/WIN-SRV/service.info["W3SVC",state],#3)<>0.
- Web scenarios: Nginx HTTP Availability (http://192.168.20.10/zbx02.html), IIS HTTP Availability (http://192.168.20.20/); 30s interval, 5s timeout, one attempt, HTTP 200 expected. Nginx also checks required text ZBX-02 Enterprise Monitoring.
- High web triggers: last(/LNX-SRV/web.test.fail[Nginx HTTP Availability])<>0 and last(/WIN-SRV/web.test.fail[IIS HTTP Availability])<>0.
- Web-to-service dependencies cannot suppress an event that fires before its parent.
- Operator role: read-only host groups, monitoring views, acknowledgement and comments; no administration or API access.
- SMTP: smtp.gmail.com:587, STARTTLS, peer and hostname verification; credentials and addresses omitted.
- Action: severity >= Average, immediate notification to IT Operations; problem, update and recovery operations.
