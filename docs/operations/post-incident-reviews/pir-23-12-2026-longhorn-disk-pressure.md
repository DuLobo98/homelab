# Post-incident review: Longhorn disk pressure and reduced replica redundancy

## Summary

On 23 December 2026, all three Longhorn disks had too little free space to schedule new replicas. The largest consumer was the Prometheus volume, which held about a month of local snapshots. A filesystem alert drew attention to the problem when two disks had only 4% free. During recovery, the Prometheus volume had just one read-write replica. The operator expanded all three virtual disks by 50 GiB each. By the 24 December check, all three disks were schedulable with more than 70% free and the volumes were healthy.

## Impact

| Area | Detail |
| --- | --- |
| Start | Unknown. Rebuilds were already queued at 21:13 UTC on 23 December 2026. |
| End | Recovery confirmed on 24 December 2026 UTC. The exact recovery time was not recorded. |
| Duration | Unknown. The available logs do not establish when free space first crossed the scheduling threshold. |
| Affected services | Longhorn across all three control-plane nodes. Six volumes were degraded after node 03 restarted. |
| User impact | No outage or data loss was reported. |

## Timeline

| Time | Event |
| --- | --- |
| 23 Dec, time unknown | A Prometheus filesystem alert prompted investigation. Nodes 01, 02 and 03 had 8, 8 and 17 GiB free respectively on 199 GiB disks. All three disks reported `Schedulable=False`. |
| 23 Dec, 21:13–21:14 UTC | Longhorn deferred replica rebuilds. Node 03 reached its limit of five concurrent rebuilds. |
| 23 Dec, 21:25 UTC | Talos on node 01 detected the increase from 200 to 250 GiB on `/dev/sdb`. The Longhorn partition still occupied about 200 GiB. |
| During recovery | After node 03 restarted, Talos reported a 268 GB partition (about 250 GiB). Six volumes were degraded while replicas recovered. |
| 24 Dec, verification | All disks were schedulable and volumes were healthy. The Prometheus volume reported about 47 GiB of actual usage. |

## Detection and response

### Detection

The filesystem alert was configured to fire after 30 minutes below 5% free. Longhorn requires more than 25% free to schedule a new replica, so the alert came well after the disks lost scheduling capacity. The predictive filesystem alert also required less than 15% free and a forecast of exhaustion within 24 hours. Neither rule warned at the Longhorn threshold.

### Response

The operator compared disk capacity, volume usage and local snapshots, then expanded the virtual disks in Proxmox. Checking the Talos partition separately exposed the delay between expanding the virtual disk and making space available to Longhorn. Recovery checks covered disk free space, scheduling and volume health. The [Longhorn storage alert runbook](../runbooks/longhorn-storage-alert.md) records these checks for future incidents.

## Root cause and contributing factors

### Root cause

Local storage usage pushed every disk below Longhorn's minimum free-space threshold. The 20 GiB Prometheus volume reported 158.8 GiB of actual usage per replica, almost 80% of a 199 GiB disk. Its 30 local snapshots ranged from about 1.5 to 5 GB each, with the oldest about a month old. Snapshots preserve older versions of changed blocks, so a busy time-series database can consume many times its PVC capacity across its snapshot history.

The evidence does not establish why 30 snapshots remained or which cleanup actions reduced usage. Adding 50 GiB alone cannot explain the subsequent recovery to over 70% free.

### Contributing factors

- Replication placed the same storage demand on all three nodes, leaving no suitable disk for a new replica.
- The existing alerts tracked filesystem exhaustion and missed the earlier loss of replica scheduling capacity.

## What went well

- Comparing Longhorn actual usage with PVC capacity identified the largest consumer. Engine status showed which replicas could serve reads.

## What needs improvement

- Alert while there is still room to rebuild replicas and identify unusually large snapshot histories early.
- Match backup and snapshot retention to each workload so monitoring data does not accumulate scheduled local snapshots.

## Follow-up actions

| Action | Owner | Priority | Status |
| --- | --- | --- | --- |
| Deploy and verify six Longhorn alerting rules covering disk space (35% free warning and 25% critical), scheduling, volume growth and replica health. | DevOps | High | Complete |
| Roll out the revised [backup and snapshot policies](../backups-and-recovery.md) for `longhorn` and `longhorn-critical`. Add `longhorn-monitoring` for logs and metrics. | DevOps | High | Complete |

## References

- [Longhorn storage alert runbook](../runbooks/longhorn-storage-alert.md)
- [Alerting and notification routing](../alerting.md)
- Longhorn alert rules in `kubernetes/longhorn/longhorn-alerts.yaml`
