# Virtual appliance

Four OVF packages exported by the owner; external private backup upload and import validation are not yet confirmed. No public download link is provided.

Before distribution: remove personal SMTP credentials, regenerate PSKs and TLS keys, remove sensitive backups and logs, verify redistribution rights for all included software (especially Windows Server), and test import into an isolated VMware environment.

For large files, use an external download link with SHA-256 checksums rather than committing virtual disks directly.

## Import checklist
1. Keep each OVF with its referenced VMDK, manifest and auxiliary files; verify checksums.
2. Import into an isolated VMware environment; avoid duplicate IP addresses.
3. Map MONITORING and SERVERS networks to the intended isolated segments, and WAN to NAT.
4. Start PF-FW, ZBX-SRV, LNX-SRV, then WIN-SRV.
5. Verify routing, HTTPS, agent/SNMP collection, web scenarios and dashboard health. Test notifications only with your own credentials.

This checklist is proposed, not evidence of a completed import test.
