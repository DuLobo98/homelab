# Backups, snapshots and recovery

## Backup design

Longhorn backs up volumes to the RustFS S3-compatible target
`s3://backups-longhorn@us-east-1/`. Credentials and endpoint configuration are
obtained from 1Password through External Secrets. Backups provide remote recovery
points; snapshots are local to the Longhorn volumes.

| Storage class | Job group | Backups retained per volume | Recurring snapshots retained |
| --- | --- | --- | --- |
| `longhorn` | `default` | 15 daily and 4 weekly | 5 snapshots, taken every 12 hours |
| `longhorn-critical` | `critical` | 15 daily, 8 weekly and 6 monthly | 48 hourly |
| `longhorn-monitoring` | `monitoring` | 7 daily | No separate recurring snapshot job |

Backup and replica operations can create local snapshots even for volumes without a recurring snapshot job.

Each recurring snapshot job expires only its own snapshots. Manual snapshots
and snapshots from retired jobs need separate review before deletion.
Longhorn automatically removes unneeded snapshots from recurring backups.
The cleanup job purges removable and system snapshots daily for normal and
monitoring volumes and every two hours for critical volumes.

Each storage class selects one recurring-job group. Longhorn also assigns
`default` to volumes with no recurring jobs.

## Recovery

Identify the affected PVC and Longhorn volume, choose a recovery point, and
stop the workload before replacing or reverting its data. Coordinate any
temporary workload changes with Argo CD so it does not restart the workload
during recovery. A restore returns data to the selected point in time; writes
made afterwards are not included.

### Restore a backup

1. In the Longhorn UI, open **Backup** and select the volume and backup to
   restore from the RustFS target.
2. Restore the backup to a new, uniquely named volume and wait for the restore
   to finish. Keep the original volume until the restored data is verified.
3. Create a PV and PVC for the restored volume, and verify the data using an
   isolated workload. A restored volume is not automatically bound to the
   original PVC.
4. Update the workload's storage binding through GitOps, start the workload,
   and verify application health and data. Confirm the restored volume has
   the intended recurring jobs.

For StatefulSet claims, follow the Longhorn
[StatefulSet restore procedure](https://longhorn.io/docs/1.11.0/snapshots-and-backups/backup-and-restore/restore-statefulset/).
See also [restore from a backup](https://longhorn.io/docs/1.11.0/snapshots-and-backups/backup-and-restore/restore-from-a-backup/).

### Recover from a local snapshot

In the Longhorn UI, open the volume's **Snapshots and Backups** section and
select the desired snapshot. Restore it to a separate volume for inspection
when possible; otherwise, revert the stopped workload's volume to the snapshot.
Reverting changes the existing volume and discards the current state after the
chosen recovery point. Start the workload only after the operation completes,
then verify the recovered application data.
