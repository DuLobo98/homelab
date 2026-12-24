# Longhorn storage alert

Check the affected node, disk, volume and alert in Prometheus or Grafana. The
disk warning fires below 35% free; the critical alert fires below the configured
25% minimum. `LonghornDiskUnschedulable` can also indicate scheduling problems
unrelated to disk space.

```bash
kubectl -n longhorn-system get nodes.longhorn.io
kubectl -n longhorn-system get volumes.longhorn.io
kubectl -n longhorn-system get events --sort-by=.lastTimestamp
```

In the Longhorn UI, inspect the affected disk's conditions and the affected
volume's replica, rebuild and snapshot status. For `LonghornVolumeActualSizeHigh`,
actual size includes snapshot data and can exceed the provisioned volume size.
Check disk free space before attempting cleanup; snapshot merges can require
temporary space. Do not remove files from the Longhorn data directory.

For degraded or faulted volumes, check replica health and recovery progress
before draining or rebooting nodes. Confirm backup availability and preserve
needed recovery points before deleting snapshots or backups. Once resolved,
verify the volume and disk status and confirm the alert clears.
