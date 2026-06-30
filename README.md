# InfluxDB 3 Enterprise v3 Backup and Restore Runbook

Clean, operational runbook for InfluxDB 3 Enterprise v3 backup and restore.

## Contents
- Main runbook: [`v3-backup-restore-runbook.md`](./v3-backup-restore-runbook.md)

## Highlights
- End-to-end flow diagram (Mermaid)
- Restore lifecycle sequence diagram
- Step-by-step backup and restore procedures
- Decision matrix for common scenarios
- Troubleshooting labels and corrective actions
- Restore drill checklist for non-production validation

## Quick start

```bash
export TOKEN='<admin-token>'
influxdb3 show backups --token "$TOKEN"
influxdb3 show restores --token "$TOKEN"
```

Then follow the full procedure in the runbook file.
