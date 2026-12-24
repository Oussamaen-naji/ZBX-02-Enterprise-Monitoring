# Validation results

- Four hosts available and two web scenarios OK before final snapshots.
- Nginx and IIS interruption and recovery detected.
- Nginx controlled incident on 22 December 2026: detected 21:27:15, acknowledged 21:30:27, administrative update 21:40:19, recovered 21:43:45.
- PROBLEM, UPDATE and RECOVERY email receipt verified during the controlled test.
- Operator access restricted through RBAC.
- HTTPS TCP 443 accessible and frontend HTTP TCP 80 blocked.
- SQL gzip and configuration archive integrity checked.

## Reservations
Trigger dependencies did not eliminate all duplicate events. No complete backup restore, external backup verification or post-final-snapshot reboot validation documented. Final snapshots were user-reported. No statistical MTTR claim.
