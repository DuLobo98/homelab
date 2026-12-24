# Storage and data protection

## Storage classes

| Class | Backend | Replicas | Reclaim policy | Intended use |
| --- | --- | --- | --- | --- |
| `longhorn` (default) | Longhorn | 2 | Retain | General persistent workloads |
| `longhorn-critical` | Longhorn | 3 | Retain | Databases |
| `longhorn-monitoring` | Longhorn | 2 | Retain | Monitoring metrics and logs |
| `nfs` | NAS export `192.168.1.205:/volume1/homelab/k8s` | NAS-managed | Retain | Workloads requiring NFS semantics |

Each Talos node has a dedicated 200 GiB data disk. Talos provisions it as the `longhorn` user volume and mounts it at `/var/mnt/longhorn`. The Longhorn default data path is that mount. Longhorn and NFS CSI run in privileged namespaces because they require host-level storage access.

`Retain` prevents automatic backend deletion when a PersistentVolumeClaim is deleted. It does not replace an intentional data-retention process; operators must remove retained volumes explicitly when decommissioning a workload.
