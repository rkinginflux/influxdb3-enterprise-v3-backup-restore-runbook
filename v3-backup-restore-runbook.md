# InfluxDB 3 Enterprise v3 Backup and Restore Runbook

## Scope
This runbook covers backup and restore operations for InfluxDB 3 Enterprise v3 when using built-in CLI backup/restore workflows.

## Preconditions
- You can run `influxdb3` CLI against the target cluster.
- You have an admin token exported in shell:

```bash
export TOKEN='<admin-token>'
```

- You are targeting a node that supports backup/restore operations (compactor-capable node or `mode=all`).
- You understand restore is asynchronous and cluster-wide (one restore at a time).

## Quick Health Checks

```bash
influxdb3 show backups --token "$TOKEN"
influxdb3 show restores --token "$TOKEN"
```

If these commands return endpoint errors (for example 404), verify your deployment mode and backup/restore support for your cluster configuration.

## Backup Procedure

### 1) Create backup

```bash
influxdb3 create backup --token "$TOKEN"
```

### 2) Monitor backup status

```bash
influxdb3 status backup --token "$TOKEN"
```

### 3) Verify backup inventory

```bash
influxdb3 show backups --token "$TOKEN"
```

Example successful output fields to confirm:
- `STATUS=completed`
- non-zero `FILES`
- non-zero `SIZE (BYTES)`

## Restore Procedure

### 1) Identify backup name

```bash
influxdb3 show backups --token "$TOKEN"
```

Take the `NAME` you want to restore from, for example:
`2026-06-30T13:53:31Z`

### 2) Start restore

```bash
influxdb3 create restore --token "$TOKEN" 2026-06-30T13:53:31Z
```

### 3) Monitor restore progress

```bash
influxdb3 status restore --token "$TOKEN"
influxdb3 show restores --token "$TOKEN"
```

### 4) Post-restore node restart
After restore completes, restart affected node(s) so in-memory state is refreshed.

### 5) Post-restore validation
Run validation queries against critical databases/tables and confirm:
- expected row counts and time ranges
- expected schema/table visibility
- dashboard/query paths return expected results

## Restore Drill (Recommended)
Perform this in a non-production environment first.

1. Confirm backup exists.
2. Confirm no restore is active.
3. Run restore from selected backup.
4. Monitor until completed.
5. Restart affected node(s).
6. Run validation query suite.
7. Record timing metrics (start, finish, validation complete).

## Operational Notes
- Backup and restore are asynchronous operations.
- Only one restore can run cluster-wide at a time.
- Use a maintenance window for production restores.
- Keep a simple validation checklist versioned with this runbook.

## Troubleshooting

### Restore start fails
- Confirm token has required admin privileges.
- Confirm no other restore is already running.
- Re-check backup name exactly matches output from `show backups`.

### Backup appears incomplete
- Re-run `status backup` until terminal state.
- Confirm file and size counts are non-zero in `show backups`.

### Data not reflected after restore
- Ensure affected nodes were restarted post-restore.
- Re-run validation queries and compare against expected backup point.
