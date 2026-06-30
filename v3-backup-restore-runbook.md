# InfluxDB 3 Enterprise v3 Backup and Restore Runbook

## Purpose
This runbook provides a practical, operator-first workflow for backup and restore in InfluxDB 3 Enterprise v3 using the built-in `influxdb3` CLI.

## Audience
- SREs
- Platform engineers
- On-call support engineers

## Diagram labels (legend)
- `PRECHECK`: Required safety/health validation before action
- `ACTION`: Command that changes state
- `VERIFY`: Command that confirms expected state
- `POST`: Required follow-up after a completed action

---

## End-to-end flow

```mermaid
flowchart TD
    A[PRECHECK: show backups and restores] --> B{Any active restore?}
    B -->|Yes| C[Wait/cancel and re-check]
    B -->|No| D[ACTION: create backup or create restore]
    D --> E[VERIFY: status backup/restore]
    E --> F{Completed?}
    F -->|No| E
    F -->|Yes| G[POST: restart affected nodes]
    G --> H[POST: validation queries]
    H --> I[Done]
```

## Restore lifecycle

```mermaid
sequenceDiagram
    participant Op as Operator
    participant CLI as influxdb3 CLI
    participant Cl as InfluxDB Cluster

    Op->>CLI: influxdb3 show backups --token "$TOKEN"
    CLI->>Cl: list backups
    Cl-->>CLI: backup list
    CLI-->>Op: backup names

    Op->>CLI: influxdb3 create restore --token "$TOKEN" <BACKUP_NAME>
    CLI->>Cl: start restore job
    Cl-->>CLI: restore job accepted (async)
    CLI-->>Op: restore started

    loop monitor
      Op->>CLI: influxdb3 status restore --token "$TOKEN"
      CLI->>Cl: get restore status
      Cl-->>CLI: running/completed/failed
      CLI-->>Op: current status
    end

    Op->>Cl: restart affected node(s)
    Op->>Cl: run validation queries
```

---

## Preconditions

- `influxdb3` CLI is installed and can reach the target cluster.
- Admin token is exported:

```bash
export TOKEN='<admin-token>'
```

- You are targeting a backup/restore-capable node (compactor-capable node or `mode=all`).
- You understand restore is asynchronous and only one restore may run cluster-wide at a time.

## Precheck commands

```bash
influxdb3 show backups --token "$TOKEN"
influxdb3 show restores --token "$TOKEN"
```

If backup/restore endpoints are unavailable (for example, 404), verify your deployment mode and feature support before proceeding.

---

## Backup runbook

### Step B1 - Create backup

```bash
influxdb3 create backup --token "$TOKEN"
```

### Step B2 - Monitor backup

```bash
influxdb3 status backup --token "$TOKEN"
```

### Step B3 - Verify backup inventory

```bash
influxdb3 show backups --token "$TOKEN"
```

Expected success indicators:
- `STATUS=completed`
- `FILES > 0`
- `SIZE (BYTES) > 0`

---

## Restore runbook

### Step R1 - Identify backup name

```bash
influxdb3 show backups --token "$TOKEN"
```

Example backup name:
`2026-06-30T13:53:31Z`

### Step R2 - Start restore

```bash
influxdb3 create restore --token "$TOKEN" 2026-06-30T13:53:31Z
```

### Step R3 - Monitor restore

```bash
influxdb3 status restore --token "$TOKEN"
influxdb3 show restores --token "$TOKEN"
```

### Step R4 - Post-restore restart
Restart affected node(s) after restore completion so in-memory state refreshes.

### Step R5 - Post-restore validation
Validate critical databases/tables:
- expected row counts and time ranges
- expected schema/table visibility
- dashboard/query paths return expected results

---

## Decision matrix

| Condition | Action |
|---|---|
| No backup exists | Run backup workflow first |
| Restore already active | Wait for completion or cancel before new restore |
| Restore completed but data looks stale | Restart affected node(s), then re-validate |
| Backup exists but counts are zero | Re-run backup and verify status/inventory |

---

## Restore drill checklist (recommended)
Run in non-production first.

- [ ] Confirm target backup exists
- [ ] Confirm no active restore
- [ ] Start restore from selected backup
- [ ] Monitor to completion
- [ ] Restart affected node(s)
- [ ] Execute validation query suite
- [ ] Record timestamps (start, complete, validate)

---

## Troubleshooting labels and actions

| Label | Symptom | Action |
|---|---|---|
| AUTH | Command denied / unauthorized | Validate token scope and value |
| CONCURRENCY | New restore rejected | Check for existing restore and wait/cancel |
| NAME_MISMATCH | Restore start fails for backup name | Copy exact backup name from `show backups` |
| INCOMPLETE_BACKUP | Suspiciously small backup | Re-check status and backup inventory |
| POST_RESTORE_STATE | Data not reflected after restore | Restart nodes, re-run validation |

---

## Operational notes
- Backup and restore are asynchronous operations.
- Only one restore may run cluster-wide at a time.
- Use maintenance windows for production restores.
- Keep a versioned validation checklist in-repo with this runbook.
