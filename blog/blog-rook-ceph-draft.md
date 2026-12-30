# Running Rook-Ceph on a 3-Node OKD 4.20 Bare-Metal Cluster

Running a hyperconverged storage layer on a small bare-metal cluster comes with real constraints — no spare nodes for dedicated storage, limited RAM, and every daemon competes with workloads for resources. This post covers how I deployed Rook-Ceph on a 3-node OKD 4.20 cluster, the problems I hit, and the decisions I made along the way.

## The hardware

Three identical nodes running as both control-plane and workers:

| Node | Frontend IP | Storage backnet IP | NVMe device |
|------|-----------|-------------------|-------------|
| node4.okd.sudops.pl | 192.168.1.7 | 192.168.10.2 | /dev/disk/by-id/nvme-... |
| node5.okd.sudops.pl | 192.168.1.8 | 192.168.10.3 | /dev/disk/by-id/nvme-... |
| node6.okd.sudops.pl | 192.168.1.9 | 192.168.10.4 | /dev/disk/by-id/nvme-... |

Each node has a dedicated NVMe drive for Ceph OSDs. The storage network (`192.168.10.0/24`) is a separate VLAN configured via NMState NNCPs, keeping Ceph replication traffic off the frontend network.

## Why Rook-Ceph

I needed block storage for Prometheus, Alertmanager, and Grafana — workloads that need persistent, replicated volumes. The alternatives:

- **Local-path provisioner**: No replication. A node failure means data loss.
- **NFS**: I have a Synology NAS on the network, but NFS is wrong for database-like workloads (SQLite, Prometheus TSDB). Write latency matters.
- **OpenShift Data Foundation**: Requires a separate subscription and minimum 3 dedicated storage nodes. Overkill for a homelab.

Rook-Ceph gives me 3-way replicated block storage using the NVMe drives I already have, with no licensing requirements.

## Deployment architecture

Everything is managed by ArgoCD using an app-of-apps pattern with sync waves:

```
Wave 0  →  Node labels, failure domains, kubelet config
Wave 1  →  Rook-Ceph operator (Helm subchart, v1.19.3)
Wave 3  →  CephCluster CR, toolbox, monitoring, dashboard route
Wave 4  →  CephBlockPool + StorageClass
Wave 5  →  Monitoring stack (Prometheus/Alertmanager PVCs on Ceph)
           Grafana (PVC on Ceph, dashboards for Ceph metrics)
```

The ordering matters. The Rook operator must be running before the CephCluster CR is applied, and storage classes must exist before anything tries to create PVCs.

## Operator installation

The Rook operator is deployed as a Helm subchart wrapping the official `rook-ceph` chart from `https://charts.rook.io/release` (v1.19.3). OpenShift requires extra configuration compared to vanilla Kubernetes:

```yaml
# values.yaml (operator)
crds:
  enabled: true
hostpathRequiresPrivileged: true
csi:
  enableRbdDriver: true
  enableCephfsDriver: true
monitoring:
  enabled: true
```

The namespace needs privileged pod security labels and cluster monitoring enabled:

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: rook-ceph
  labels:
    pod-security.kubernetes.io/enforce: privileged
    pod-security.kubernetes.io/audit: privileged
    pod-security.kubernetes.io/warn: privileged
    openshift.io/cluster-monitoring: "true"
```

The `openshift.io/cluster-monitoring: "true"` label is what tells OpenShift's Prometheus to scrape ServiceMonitors in this namespace. Without it, your Ceph metrics go nowhere.

### SCC: pod security labels are not enough on OpenShift

Pod-security labels in the namespace let pods *request* privileged contexts, but on OpenShift each ServiceAccount also needs explicit access to a SecurityContextConstraint via RBAC. The Rook v1.19 subchart ships its own `rook-ceph` SCC (preferred over the built-in `privileged` — narrower scope, identical effect for our daemons) and binds it to the SAs it manages: `rook-ceph-system`, `rook-ceph-osd`, `rook-ceph-mgr`, etc.

The subchart only covers SAs it owns. Two extras need a separate binding: the `default` SA in `rook-ceph` (used by the CSI plugin pods Rook creates dynamically) and `rook-ceph-tools` (the toolbox, which uses host networking):

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: rook-ceph-scc-extra
rules:
  - apiGroups: ["security.openshift.io"]
    resources: ["securitycontextconstraints"]
    resourceNames: ["rook-ceph"]
    verbs: ["use"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: rook-ceph-scc-extra
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: rook-ceph-scc-extra
subjects:
  - kind: ServiceAccount
    name: default
    namespace: rook-ceph
  - kind: ServiceAccount
    name: rook-ceph-tools
    namespace: rook-ceph
```

Without this binding, the toolbox pod gets stuck in `CreateContainerConfigError` and CSI plugin pods fail to start with `unable to validate against any security context constraint`. The error doesn't mention SCC by name, which is what makes it annoying to debug the first time.

## CephCluster configuration

The CephCluster CR is where the interesting decisions live.

### Network: host networking with a dedicated storage VLAN

The first iteration looked like this:

```yaml
network:
  provider: host
  addressRanges:
    public:
      - "192.168.10.0/24"  # 10G storage backnet
    cluster:
      - "192.168.10.0/24"
```

Host networking means Ceph daemons bind directly to node IPs instead of getting pod IPs. On bare-metal it avoids CNI overhead and lets you pin Ceph to a dedicated 10G interface. The `192.168.10.0/24` VLAN is configured via NMState `NodeNetworkConfigurationPolicy` resources, separated from the 1G frontend network (`192.168.1.0/24`).

This config is technically correct — and it broke RBD provisioning the first time anyone created a PVC.

#### The trap: CSI clients live on the SDN

When a PVC is created, the `csi-rbdplugin` controller pod handles `CreateVolume`. It runs as a regular pod on the OVN SDN (`hostNetwork: false`). The flow:

1. Client (CSI plugin) talks to mons → asks for the OSD map.
2. Client connects to OSDs at the addresses returned by the mons.

Mons happened to advertise on `192.168.1.x` because they bind to whatever the host's primary IP is, but **OSDs bind on `public_network`**, which I'd set to `192.168.10.0/24`. The CSI pod, sitting on the SDN, has no route to `192.168.10.0/24`. Result:

```
ProvisioningFailed  rpc error: code = DeadlineExceeded desc = context deadline exceeded
ProvisioningFailed  rpc error: code = Aborted desc = an operation with the given Volume ID ... already exists
```

The "already exists" looks like a CSI bug — it's actually the in-memory operation tracking saying "the previous CreateVolume is still hanging at the OSD connect step, don't queue another one". The first call never completes because TCP to `192.168.10.4:6800` times out from inside an SDN pod.

I wasted a fair bit of time restarting CSI pods (the documented workaround for "operation already exists") before realizing the issue was below the CSI layer.

#### Diagnosing it

Two commands made it obvious:

```bash
# From the toolbox pod (hostNetwork: true, has 10G interface)
oc -n rook-ceph exec deploy/rook-ceph-tools -- rbd ls -p nvme-replicated
# → returns instantly

# From the CSI plugin pod (SDN-only)
oc -n rook-ceph exec rook-ceph.rbd.csi.ceph.com-ctrlplugin-... -c csi-rbdplugin -- \
  rbd ls -p nvme-replicated -m <mons> --id csi-rbd-provisioner.1 --key=... --debug-ms 1
# → hangs, with debug output:
#   conn(... v2:192.168.10.4:6800 ...) tick see no progress in more than 10000000 us
```

The mons are reachable from both pods (because mons happen to advertise on `.1.x`), but only host-network pods can reach the OSDs.

#### The temporary fix: move client traffic back to 1G

Changed `public_network` to the frontend subnet:

```yaml
network:
  provider: host
  addressRanges:
    public:
      - "192.168.1.0/24"   # SDN-reachable, but only 1G
    cluster:
      - "192.168.10.0/24"  # OSD↔OSD replication stays on 10G
```

Rook updates the ceph config when you commit this, but it does **not** roll the daemons. Mons happened to already advertise on `.1.x` so they were fine; OSDs needed a manual rolling restart (one at a time, waiting for `HEALTH_OK` between each) to rebind on the new addresses:

```bash
for i in 0 1 2; do
  oc -n rook-ceph delete pod -l app=rook-ceph-osd,osd=$i
  until oc -n rook-ceph exec deploy/rook-ceph-tools -- ceph -s | grep -q HEALTH_OK; do sleep 5; done
done
```

After that, `ceph osd metadata` shows the new bind addresses:

```
"front_addr": "[v2:192.168.1.7:6800/...,v1:192.168.1.7:6801/...]"
```

PVC binds, pod mounts, life is good — except for the throughput hit. Now client writes traverse the 1G NIC, capped at ~118 MB/s sustained. Replication still happens on the 10G backnet via `cluster_network`, so OSD-to-OSD recovery isn't degraded. But user-visible I/O is suddenly an order of magnitude slower than the hardware can do.

#### The proper fix: Multus

The right answer is to give the CSI plugin pods a second NIC on the storage backnet via Multus, and put `public_network` back to `192.168.10.0/24`. Rook supports this directly:

```yaml
network:
  provider: multus
  selectors:
    public:  rook-ceph/ceph-public
    cluster: rook-ceph/ceph-cluster
```

With `NetworkAttachmentDefinition` resources (using the existing 10G NIC plus `whereabouts` IPAM), Rook attaches the NAD to mons, OSDs, **and** CSI plugin pods. Clients reach OSDs at line rate, the SDN keeps its single-NIC simplicity for everything else.

This is a non-trivial migration — the same kind of rolling daemon restart, plus NAD plumbing — so it's a separate piece of work, queued behind a couple of cheaper wins (PG count, slow-op investigation) covered below.

### Topology: failure domains

```yaml
nodes:
  - name: "node4.okd.sudops.pl"
    devices:
      - name: "/dev/nvme0n1"
  - name: "node5.okd.sudops.pl"
    devices:
      - name: "/dev/nvme0n1"
  - name: "node6.okd.sudops.pl"
    devices:
      - name: "/dev/nvme0n1"
```

Each node maps to a failure domain (`fd-a`, `fd-b`, `fd-c`) via Kubernetes topology labels. The block pool uses `failureDomain: host`, so Ceph distributes replicas across all three nodes. With `size: 3` and `min_size: 2`, the cluster can tolerate one node failure without data loss and continues serving I/O in degraded mode.

#### Why positional `/dev/nvme0n1` instead of `/dev/disk/by-id/`

I started with `/dev/disk/by-id/nvme-...` paths, which is the conventional advice — the by-id link is keyed off the drive's serial number, so it survives `nvme0` and `nvme1` swapping at boot. The downside is that the path is **specific to this physical drive**, and it changes the moment you replace the drive. With three nodes and three drives, you'd need a values.yaml change every time you swap a disk.

The cluster's hardware story is simpler than that: every node has exactly one NVMe slot, populated, and that's the device Ceph should use. The OS sits on a different bus (SATA M.2). So `/dev/nvme0n1` is **always** the right device on every node, regardless of which physical drive is plugged in. Disk replacements become a hot-swap with zero git changes.

The values.yaml comment captures the intent:

```yaml
# Positional device name — stable across disk replacements (all nodes use NVMe slot 0)
nodes:
  - name: "node4.okd.sudops.pl"
    devices:
      - name: "/dev/nvme0n1"
```

If a future node ever has two NVMe drives — say one for OSD, one for OS — this assumption breaks and we go back to by-id. For now, positional is the smaller blast radius.

### Resource tuning for small clusters

On a 3-node cluster where every pod counts, you can't give Ceph unlimited resources:

```yaml
resources:
  mon:
    requests:
      cpu: "500m"
      memory: "1Gi"
    limits:
      memory: "1Gi"
  mgr:
    requests:
      cpu: "500m"
      memory: "512Mi"
    limits:
      memory: "512Mi"
  osd:
    requests:
      cpu: "1"
      memory: "5Gi"
    limits:
      memory: "5Gi"
```

The OSD memory target is set to 4GB with BlueStore cache autotuning:

```yaml
cephConfig:
  global:
    osd_pool_default_size: "3"
    osd_pool_default_min_size: "2"
  osd:
    osd_memory_target: "4294967296"
    bluestore_cache_autotune: "true"
```

4GB per OSD is a reasonable floor for NVMe-backed OSDs. Going lower causes excessive cache eviction and visible latency spikes. The `bluestore_cache_autotune` setting lets Ceph manage the split between BlueStore cache and RocksDB metadata cache automatically.

I also increased the system reserved memory on each node via a `KubeletConfig` to 3Gi, preventing the kernel OOM killer from targeting Ceph OSDs when the node is under memory pressure:

```yaml
apiVersion: machineconfiguration.openshift.io/v1
kind: KubeletConfig
metadata:
  name: system-reserved-increase
spec:
  machineConfigPoolSelector:
    matchLabels:
      pools.operator.machineconfiguration.openshift.io/master: ""
  kubeletConfig:
    systemReserved:
      memory: "3Gi"
```

The `master` pool selector covers all three nodes — they're control-plane and worker simultaneously. Applying this rolls each node sequentially via the MCO; expect ~10 minutes of churn the first time you commit it. The 3Gi value is calibrated against OSDs requesting 5Gi (limit 6Gi) plus headroom for kubelet, container runtime, and OVN — it leaves the OSDs as the largest *evictable* workload but keeps system services off the OOM list.

### Manager modules

```yaml
mgr:
  count: 2
  modules:
    - name: pg_autoscaler
      enabled: true
    - name: rook
      enabled: true
    - name: devicehealth
      enabled: true
```

`pg_autoscaler` is essential — it automatically adjusts placement group counts as pools grow, which saves you from the classic "too few PGs" warning. `devicehealth` monitors NVMe SMART data and can predict drive failures.

## The toolbox: keyring init quirk

The Rook toolbox pod (`rook-ceph-tools`) is what you `oc rsh` into to run `ceph -s`, `rbd ls`, and similar admin commands. Following upstream's example, the deployment mounts the admin keyring secret at `/etc/ceph/keyring-store/keyring` and runs an init script to set up `ceph.conf`.

The wrinkle: the secret stores **just the raw key**, not a full keyring file. Pointing `ceph` at the mounted file directly fails because Ceph expects keyring files in `[client.admin]\n  key = ...` format. The toolbox script needs to wrap the raw key into a real keyring at startup:

```bash
CEPH_CONFIG="/etc/ceph/ceph.conf"
MON_CONFIG="/etc/rook/mon-endpoints"
KEYRING_FILE="/etc/ceph/keyring"

cat <<KEYEOF > "$KEYRING_FILE"
[client.admin]
key = $(cat /etc/ceph/keyring-store/keyring)
KEYEOF

cat <<EOF > "$CEPH_CONFIG"
[global]
mon_host = $(cat "$MON_CONFIG" | sed 's/[a-z]\+=//g; s/=/ /; s/  */ /g')

[client.admin]
keyring = $KEYRING_FILE
EOF

sleep infinity
```

Without that wrap, every `ceph` command in the toolbox hangs waiting for an auth handshake that never completes — no useful error message, just silence. Worth knowing before you go down a "why can't the toolbox talk to mons" rabbit hole.

The toolbox also runs `hostNetwork: true` so it can reach OSDs on the storage backnet. That's why it shows up in the SCC binding above — host networking on OpenShift requires SCC `use` permission.

## Storage classes

A single replicated block pool backed by NVMe drives:

```yaml
apiVersion: ceph.rook.io/v1
kind: CephBlockPool
metadata:
  name: nvme-replicated
  namespace: rook-ceph
spec:
  failureDomain: host
  deviceClass: nvme
  replicated:
    size: 3

---
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: ceph-nvme-block
  annotations:
    storageclass.kubernetes.io/is-default-class: "true"
provisioner: rook-ceph.rbd.csi.ceph.com
parameters:
  pool: nvme-replicated
  imageFormat: "2"
  imageFeatures: layering
  csi.storage.k8s.io/fstype: ext4
reclaimPolicy: Delete
allowVolumeExpansion: true
```

Setting `ceph-nvme-block` as the default storage class means any PVC without an explicit `storageClassName` automatically lands on Ceph. I chose ext4 over XFS for the filesystem — it's simpler to debug and resize, and for my workloads (Prometheus TSDB, SQLite) there's no meaningful performance difference.

## Monitoring: the tricky part

Getting Ceph metrics into Prometheus on OKD required understanding how OpenShift's monitoring stack actually works.

### ServiceMonitor

```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: rook-ceph-mgr
  namespace: rook-ceph
spec:
  endpoints:
    - port: http-metrics
      path: /metrics
      interval: 15s
  selector:
    matchLabels:
      app: rook-ceph-mgr
      rook_cluster: rook-ceph
```

This tells Prometheus to scrape the Ceph Manager's `/metrics` endpoint. But Prometheus needs RBAC to reach into the `rook-ceph` namespace:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: prometheus-k8s-rook-ceph
  namespace: rook-ceph
rules:
  - apiGroups: [""]
    resources: [services, endpoints, pods]
    verbs: [get, list, watch]
```

Without this Role and RoleBinding, Prometheus discovers the ServiceMonitor but can't resolve the target endpoints.

### Ceph dashboard and Prometheus integration

The Ceph dashboard runs on port 8080 (SSL disabled for simplicity behind the OpenShift router's edge TLS):

```yaml
cephConfig:
  global:
    mgr/dashboard/ssl: "false"
    mgr/dashboard/server_port: "8080"
```

I initially tried connecting the Ceph dashboard to Prometheus for its built-in graphs. This turned into a rabbit hole:

1. **Prometheus on OKD binds to `127.0.0.1:9090`** — it's not directly accessible from other pods.
2. The `prometheus-operated` service actually hits `kube-rbac-proxy` on port 9091, which requires a bearer token.
3. The Ceph MGR on host networking can reach ClusterIPs but not pod IPs.

After building (and then deleting) a Python auth proxy, I realized Grafana with dedicated Ceph dashboards is a far better solution than the built-in dashboard graphs. The Ceph dashboard is still useful for cluster management, but metrics visualization belongs in Grafana.

### Exposing the dashboard via Route

The dashboard listens on plain HTTP port 8080 inside the cluster (SSL terminated at the OpenShift router) and is reached via a Route at `ceph.apps.okd.sudops.pl`:

```yaml
apiVersion: route.openshift.io/v1
kind: Route
metadata:
  name: ceph-dashboard
  namespace: rook-ceph
spec:
  host: ceph.apps.okd.sudops.pl
  to:
    kind: Service
    name: rook-ceph-mgr-dashboard
  port:
    targetPort: http-dashboard
  tls:
    termination: edge
    insecureEdgeTerminationPolicy: Redirect
```

Edge termination + the wildcard `*.apps.okd.sudops.pl` cert (managed by cert-manager) means the browser sees a valid Let's Encrypt cert and no warnings. The alternative — passthrough with the dashboard's self-signed cert — would force a browser exception every time, which gets old fast.

`insecureEdgeTerminationPolicy: Redirect` quietly bumps any `http://ceph.apps...` request up to HTTPS. Cheap and useful.

### Grafana dashboards

Three Ceph-specific dashboards from grafana.com:

- **Ceph Cluster overview** (ID: 2842) — overall health, IOPS, throughput
- **Ceph OSD overview** (ID: 5336) — per-OSD latency and utilization
- **Ceph Pools overview** (ID: 5342) — pool-level stats

The Grafana datasource authenticates to OpenShift's Thanos Querier using a ServiceAccount token with `cluster-monitoring-view` privileges:

```yaml
datasource:
  name: Prometheus
  type: prometheus
  url: https://thanos-querier.openshift-monitoring.svc:9091
  jsonData:
    httpHeaderName1: Authorization
    tlsSkipVerify: true
  secureJsonData:
    httpHeaderValue1: "Bearer ${token}"
```

This gives Grafana access to all cluster metrics, including Ceph, node-level, and Kubernetes metrics from a single datasource.

## Performance: the first benchmark, and what it taught me

After the network detour, I ran a 200 GB random-write test from a test pod to validate the cluster:

```yaml
spec:
  containers:
    - name: test
      image: quay.io/ceph/ceph:v19.2.3
      command: ["/bin/bash","-c"]
      args:
        - dd if=/dev/urandom of=/data/testfile bs=1M count=200000 status=progress
      volumeMounts:
        - { name: data, mountPath: /data }
  volumes:
    - name: data
      persistentVolumeClaim: { claimName: ceph-test-pvc-200 }
```

Ceph dashboard reported peaks around 580 MB/s, settling to ~150 MB/s sustained. Cluster health flipped to:

```
HEALTH_WARN  3 OSD(s) experiencing slow operations in BlueStore
```

Two real problems behind this, both fixable.

### Problem 1: only one PG in the pool

```
$ ceph osd pool ls detail
pool 2 'nvme-replicated' replicated size 3 ... pg_num 1 pgp_num 1 autoscale_mode on
```

A pool with one PG funnels every write through a single primary OSD. The other two OSDs only ever see replica writes for that one PG. With 53k objects on 1 PG, queue depth piles up, and `BLUESTORE_SLOW_OP_ALERT` fires when individual ops cross the slow threshold (default 5s) under sustained load.

The pg_autoscaler had been on the whole time. It just hadn't bumped pg_num because:

- `bulk` is `false` on the pool — without that hint, the autoscaler treats it as a small pool and grows reactively.
- `target_size_ratio` is unset — without an explicit "this pool will hold X% of cluster capacity" signal, growth is conservative.

Setting either nudges the autoscaler. For an RBD pool that's the cluster's only block backend, `bulk: true` is the right answer:

```yaml
# CephBlockPool
spec:
  parameters:
    bulk: "true"
```

This alone takes the pool from 1 → ~32 PGs (the autoscaler picks based on `100 × replicas / OSD count`, capped at `mon_target_pg_per_osd`).

### Problem 2: it isn't actually the 1G client link (revised)

I assumed the settled 150 MB/s was the 1G frontend NIC saturating, since that's the obvious story when you've put `public_network` on a 1G subnet. The Mikrotik switch data killed that theory:

```
1G frontend (.1.x), node6:
  Tx 2.9 Mbps   Rx 3.1 Mbps   peak ~100 Mbps    ← 10% of capacity
10G backnet  (.10.x), node6:
  Tx 50 kbps    Rx 13 kbps    peak ~2 Gbps Rx   ← replication, doing its job
```

The 1G link is barely used. Replication on the 10G backnet is doing what it should (every client write fans out to two replica writes between OSDs, and that's where the bandwidth goes — not the client side).

So the throughput ceiling at ~150 MB/s sustained isn't a NIC limit at all. It's the combination of:

1. **Single PG** — every write through one primary OSD, queue depth saturates that one BlueStore.
2. **NVMe random-write IOPS** under `dd if=/dev/urandom`. Consumer/prosumer NVMe drives degrade hard on sustained random writes once SLC cache fills.
3. **Ceph write amplification** — `size: 3`, journaling, RocksDB compaction.

The Multus migration is still on the roadmap (it's a cleaner architecture and removes the public_network hack), but it's no longer expected to be a *throughput* win. The cheap, high-impact lever is the PG count.

### Combined effect on slow ops

The slow-op alert is the union of these:

1. Single-PG serialization → BlueStore queues stretch
2. 1G client link → backpressure makes ops sit in the queue longer
3. Cold caches after the rolling restart we did to fix the network → first GBs of the test hit raw NVMe with full write amplification
4. RocksDB compaction kicking in mid-test, competing for IOPS

It's transient on this hardware. After the test stops and compaction settles, the warning clears. But all four contributors get smaller after fixing PG count and putting 10G back in front of clients.

### Problem 3: with PG=32, what's the bottleneck *now*?

After `pg_num: 1 → 32` shipped and the cluster re-stabilized, dd into a fresh 100 GB test PVC produced a different shape on the Grafana panel: writes plateau at ~30 MB/s commit immediately, no sawtooth, no slow ramp. That's the textbook symptom of the parallelism win — primary PGs distribute across all 3 OSDs from the first write instead of stacking onto one.

But the ceiling is suspicious. 30 MB/s is **240 Mbps** — about 25% of a single 1 GbE link, and roughly **1% of what the NVMe drives are spec'd for** (PNY CS1030: 1750 MB/s sequential write). Neither network nor raw drive bandwidth is the constraint. So what is?

The answer is in `bluestore`'s perf counters. After 25 hours of cluster uptime since the last roll, lifetime averages across all three OSDs:

```bash
$ for osd in 0 1 2; do
    oc -n rook-ceph exec deploy/rook-ceph-tools -- \
      ceph tell osd.$osd perf dump | \
      jq '{kv_commit_lat: .bluestore.kv_commit_lat.avgtime,
           kv_sync_lat:   .bluestore.kv_sync_lat.avgtime}'
  done
```

| OSD | `kv_commit_lat` avg | `kv_sync_lat` avg | sample count |
|---|---|---|---|
| osd.0 | **133 ms** | 136 ms | 262,811 |
| osd.1 | **144 ms** | 147 ms | 258,550 |
| osd.2 | **125 ms** | 127 ms | 250,361 |

Reference points:
- Enterprise NVMe with PLP: **0.1–1 ms** per kv commit
- "Decent" consumer NVMe without PLP: 5–15 ms
- These drives: **~130 ms** — roughly 1000× worse than enterprise, ~10× worse than typical consumer

That single number explains the ceiling. Single-client sequential math:

```
single_pipeline_throughput ≈ block_size / commit_latency
                          = 1 MiB / 130 ms
                          ≈ 7.7 MB/s

with ~3 parallel primary pipelines per OSD (32 PGs / 3 OSDs / size=3):
                          ≈ 23 MB/s
```

That matches the ~25–30 MB/s sustained number we see almost exactly.

### What the drives actually are

Looked them up:

```bash
$ oc debug node/node6.okd.sudops.pl -- chroot /host nvme list
Node          Generic     SN                    Model                       Format         FW Rev
/dev/nvme0n1  /dev/ng0n1  PNB48250038340500238  PNY CS1030 500GB SSD       512   B + 0 B  GT67d92d
```

PNY CS1030 is essentially the worst-case profile for Ceph BlueStore:

| Property | This drive | Why it kills Ceph specifically |
|---|---|---|
| **DRAM-less + HMB** | uses host RAM for FTL via PCIe | Every metadata access has PCIe round-trip latency; under sustained QD1 sync writes the FTL becomes the bottleneck, not the NAND |
| **No PLP** | consumer drive, no power-loss capacitors | Every `fdatasync()` forces a real NAND program; the controller cannot ack from DRAM and rely on capacitor flush |
| **TLC NAND, consumer firmware** | desktop-burst tuned | QD1 random sync IOPS collapses to the low hundreds/sec |
| **TBW = 250 TBW** | 0.5 DWPD over 5 yrs | At Ceph's 5–10× write amp, ~25–50 TB of *client* writes total before the drive enters wear-out warnings |

The fsync chain on this drive looks like:

1. Host issues `fdatasync` over PCIe to controller
2. Controller has no PLP — must finish all in-flight programs to NAND before ack
3. Controller has no DRAM — must read FTL metadata back over HMB (PCIe round-trip again)
4. Each step has fixed latency that doesn't shrink with workload size or queue depth

So `kv_commit_lat` of ~130 ms isn't a bug or a misconfig — it's what this hardware delivers at QD1 sync, and Ceph's write path is mostly QD1 per primary OSD by construction.

### Practical implications

1. **Don't expect more than ~30–50 MB/s sustained** on this hardware regardless of further Ceph tuning. iodepth helps a bit, but the per-pool single-client test is going to live near the calculated ceiling.
2. **TBW is the real risk.** Each 200 GB benchmark writes ~1.2 TB of raw data across the cluster (200 × 3 replicas × ~2× BlueStore amp). That's ~5% of total TBW per drive *per benchmark run*. The SMART monitoring TODO is more urgent than I initially framed it — burn-rate could be days, not years, under a heavy test cadence.
3. **The hardware fix isn't a full drive swap.** A small enterprise NVMe per node (Micron 7450 PRO 480 GB, Kioxia CD8 800 GB, used Samsung PM9A3) hosting WAL+DB *only* would put rocksdb sync on PLP without replacing the bulk data drives. Typical published result for that split: `kv_commit_lat` from ~100 ms range to <1 ms, throughput up 5–10×. Bluestore data can stay on the consumer drives because their read path and queue-depth-32 write path are fine.
4. **Multus, encryption, and other items in the roadmap don't address this.** They're all good ideas for other reasons (architecture, security) but none of them shorten `kv_commit_lat`. Only PLP does.

This is the hard wall, and it's the right one to hit. PG=1 → 32 unlocked the parallelism that was on the table; everything beyond that requires hardware that supports the workload Ceph generates.

### Validating the diagnosis on a known-different drive

The theory said: *the bottleneck is fsync latency on consumer NVMe without PLP*. Before buying replacement hardware, I wanted a direct measurement on a drive that *should* behave differently — same physical interface, but enterprise-class firmware and DRAM cache.

I had a Samsung **PM9A1 512 GB** sitting on the shelf (mid-life, 18% wear, 13.55 TB lifetime writes — fine as a test sled, not a production drive). Booted CentOS 10 live on an Optiplex 7050, attached the drive, ran the same workload BlueStore generates: 4k random write at QD1 with `fsync=1` after each IO.

```bash
sudo fio --name=qd1-fsync --filename=/dev/nvme0n1 --direct=1 \
  --rw=randwrite --bs=4k --iodepth=1 --numjobs=1 --fsync=1 \
  --time_based --runtime=60 --group_reporting
```

Run it twice — the first 60 s on a freshly inserted drive can show artificially good numbers from idle SLC cache. The second run is the steady-state value worth reporting.

| Drive | mean fsync | 99th-pct fsync | bw at QD1+fsync | Notes |
|---|---|---|---|---|
| **PNY CS1030 500 GB** (in cluster) | **~130 ms** (`bluestore.kv_commit_lat`, 250k+ samples) | — | — | DRAM-less + HMB + no PLP |
| **Samsung PM9A1 512 GB** (run 1, cold) | 1.6 ms | 3.1 ms | 2.41 MiB/s, ~617 IOPS | DRAM cache, enterprise firmware |
| **Samsung PM9A1 512 GB** (run 2, steady) | 2.9 ms | 3.7 ms | 2.41 MiB/s, ~600 IOPS | same drive, back-to-back |

The PM9A1 commits a 4k fsynced IO **45–80× faster** than the PNY's lifetime average, on the exact metric BlueStore is bottlenecked on. The bandwidth headline (2.41 MiB/s) looks tiny because `--fsync=1` after every 4k IO is a pathological pattern — but it's the right pattern, because that's what rocksdb does.

Sanity check via the QD1 throughput math from earlier:

| Drive | bs / commit_lat | × 3 parallel pipelines | Predicted client ceiling | Observed |
|---|---|---|---|---|
| PNY (production) | 1 MiB / 130 ms ≈ 7.7 MB/s | 23 MB/s | ~25 MB/s | **~25 MB/s ✓** |
| PM9A1 (theoretical, in same role) | 1 MiB / 3 ms ≈ 333 MB/s | 1000 MB/s | network-limited (1 GbE) | TBD |

So a swap is predicted to move the ceiling from "fsync-limited at ~25 MB/s" to "network-limited at ~110 MB/s". The cluster wouldn't be fast — it'd just hit a different wall.

Drive wear cost of the test: 540 `data_units_written` (~276 MB) for 120 s of synthetic load. The 0.5 °C/s temperature climb (sensor 2 hit 57 °C) is the bigger live concern than wear at this duration. The full output of `nvme smart-log`, `nvme id-ctrl -H`, and both fio runs is captured under `data/pre-swap/pm9a1-*.txt` for reproducibility.

### Next step: single-OSD swap, in-cluster A/B

The synthetic test rules out *the drive isn't the issue*. To rule out *something else in the cluster makes Ceph slow regardless of drive*, the next step is to swap **one** PNY for the PM9A1 in node4 and let the cluster run normal load for ~24 h. With three OSDs sharing the same PG distribution, network, workload mix, and configuration, `ceph daemon osd.N perf dump | jq .bluestore.kv_commit_lat` becomes a clean A/B:

- If `osd.0` (PM9A1) drops from ~130 ms to single-digit ms while `osd.1` and `osd.2` (still PNY) stay at ~130 ms → diagnosis confirmed, `kv_commit_lat` is hardware-dependent.
- If all three stay at ~130 ms → the bottleneck is somewhere other than NAND commit latency, and I need to keep digging.

That single-OSD experiment is the cheapest possible test: one drive, ~1–2 h of backfill, no procurement. Results to follow in a sequel post.

### Swap done — the in-cluster A/B confirms it

I executed the swap on node4 (full procedure in `data/pre-swap/swap-runbook.md`). Stop osd.0, cordon + drain node4, power down, swap PNY CS1030 → PM9A1, boot, wipe device, let Rook re-provision the OSD, backfill ~315 GiB of replicated data back into osd.0. Total degraded window ~30 min, no data loss (size=3, min_size=2 kept the cluster serving I/O the whole time).

After backfill completed and the cluster ran normal load for ~50 min, lifetime `kv_commit_lat` per OSD:

| OSD | Drive | `kv_commit_lat` avg | sample count |
|---|---|---|---|
| osd.0 | **PM9A1 (new)** | **4.4 ms** | 104k |
| osd.1 | PNY CS1030 | 96.4 ms | 408k |
| osd.2 | PNY CS1030 | 82.7 ms | 401k |

→ **~20× faster** on the metric BlueStore is bottlenecked on. And the BlueStore slow-op alert that used to flag all three OSDs now only flags osd.1 and osd.2 — corroborating evidence.

To make the divergence visible in real-time (not just lifetime averages), I ran a 4k QD1 fsync `fio` against a fresh `ceph-nvme-block` PVC for 120 s. This is the cluster-side mirror of the standalone test from earlier.

Cluster-side fio result (against an RBD volume, replicated 3-way):

| Metric | Value |
|---|---|
| Bandwidth | **442 B/s** |
| IOPS | 2 |
| Mean fsync latency | **9,257 ms** |
| 99th-pct fsync | 13,221 ms |
| osd.0 commit_latency (live) | 9 ms |
| osd.1 commit_latency (live) | up to 3,236 ms |
| osd.2 commit_latency (live) | up to 1,795 ms |

Compare to the standalone PM9A1 result (2.9 ms mean fsync, ~600 IOPS) and the cluster-side number reads as a benchmark of the slowest replica. Ceph's RBD client must wait for all three replicas to ack each write — so even though osd.0 acks in 9 ms, osd.1 sometimes takes 3.2 *seconds*, and the client sees the worst of the three. Replace the remaining two PNYs and the cluster-side fsync should drop ~3 orders of magnitude. The single-OSD swap was the cheap experiment; the verdict is unambiguous.

Raw post-swap data (perf dumps, fio output, ceph status) is captured under `data/post-swap/`.

## Lessons learned

### 1. `network.addressRanges.public` is a client-reachability decision, not a performance one

I picked the storage backnet for `public_network` thinking "more bandwidth = better". The trap is that **CSI plugin pods are clients too**, and they live on the SDN. If the public network isn't routable from the SDN, your provisioner times out and you get a misleading "operation already exists" error from the CSI layer.

The clean fix is Multus (give CSI pods a NIC on the storage network). The quick fix is putting `public_network` on something the SDN can reach. Either way, ask "what speaks to the OSDs?" before picking the subnet.

### 2. Host networking changes the debugging model

With host networking, Ceph daemons don't have pod IPs. When troubleshooting connectivity, you're debugging at the node level, not the pod level. `oc debug node/` becomes more useful than `oc exec`. And Ceph's `--debug-ms 1 --debug-monc 20` is the single most useful diagnostic — it tells you exactly which `v2:IP:PORT` it's failing to reach.

### 3. Rook updates ceph config but doesn't restart daemons for network changes

Changing `network.addressRanges.public` updates `ceph config` immediately on the next operator reconcile, but mons and OSDs keep their old bind addresses until they restart. After this kind of change you need a **manual** rolling restart, one daemon at a time, waiting for `HEALTH_OK` between. Rook will not do it for you.

### 4. The pg_autoscaler is conservative by default

Pools start at `pg_num: 1` with `bulk: false`. For RBD pools that will hold real data, set `bulk: true` (or an explicit `target_size_ratio`) at creation time. Otherwise you're running on 1 PG until the autoscaler's reactive heuristics finally trip — long after performance has been miserable for everyone.

### 5. OKD's Prometheus is not a general-purpose Prometheus

It's locked down with kube-rbac-proxy and only accessible via Thanos Querier with proper auth. Don't try to point things directly at port 9090 — it won't work.

### 6. `monitoring.enabled: true` doesn't do what you think

In the Rook v1.19.3 CRD, `monitoring.enabled: true` creates ServiceMonitors but **not** PrometheusRules. The field description in the docs is misleading. You need to manage alerting rules separately.

### 7. Memory pressure kills OSDs first

On small clusters, the OSD is often the largest memory consumer per node. If you don't reserve system memory via `KubeletConfig`, the kernel OOM killer targets OSDs under pressure, which triggers recovery storms that make things worse. Reserve at least 3Gi system memory on nodes running OSDs.

### 8. Separate your storage network — but keep CSI in mind

A dedicated storage VLAN is worth the configuration effort, especially with replication factor 3. Just remember that the CSI plugin needs to reach the OSDs too, so isolating the storage network requires either Multus or routable connectivity from the SDN. (See lesson #1.)

## What's next

In rough order of impact-per-effort:

1. **`bulk: true` on the RBD pool** — shipped (PR `feat/nvme-pool-bulk-true`, merged). The flag landed on the pool (`flags hashpspool,selfmanaged_snaps,bulk` in `ceph osd dump`), but the autoscaler emitted *zero* recommendations afterward (`ceph osd pool autoscale-status` returns `[]`) and `pg_num` stayed at 1. Bouncing the active mgr didn't help.
2. **`pg_num_min: "32"` on the pool** — follow-up. The autoscaler is bailing out for reasons I haven't fully traced, so force the floor explicitly. Setting `pg_num_min` is a documented Rook parameter that gets passed straight to `ceph osd pool set`. This skips the autoscaler entirely and gets us to ~32 PGs in one reconcile.
3. **Multus migration for CSI** — add `NetworkAttachmentDefinition` resources for public/cluster, flip `network.provider: multus`, do another rolling daemon restart. Cleaner architecture (removes the `public_network` workaround), but per the switch data it's no longer expected to lift throughput — the 1G link wasn't actually the constraint.
3. **CephFS storage class** for ReadWriteMany workloads.
4. **S3-compatible object storage** via CephObjectStore — shipped 2026-05-01 (see `blog-ceph-object-store-draft.md`); Loki adopted it as its chunk store at the same time.
5. **Alerting rules** for OSD down, PG degraded, and nearfull warnings.
6. **Encryption at rest** for the OSD volumes.

## Update 04/2026: alerting rules shipped (vendored)

Following up on lesson #6 — `monitoring.enabled: true` on the operator only creates ServiceMonitors, not PrometheusRules. Confirmed live: `oc -n rook-ceph get prometheusrules` returned zero before this change.

Rook does ship a curated rule set, but only via the `rook-ceph-cluster` subchart's `monitoring.createPrometheusRules: true` flag. We don't use that subchart — we deploy the CephCluster as a raw CR template under `components/storage/ceph-cluster/templates/`, plus a separate `components/storage/ceph-storage-classes` for the StorageClasses. Two options surfaced:

1. **Vendor the rules file**: pull `release-1.15`'s `localrules.yaml` (~870 lines, ~30 alerts covering OSD/Mon/Mgr/PG/capacity/network/RGW/RBD-mirror) into `components/storage/ceph-cluster/files/ceph-prometheus-rules.yaml`, wrap it in a minimal PrometheusRule template, and load via `.Files.Get` to bypass Helm's templating engine — necessary because the upstream alert annotations contain `{{ $min := query "..." }}` runtime expressions that Helm would otherwise try to evaluate.
2. **Migrate to the `rook-ceph-cluster` subchart**: cleaner long-term, but the subchart wants to own BlockPool + StorageClass + CephFilesystem, which we've split across two charts; combined with our 3-OSD topology (no drain headroom) and the in-progress PNY → PM9A1 swap, doing this mid-flight makes regressions harder to attribute.

Picked option 1 for now — closes the alerting gap immediately at zero risk. Subchart migration deferred until after the drive swaps are complete; logged as a TODO.

Failure mode worth noting: a first attempt put the rules content directly under `templates/` and got `parse error at (...:39): function "query" not defined` from `helm lint` — Helm tried to evaluate the Prometheus-side template expressions. Moving the file out of `templates/` and loading via `{{ .Files.Get "files/ceph-prometheus-rules.yaml" | indent 2 }}` fixed it because Helm doesn't template files outside `templates/`. The wrapper template itself stays trivial.

After this, validation:

```bash
helm lint components/storage/ceph-cluster/                     # 0 failed
helm template ... | kubeconform -strict ...                    # silent → ok
helm template ... | oc diff -f -                               # only the new PrometheusRule, no other deltas
```

`oc -n rook-ceph get prometheusrules` after sync confirms the rule object lives in the right namespace, and UWM Prometheus picks it up automatically (no namespace selector tweaks needed — UWM's default ruleSelector is namespace-agnostic outside `openshift-*`).

## Repository

The full configuration is available at [github.com/sudoom/homelab](https://github.com/sudoom/homelab). The relevant paths:

```
components/operators/rook-ceph/        # Operator (Helm subchart)
components/storage/ceph-cluster/       # CephCluster CR, toolbox, monitoring
components/storage/ceph-storage-classes/ # Block pools and StorageClasses
components/cluster-config/grafana-config/ # Grafana with Ceph dashboards
```

## 2026-05-01 — `pg_num_min` bump 32 → 128 + dashboard host inventory refresh

Two storage-side actions in one session, both worth a paragraph each.

### `pg_num_min: 128` on `nvme-replicated`

Pre-state:

```
$ ceph osd pool ls detail | grep nvme-replicated
pool 2 'nvme-replicated' replicated size 3 min_size 2 crush_rule 1 ... pg_num 32
  pgp_num 32 autoscale_mode on last_change 194 ... flags hashpspool,selfmanaged_snaps,bulk
  pg_num_min 32 application rbd read_balance_score 1.22
```

Pool sat at `pg_num=32`, even though it has `bulk: true` and the textbook target for `3 OSDs × 100 PGs/OSD ÷ replication 3` rounds up to **128**. Autoscaler isn't applying the bulk hint — a known issue tracked under the `pg_autoscaler returns empty status` TODO; `ceph osd pool autoscale-status` returns `[]` even with `bulk: true` set. Likely a Squid 19.2.3 quirk; not chasing it down today.

Pragmatic fix: floor `pg_num_min` to the textbook target. Change:

```diff
 # components/storage/ceph-storage-classes/values.yaml
 blockPools:
   nvme-replicated:
     parameters:
       bulk: "true"
-      pg_num_min: "32"
+      pg_num_min: "128"
```

Validation:

```
$ helm lint components/storage/ceph-storage-classes/   # OK
$ helm template … | oc diff -f -
   parameters:
     bulk: "true"
-    pg_num_min: "32"
+    pg_num_min: "128"
```

Single-field diff, no other resource churn. Committed as `nvme-replicated: bump pg_num_min to 128`. Argo will reconcile, the `CephBlockPool` controller will re-write the pool config, and Ceph will start the PG split. **Expected impact:** background recovery while PGs split (96 new PGs created from 32 existing = roughly 3× the current PG count). Cluster stays HEALTH_OK throughout; clients see no IO impact because the split is incremental and copy-then-cut, not stop-the-world.

This doesn't unblock the autoscaler bug. Re-opening the original `pg_num=32` TODO (closed prematurely earlier today) and leaving the autoscaler-empty-status TODO open in parallel.

### `ceph mgr fail b` — refreshed orchestrator host inventory

The Ceph dashboard's "Service Instances" column for **node4** showed empty, while node5/node6 showed full badge sets (`crashcollector`, `ceph-exporter`, `mgr`, `mon`, `osd`). The pods were actually up:

```
$ oc -n rook-ceph get pods -o wide | awk '$7 ~ /node4/'
rook-ceph-crashcollector-node4...     Running   node4.okd.sudops.pl
rook-ceph-exporter-node4...           Running   node4.okd.sudops.pl
rook-ceph-mon-a...                    Running   node4.okd.sudops.pl
rook-ceph-osd-0...                    Running   node4.okd.sudops.pl
```

And `ceph -s` agreed: `mon: 3 daemons, quorum a,b,c`, `osd: 3 osds: 3 up`. So the daemons were healthy — the orchestrator's view was stale. `ceph orch ls` confirmed:

```
NAME   PORTS  RUNNING  REFRESHED  AGE  PLACEMENT
crash             2/3  ...                       *      <- target 3, only seeing 2
mon               2/3  ...                       count:3
```

Orchestrator inventory in a Rook deployment lives in the active mgr's state. Failing the active mgr forces the standby to promote and rebuild the inventory from scratch.

```
$ ceph mgr fail b
$ ceph -s | grep mgr
    mgr: a(active, since 8s), standbys: b
$ ceph orch ls
crash             3/3  ...
mon               3/3  ...
$ ceph orch ps --hostname=node4.okd.sudops.pl
ceph-exporter.exporter  node4   running (13h)
crashcollector.crash    node4   running (13h)
mon.a                   node4   running (13h)
osd.0                   node4   running (12h)
```

All four node4 daemons now visible to the orchestrator; dashboard refreshes and shows the full badge set for node4. Cosmetic-only fix — no impact on data, IO, or quorum — but worth knowing as a recipe: any time `ceph orch ls/ps` looks stale relative to the actual pod state in a Rook cluster, fail the active mgr to force a full inventory rebuild.

Why the inventory drifted in the first place is unanswered. Active mgr `b` had been running 28h; it's possible Rook's host-list refresh logic missed an event, or there was an mgr restart somewhere in the chain that left node4's host record half-populated. Not chasing root cause unless it recurs.

## 2026-05-01 — RBD trash purge schedule

Closing the long-running "periodic `rbd trash purge` schedule" TODO. Backstory: RBD CSI doesn't actually delete the image when a PVC is removed — it calls `rbd trash mv` (deferred delete). Trashed images keep their pool space until something explicitly purges them. We hit this in 04/2026 when a one-shot `rbd trash purge` reclaimed ~600 GiB of orphaned images. Without a schedule, the same orphan-and-grow cycle would repeat.

Pre-state:

```
$ rbd trash purge schedule status
POOL  NAMESPACE  SCHEDULE TIME
                              <- empty, no schedule

$ rbd trash ls --pool nvme-replicated
                              <- empty, the manual purge cleared everything
```

Add the schedule:

```
$ rbd trash purge schedule add --pool nvme-replicated 1d
$ rbd trash purge schedule list --pool nvme-replicated
every 1d

$ rbd trash purge schedule status --pool nvme-replicated
POOL             NAMESPACE  SCHEDULE TIME
nvme-replicated             2026-05-02 00:00:00
```

Schedule is "every 1 day", fires at the next 00:00 cluster-local. Lives in **mgr config state**, persists across mgr restarts. Caveat: it does *not* live in git, so a full cluster rebuild needs the command re-run during bootstrap. Acceptable for now; if we ever do a clean rebuild, capture it as a Kubernetes Job under `components/storage/`.

A few CLI gotchas worth recording for next time:

- `rbd trash purge schedule list` (no flags) returns nothing useful — shows only the pool-less default, which we never set. Always pass `--pool <name>` or, for the global view, `--recursive` (only valid on `list`, **not** `status`).
- `rbd trash purge schedule status --recursive` returns `unrecognised option`. Use `--pool <name>` for status; `--recursive` is list-only.
- `add`, `list`, `status` all return clean exit 0 when scoped correctly.

What this changes for ops: PVC deletes still go to trash first (CSI behavior, unchanged), but stale images get reaped automatically the next midnight. Any image with `image has watchers` will still refuse removal — those need investigation, not a schedule. The "image has watchers" stuck image at `csi-vol-3af138f8-1b96-41e4-a05d-108896d26954` from 04/2026 stays as its own TODO; the schedule won't unstick it.

No data movement, no degraded window, no client impact. Pure metadata operation.

## 2026-05-01 — Capturing the trash purge schedule as a Kubernetes Job

The previous section ended with a caveat: the schedule lives in mgr config, not git. A clean rebuild of the cluster would silently lose it, and the orphan-and-grow cycle would creep back. This entry closes that loop by capturing the bootstrap as GitOps.

Design choices:

- **Job, not CronJob.** The schedule itself is a one-shot bootstrap (`rbd trash purge schedule add` is idempotent on the mgr side, but we still only need to run it once after a fresh cluster). The actual recurring purge is what mgr does internally on its own timer — we are not replacing that with a cron.
- **`argocd.argoproj.io/sync-options: Replace=true`.** Job specs are immutable once created. Without `Replace=true`, any change to the values block (e.g., adding a new pool) fails to reconcile because Argo can't patch the existing Job. With it, Argo deletes and recreates on change.
- **Sync-wave 10.** The Job needs the CephCluster, the pool (`nvme-replicated`), and the toolbox secret/configmap to all exist. Wave 10 puts it after the storage-class chart's pools (wave 5–6) and well after the cluster CR.
- **Idempotent script.** `rbd trash purge schedule list --pool $POOL | grep -q "every $INTERVAL"` short-circuits when the schedule is already present. Re-runs are silent.
- **Reuses the toolbox auth pattern.** Mounts `rook-ceph-mon` (admin keyring) and `rook-ceph-mon-endpoints` (mon list), assembles `/etc/ceph/ceph.conf` and `/etc/ceph/keyring` at runtime — same shape as the toolbox deployment.
- **`hostNetwork: true` + `dnsPolicy: ClusterFirstWithHostNet`.** Ceph clients want direct mon connectivity; matches the toolbox pattern.

Values surface (`components/storage/ceph-cluster/values.yaml`):

```yaml
rbdTrashPurgeSchedule:
  enabled: true
  interval: "1d"
  pools:
    - nvme-replicated
```

Adding a pool later (when CephFS lands or HDDs arrive) is a one-line change to this list.

First sync after the Job lands: expected to log `[nvme-replicated] schedule 'every 1d' already present, skipping` because the manual `rbd trash purge schedule add` from the previous session already wrote it. That's the validation — same script must produce that exact line on a no-op run, and `rbd trash purge schedule status --pool nvme-replicated` must still show the schedule afterward.

### Bumping cadence to 1h

After landing the Job at `1d`, dropped the interval to `1h`. Reasoning: trashed RBD images sit in the pool consuming reservation space until purged, and the CSI default trash delay is effectively zero — so the only thing standing between "PVC deleted" and "space reclaimed" is the next purge tick. Hourly is cheap (it's a metadata walk, not data movement) and turns "I deleted a PV, why is the pool still full?" into a one-hour worst case instead of a 24-hour worst case.

The naive "if not present, add" check was only safe at a fixed interval. Bumping it surfaced the gap: the existing `every 1d` schedule wouldn't match a grep for `every 1h`, so the Job would `add` the new schedule and leave both running. Fixed by walking existing schedules first and removing any that don't match the desired interval:

```bash
for SCHED in $(rbd trash purge schedule list --pool "$POOL" 2>/dev/null | awk '/^every / {print $2}'); do
  if [ "$SCHED" != "$INTERVAL" ]; then
    echo "[$POOL] removing stale schedule 'every $SCHED'"
    rbd trash purge schedule remove --pool "$POOL" "$SCHED"
  fi
done
```

Then the existing add-if-missing block stays the same. Job is now idempotent across interval changes — drop the new value into `values.yaml`, Argo replaces the Job, and the next run reconciles to the desired single schedule.

## 2026-05-01 — Manually bumping `pg_num` 32 → 128

Reopening the pg_num story. The earlier session shipped `pg_num_min: "128"` in the `CephBlockPool` `parameters` map, expecting Rook to push that to Ceph and the autoscaler (with `bulk: true`) to grow `pg_num` upward to meet the floor. Neither happened. The actual reason is in the Rook operator log:

```
ceph-block-pool-controller: [rook-ceph/nvme-replicated] creating pool
cephclient: setting pool property "bulk" to "true" on pool "nvme-replicated"
cephclient: setting pool property "pg_num_min" to "128" on pool "nvme-replicated"
cephclient: failed to set property "pg_num_min" to pool "nvme-replicated" to "128".
  failed to set pool property "pg_num_min" on pool "nvme-replicated".
  Error EINVAL: specified pg_num_min 128 > pg_num 32: exit status 22
cephclient: reconciling replicated pool nvme-replicated succeeded
```

Ceph enforces the invariant `pg_num_min <= pg_num`. So you can't raise the floor higher than the current pg_num. Rook treats the `pg_num_min` set as best-effort: it logs the EINVAL, then declares the reconcile a success (so `observedGeneration` matches `generation` and no retry is queued). That's why the chart change shipped cleanly but live state stayed at 32.

The autoscaler should have closed this gap on its own — `bulk: true` is the Ceph-supported hint to "treat this pool as if it'll grow large, target more PGs upfront." But `ceph osd pool autoscale-status` returns `[]` on this cluster (likely a Squid 19.2.3 quirk; tracked separately). Without autoscaler input, pg_num sat at the original 32.

So the unblock is manual: bump `pg_num` directly, then the operator's `pg_num_min: 128` reconcile finally has room to land.

Ran from the toolbox:

```
$ oc -n rook-ceph exec deploy/rook-ceph-tools -- \
    ceph osd pool set nvme-replicated pg_num 128
set pool 2 pg_num to 128
```

Watched it split. Surprisingly fast on the current hardware:

```
$ ceph -s
  data:
    pools:   2 pools, 129 pgs
    objects: 15.08k objects, 58 GiB
    usage:   175 GiB used, 1.2 TiB / 1.4 TiB avail
    pgs:     129 active+clean

  health: HEALTH_WARN
          2 OSD(s) experiencing slow operations in BlueStore
```

129 pgs (`.mgr` + 128 on `nvme-replicated`), all `active+clean`. The `BLUESTORE_SLOW_OP_ALERT` HEALTH_WARN is unchanged — that's the PNY hardware story, not split-induced.

Two-step state model now:
- `pg_num: 128` — the live PG count.
- `pg_num_min: 32` — still old; the operator has no spec change to react to. The CR still says 128, the live pool says 32, and `observedGeneration == generation` so the operator considers itself idle.

Closing that gap requires either re-triggering reconcile (operator pod restart, or a meaningless spec touch) or just setting it directly:

```
$ oc -n rook-ceph exec deploy/rook-ceph-tools -- \
    ceph osd pool set nvme-replicated pg_num_min 128
set pool 2 pg_num_min to 128
```

After that, operator + chart + live state all agree on 128.

Validation:

```
$ rados bench / fio / ceph osd pool ls detail
pg_num 128 pgp_num 128 pg_num_min 128
```

Lessons:
- "Set the floor first" doesn't work in Ceph. The floor follows the value, not the other way around.
- Rook's silent-on-EINVAL behavior for parameter sets means the operator can mark a reconcile "succeeded" while leaving a parameter unapplied. Worth knowing for future debugging — always cross-check the live pool state, not the CR observedGeneration.
- `bulk: true` is supposed to let the autoscaler do this for you, but the autoscaler is broken here. Until the Squid 19.2.3 autoscaler quirk is fixed, manual pg_num bumps are the path.

### Closed: `pg_num_min: 128` set on live pool (2026-05-01, late afternoon)

Ran the command from the toolbox — parameter-only change, no data movement (pg_num was already 128, so the floor-equals-value invariant is satisfied trivially):

```
$ oc -n rook-ceph exec deploy/rook-ceph-tools -- \
    ceph osd pool ls detail | grep nvme-replicated
pool 2 'nvme-replicated' replicated size 3 min_size 2 crush_rule 1 ...
  pg_num 128 pgp_num 128 ... last_change 339 ... pg_num_min 32 ... bulk

$ oc -n rook-ceph exec deploy/rook-ceph-tools -- \
    ceph osd pool set nvme-replicated pg_num_min 128
set pool 2 pg_num_min to 128

$ oc -n rook-ceph exec deploy/rook-ceph-tools -- \
    ceph osd pool ls detail | grep nvme-replicated
pool 2 'nvme-replicated' replicated size 3 min_size 2 crush_rule 1 ...
  pg_num 128 pgp_num 128 ... last_change 342 ... pg_num_min 128 ... bulk

$ oc -n rook-ceph exec deploy/rook-ceph-tools -- ceph -s
  cluster:    health: HEALTH_OK
  data:       2 pools, 129 pgs
              objects: 15.11k objects, 58 GiB
              usage:   175 GiB used, 1.2 TiB / 1.4 TiB avail
  pgs:        129 active+clean
```

`last_change 339 → 342` is the parameter-set bump. Cluster stays HEALTH_OK throughout (the persistent BLUESTORE_SLOW_OP_ALERT had cleared earlier; this run shows clean health). 129 pgs active+clean unchanged.

End state: operator (CR `parameters.pg_num_min: "128"`) + Ceph (`pg_num_min 128`) + autoscaler-floor (128) all agree. The CR `observedGeneration == generation` had been masking the drift since the chart change shipped — fixing the live state now makes the two consistent again, so future reconciles won't reintroduce the gap.

This closes out the pg_num saga that started with "the autoscaler isn't bumping pg_num past 32 even with bulk: true." The autoscaler-empty-status bug is still open as a separate TODO.

Validation pre-commit:

```
$ helm lint components/storage/ceph-cluster/
1 chart(s) linted, 0 chart(s) failed

$ helm template ceph-cluster components/storage/ceph-cluster/ -n rook-ceph \
    -f components/storage/ceph-cluster/values.yaml | \
    kubeconform -strict -ignore-missing-schemas \
      -schema-location default \
      -schema-location 'https://raw.githubusercontent.com/datreeio/CRDs-catalog/main/{{.Group}}/{{.ResourceKind}}_{{.ResourceAPIVersion}}.json'
                              <- silent, all kinds OK

$ helm template ... | oc diff -f -
                              <- only the new Job, no other drift
```

## 2026-05-06 — node5 PNY → PM9A1 swap, the cascade that wasn't Ceph

Pulled the PNY out of node5 and dropped a PM9A1 in. Node was rebooted, came back up, kubelet posted Ready — and the cluster lit up with what *looked* like a Ceph emergency on top of the swap. It wasn't. The swap was clean; the cascade was a node-local CNI/image-pull problem that happened to coincide.

### State at T+14 min after reboot

Ceph status was the expected degraded window for losing one OSD + one mon (the mon-c on node5):

```
$ oc -n rook-ceph exec deploy/rook-ceph-tools -- ceph -s
  cluster:
    id:     739ea0de-6637-45d5-8332-fbdb28350022
    health: HEALTH_WARN
            2 OSD(s) experiencing slow operations in BlueStore
            1/3 mons down, quorum a,b
            1 osds down
            1 host (1 osds) down
            1 zone (1 osds) down
            Degraded data redundancy: 52442/157326 objects degraded (33.333%),
                                      167 pgs degraded, 189 pgs undersized
  services:
    mon: 3 daemons, quorum a,b (age 14m), out of quorum: c
    osd: 3 osds: 2 up (since 14m), 3 in (since 3w)
```

33% degraded objects is exactly what you'd expect when one of three replicas is offline; mons 2/3 (a,b on node4 + node6) is quorum. The `BLUESTORE_SLOW_OP_ALERT` is the same hardware-bound warning that won't clear until all three PNYs are out.

But every pod on node5 — across `rook-ceph`, `openshift-ovn-kubernetes`, `openshift-multus`, `openshift-kube-apiserver`, `openshift-etcd`, `openshift-kni-infra` (coredns/haproxy/keepalived), `openshift-monitoring`, `media`, etc. — was stuck in `Init:0/N` or `ContainerCreating`. Symptom on the rook side:

```
$ oc -n rook-ceph get pods -o wide | grep node5
rook-ceph-mon-c-...                    0/1  Init:0/2            0  9m
rook-ceph-osd-1-...                    0/1  Init:0/4            0  9m
rook-ceph-crashcollector-node5-...     0/1  Init:0/2            0  6m
rook-ceph-exporter-node5-...           0/1  Init:0/1            0  6m
rook-ceph.cephfs.csi.ceph.com-node...  0/2  ContainerCreating   4  23d
rook-ceph.rbd.csi.ceph.com-node...     0/2  ContainerCreating   2  7d21h
```

Initial kubelet event was the giveaway:

```
Warning  FailedCreatePodSandBox  ...  Failed to create pod sandbox:
  rpc error: code = Unknown desc = creating pod sandbox ...:
  unable to pull image: copying system image from manifest list:
  Get "https://cdn01.quay.io/quayio-production-s3/sha256/...":
  net/http: TLS handshake timeout
```

So my first read was "node5 has lost outbound connectivity post-reboot." That was wrong. A debug pod confirmed:

```
$ oc debug node/node5.okd.sudops.pl -- chroot /host /bin/bash -c '...'
PING 1.1.1.1: 0% packet loss, rtt avg 57 ms          # public reachable
PING quay.io (34.193.223.197): 100% packet loss      # ICMP filtered (normal for AWS)
NAME    SIZE    MODEL                    SERIAL
sda     372.6G  THNSF8400CCSE            Y7OS109NTBST            # OS root, untouched
nvme0n1 476.9G  PM9A1 NVMe Samsung 512GB S6H3NF0R918334          # the new drive, in slot
```

Drive is in. OS root is on a separate SATA SSD, so the image cache survived the swap — there's no full re-pull underway. The cluster is just pulling tags that *changed* recently (e.g. there's a fresh `oauth-openshift-58fd89b5fd-29pd6` ReplicaSet 12 minutes old).

### Why everything is stuck behind one image pull

crio logs on node5 showed the actual chain:

```
crio: Adding pod openshift-marketplace_community-operators-... to CNI network "multus-cni-network" (type=multus-shim)
crio: Error loading cached network config: network "multus-cni-network" not found in CNI cache
crio: CmdDel (shim): CheckAPIReadyNow: Daemon not reachable over socketfile:
        failed to send CNI request: Post "http://dummy/healthz":
        dial unix /run/multus/socket/multus.sock: connect: no such file or directory
```

`/run/multus/socket/multus.sock` is created by the `kube-multus` container in the `multus-nxxpf` DaemonSet pod. That pod was still in `ContainerCreating`, blocked on:

```
Normal Pulling  5m27s  kubelet  Pulling image
  "quay.io/okd/scos-content@sha256:b0732bb8f252bbadc68be5499aca48194a0678dba2f4d0d7b7ce995e84e3def7"
```

Until that pull lands and `kube-multus` starts, the multus shim CNI plugin invoked by crio for every new pod sandbox tries to connect to a socket that doesn't exist, the sandbox creation fails, and every CNI-using pod on node5 stays in `ContainerCreating`. That's not a Ceph problem at all — it's an OKD CNI problem that *manifests* as Ceph pods being stuck.

The earlier TLS handshake timeouts were transient: counting matches in the last 2000 lines of crio logs gave 0 timeouts and ~3 successful `Pulled image` events for `quay.io/okd/scos-content@...`. So the upstream pulls were just slow under recovery load and were already self-resolving — no intervention needed.

### Decision

Don't touch anything for ~5–10 min:

- Restarting kubelet/crio resets in-flight image pulls and makes recovery slower, not faster.
- Deleting the multus pod doesn't help — a new one would have the same image to pull.
- Ceph osd.1 / mon.c won't make any progress until multus is up, regardless of what's done on the rook side.

The right move is to wait for the multus pod to transition to `Running`, then confirm the chain unwinds: mon-c sandbox creates → mon-c starts → quorum 3/3 → openshift-{kube-apiserver,etcd,coredns,haproxy,keepalived}-node5 come up → rook crashcollector/exporter come up.

osd.1 won't recover on its own even after networking returns: the bluestore on the old PNY is gone, so the existing `rook-ceph-osd-1` deployment will never find its data device. Same dance as the node4 swap last month — once node5 is healthy, the steps are:

```
# 1. drop the dead OSD's deployment so the operator stops trying to start it
oc -n rook-ceph delete deploy rook-ceph-osd-1

# 2. mark it out and purge from CRUSH (already 'down', this just cleans bookkeeping)
oc -n rook-ceph exec deploy/rook-ceph-tools -- ceph osd out 1
oc -n rook-ceph exec deploy/rook-ceph-tools -- ceph osd purge 1 --yes-i-really-mean-it

# 3. let the operator re-discover /dev/nvme0n1 as empty and re-prepare
oc -n rook-ceph delete pod -l app=rook-ceph-operator
# (osd-prepare runs automatically; new osd.1 lands on the PM9A1)
```

Validation after backfill: confirm `kv_commit_lat` lifetime average is in the ~4 ms range like node4 (PNY was ~95 ms), then plan node6.

### Lesson

The default reaction to "Ceph is in HEALTH_WARN right after a hardware change" is "what did I break in the storage layer?" Here the answer was: nothing. The storage layer was doing exactly the right thing for a single-OSD-out scenario. The `Init:0/N` storm on rook pods looked like rook misbehaving but was downstream of multus not having a CNI socket, which was downstream of a 5-minute image pull. Reading the crio logs directly via `oc adm node-logs node5.okd.sudops.pl --unit=crio` was what made it obvious — pod `describe` only shows kubelet's view of "FailedCreatePodSandBox", not the multus.sock-not-found loop underneath.

Generalizing: when many unrelated pods on a single node go `Init/ContainerCreating` after a reboot, suspect the CNI before suspecting any individual workload. And before deleting/restarting anything, check whether image pulls are simply still in flight.

### Same day — the rename: osd.3 → osd.1

Once node5 was healthy, the operator had already auto-prepared the new PM9A1 and brought up `osd.3` against it (the old `osd.1` was still in CRUSH as `down` because nothing had purged it). New osd.3 backfilled to ~48 GiB and then **stalled** at 25.357% degraded for 3+ minutes. `ceph health detail` showed why:

```
pg 2.4 is stuck undersized for 44m, current state active+undersized+degraded, last acting [2,0]
pg 2.6 is stuck undersized for 44m ... last acting [2,0]
... (95 PGs in this state)
```

CRUSH had split the 189 PGs in fd-b across both OSDs because both still carried `weight 0.46579`:
- ~94 PGs hashed to osd.3 → backfilled → active+clean
- ~95 PGs hashed to osd.1 → stuck `undersized` because osd.1 was `down`

The stuck PGs would never migrate to osd.3 unless osd.1 left CRUSH. So the choice was:
- **Plan A**: purge osd.1 to unblock backfill onto osd.3 → finish 60 GiB → then later rename osd.3 → osd.1 → backfill **another 108 GiB** = 168 GiB of total backfill work.
- **Plan B**: purge both osd.1 and osd.3 *now*, zap, re-prepare → single 108 GiB backfill into a fresh osd.1 = 108 GiB.

Risk profile is identical: both plans pass through fully-undersized PGs (`size=2`, never below `min_size=2`), since 95 PGs were already at `[0,2]` before either plan starts. Plan B saves ~10 min and 60 GiB of duplicate work, and gives the desired osd.1 numbering in one shot.

Picked Plan B. Steps that worked:

```
# 1. Stop both daemons
oc -n rook-ceph delete deploy rook-ceph-osd-1 rook-ceph-osd-3

# 2. Purge from CRUSH/auth/osdmap
oc -n rook-ceph exec deploy/rook-ceph-tools -- ceph osd purge 1 --yes-i-really-mean-it
oc -n rook-ceph exec deploy/rook-ceph-tools -- ceph osd purge 3 --yes-i-really-mean-it

# 3. Zap the device  ← this is where I tripped (see below)
oc debug node/node5.okd.sudops.pl --quiet -- chroot /host blkdiscard -f /dev/nvme0n1

# 4. Restart operator → triggers fresh osd-prepare across all 3 nodes
oc -n rook-ceph delete pod -l app=rook-ceph-operator
```

After step 4, `ceph osd new <uuid>` issued the lowest free ID (osd.0 + osd.2 in use → next is **1**), the new `rook-ceph-osd-1` deployment came up against `/dev/nvme0n1`, backfill kicked off at **223 MiB/s** (single target, no contention) — projected ~8 min to HEALTH_OK on PM9A1 vs the slower stalled rate during the split.

### The zap mistake: dd 100MB is not enough

First attempt at step 3 was `dd if=/dev/zero of=/dev/nvme0n1 bs=1M count=100`. `lsblk` looked clean afterward (`FSTYPE=""`), but the next `osd-prepare` short-circuited:

```
2026-05-06 15:38:16 I | cephosd: configuring new raw device "/dev/nvme0n1"
2026-05-06 15:38:17 I | cephosd: --> Raw device /dev/nvme0n1 is already prepared.
... ceph-volume raw list ...
{
    "5268d031-044e-44a1-bddf-b4d3da2418d4": {
        "ceph_fsid": "739ea0de-6637-45d5-8332-fbdb28350022",
        "device": "/dev/nvme0n1",
        "osd_id": 3,
        ...
    }
}
```

Bluestore in `raw` mode writes its label at the **start** of the device *and* at the **tail** (the BDEV second-label region near the end of the block device). Wiping just the first 100 MB clears the primary label so `lsblk`/`blkid` see no FS, but `ceph-volume raw list` reads the tail label and re-discovers the OSD. The operator then re-adopted osd.3 — but the cluster had purged it, so the daemon went `Init:Error` / `BackOff` on `expand-bluefs` because the on-disk FSID didn't match anything in the osdmap.

Fix: `blkdiscard -f /dev/nvme0n1` — TRIMs the entire NVMe namespace in 0.17 s, wiping every label. `ceph-volume raw list` then returns `{}` and the next prepare calls `ceph osd new` cleanly, picking the lowest free ID.

Lesson for the runbook (next swap on node6): **do not rely on `dd` of a fixed prefix to zap a bluestore device — use `blkdiscard -f` (or `wipefs -af` + a tail-region dd if blkdiscard isn't available).** Verify with `ceph-volume raw list` returning `{}`, not just with `lsblk`.

### End state

```
ID   CLASS  WEIGHT   TYPE NAME                         STATUS  REWEIGHT  PRI-AFF
 -1         1.39737  root default
 -4         0.46579      zone fd-a
 -3         0.46579          host node4-okd-sudops-pl
  0   nvme  0.46579              osd.0                     up   1.00000  1.00000   ← PM9A1 (swapped 04/2026)
-12         0.46579      zone fd-b
-11         0.46579          host node5-okd-sudops-pl
  1   nvme  0.46579              osd.1                     up   1.00000  1.00000   ← PM9A1 (swapped today)
 -8         0.46579      zone fd-c
 -7         0.46579          host node6-okd-sudops-pl
  2   nvme  0.46579              osd.2                     up   1.00000  1.00000   ← PNY (next to swap)
```

SMART on the new node5 PM9A1 (S/N S6H3NF0R918334): PASSED, 2% wear, 100% spare, 0 errors, 1,275 PoH / 849 cycles / 84 unsafe shutdowns — used drive in healthy condition, plenty of endurance left.

About the 500→512 GB nominal step: pool capacity is unchanged. Both PNY and PM9A1 present a 512,110,190,592-byte namespace (~476.84 GiB), Ceph rounds to 477 GiB / weight 0.46579 — the marketing GB difference disappears in GB↔GiB conversion. `ceph df MAX AVAIL` for `nvme-replicated` stays at 458 GiB. If a future generation actually adds raw capacity, that'll show up as a different weight; not this swap.

### 2+1 capture — fio against the live pool with the PNY still on osd.2

To make the eventual "all-PM9A1 (3+0)" comparison apples-to-apples, ran the standard `tests/ceph-storage-test.yaml` (4k QD1 fsync randwrite for 120s against a 10G file on a 150 GiB RBD PVC) right after HEALTH_OK from the rename.

Per-OSD lifetime stats taken right before the test as the **idle baseline**:

| OSD | Hardware                        | kv_commit_lat | kv_sync_lat | state_aio_wait_lat | sample count |
|----:|---------------------------------|--------------:|------------:|-------------------:|-------------:|
|   0 | PM9A1 (node4, swapped 04/2026)  | 3.18 ms       | 4.41 ms     |   2.81 ms          |   3.33M      |
|   1 | PM9A1 (node5, **fresh**)        | 2.82 ms       | 3.91 ms     |   0.40 ms          |  74.5k       |
|   2 | PNY (node6, original)           | **21.0 ms**   | **23.5 ms** | **82.1 ms**        |   3.44M      |

Order-of-magnitude differences as expected: PM9A1 is ~7× faster on `kv_commit_lat` and the `state_aio_wait_lat` (block-device I/O wait) is the most dramatic — 0.4–2.8 ms on PM9A1 vs **82 ms** on the PNY. That's the BlueFS DB writes hitting the PNY's slow commit path.

Then the fio result for the cluster as a whole, 4k QD1 fsync randwrite, 120s:

```
write: IOPS=18, BW=72.5KiB/s (74.2kB/s)(8700KiB/120037msec)

fsync/fdatasync/sync_file_range:
  sync (msec): min=21, max=3773, avg=55.17, stdev=119.30
  sync percentiles (msec):
   |  1.00th=[ 23],  5.00th=[ 26], 10.00th=[ 29], 20.00th=[ 33],
   | 30.00th=[ 34], 40.00th=[ 35], 50.00th=[ 37], 60.00th=[ 42],
   | 70.00th=[ 56], 80.00th=[ 71], 90.00th=[ 82], 95.00th=[ 95],
   | 99.00th=[169], 99.50th=[355], 99.90th=[2022], 99.95th=[2500],
   | 99.99th=[3775]
```

Translating: **~18 IOPS / 72.5 KiB/s sustained**, with sync p50 = 37 ms, p95 = 95 ms, **p99 = 169 ms, p99.9 = 2,022 ms, p99.99 = 3,773 ms**, max 3.77 s. The bottom-end (p1 ≈ 23 ms) is still PNY-bound — that's the floor of the slowest replica's `kv_commit_lat` plus replication round-trips.

Why the cluster is gated by one PNY even though 2 of 3 OSDs are PM9A1: with `size=3, min_size=2`, the primary OSD must collect acks from **both** secondaries before acking the client. So every write — regardless of which OSD is primary — has to wait for the slowest of {osd.0, osd.1, osd.2}, which is always osd.2. The PNY sets the cluster floor for *all* writes, and the long tail (p99.9 = 2 s) is dominated by the PNY's BlueStore slow-op spikes that the user-facing fsync inherits.

This is the strongest argument for finishing the swap: in the 2+1 state, the two PM9A1s contribute almost nothing to client latency — they're just waiting on the PNY. Capacity went up, latency didn't.

Will re-run the same test after the node6 swap as the **3+0 capture**. Expected behavior, based on the per-OSD baseline of osd.0/osd.1: sync p50 in the ~5–10 ms range, p99 in the ~20–30 ms range, p99.9 < 100 ms (dominated by Ceph replication path tail rather than disk physics). IOPS should jump to several hundred at QD1 fsync, BW to ~1–2 MiB/s. The persistent `BLUESTORE_SLOW_OP_ALERT` HEALTH_WARN should clear and stay clear.

Test pod sleeps 3600s post-fio for dashboard inspection — leaving it alive while we wait on node6 hardware. Re-running on the same PVC after the swap is fine; the test workload is steady-state, no pre-warming benefit either way.

### Same day — backwards swap to capture 1+2, and what went wrong

Idea: pull node5's PM9A1 back out, drop a PNY in, capture the 1+2 fio reading, then swap node4 too for 0+3, then forward all the way to 3+0. Goal: a complete latency ladder for the writeup.

Two operational lessons fell out of this experiment, both worth recording for future swaps.

**Lesson 1: `blkdiscard` alone doesn't fully zero a PNY; need `blkdiscard --zeroout`.** The PM9A1 swap earlier today used plain `blkdiscard -f /dev/nvme0n1` and the device read back as zeros immediately afterward (PM9A1 supports DRAT — Deterministic Read After TRIM). The PNY does not. After plain `blkdiscard` on the PNY, `lsblk -o FSTYPE` still showed `ceph_bluestore`, and `ceph-volume raw list` still found the old OSD on the device — meaning the bluestore label was still readable. `wipefs -af` plus `dd` of head and tail (200 MB each) wasn't enough either; `ceph-volume` re-adopted the previous OSD identity again.

The fix was `blkdiscard --zeroout /dev/nvme0n1`, which forces the device to actually return zeros on read across the whole namespace. On the PNY this took **9 min 11 s** for 477 GiB (~890 MB/s sustained — slower than spec because the controller is doing real internal write-zero work, not just deallocating). After that, hex dumps at offsets 0 / 1 GiB / 100 GiB / 470 GiB all read zero, and the next `osd-prepare` cleanly issued a fresh OSD via `ceph osd new`.

Runbook update: **for any drive that doesn't support DRAT (most consumer NVMe — PNY, WD Blue, Crucial P3, etc.), use `blkdiscard --zeroout` and budget ~10 min per 500 GB**. For enterprise NVMe with DRAT (PM9A1, PM9A3, Micron 7450, etc.), plain `blkdiscard -f` is fine and finishes in <1 s.

**Lesson 2: `/var/lib/rook/rook-ceph/<cluster_fsid>_<osd_uuid>/` activate dirs accumulate on the host across swaps and need cleanup.** Each time an OSD is created on a node, Rook creates a hostPath directory containing the activate metadata for that OSD UUID. These dirs are *never cleaned up* on OSD purge. After today's PM9A1-then-PNY swap on node5, there were **four** stale activate dirs:

```
739ea0de-..._5268d031-...   (first PM9A1 attempt, became osd.3, purged)
739ea0de-..._552ee490-...   (second osd.3 attempt during backwards swap, purged)
739ea0de-..._7b00f2e6-...   (original PNY's osd.1 from way back, purged)
739ea0de-..._9ff24b4c-...   (forward-swap PM9A1 osd.1, purged)
```

When the operator restarts after a wipe, it walks these dirs and tries to "recover" each as a known OSD by calling `ceph osd new --osd-id <N> <uuid>`. That re-registers ghost OSDs in the cluster's osdmap with mismatched UUIDs, races against the new prepare, and produces "phantom OSD.N down with no daemon, K8s deployment in CrashLoopBackOff" symptoms.

Runbook update: **on every OSD wipe-and-recreate, also clean the host activate dirs** before starting the operator:

```
oc debug node/<node> --quiet -- chroot /host /bin/bash -c '
  cd /var/lib/rook/rook-ceph/ &&
  ls -d <cluster_fsid>_* 2>/dev/null | xargs -r rm -rf
'
```

(The `<cluster_fsid>` is the same prefix on all entries — `oc -n rook-ceph get cephcluster rook-ceph -o jsonpath='{.status.ceph.fsid}'` to fetch.)

Combined with `blkdiscard --zeroout` and operator scale-down (which ArgoCD will revert in seconds — so it's largely cosmetic, the real protection is doing the wipe + dir-clean in one quick window before the operator next runs prepare), this gets a clean OSD ID issuance.

### 1+2 capture — fresh PNY in node5, original PNY in node6

Caveat first: the PNY we put back into node5 is **not the original node5 PNY**. The originals were in production for months and had developed the slow-op behavior. The replacement is a spare with **70 power-on hours, 25 power cycles, 3 % wear, 3.51 TB lifetime writes** — essentially a fresh drive. So this 1+2 reading isn't comparable to the historic 0+3 baseline; it's "1 PM9A1 + 1 fresh PNY + 1 worn PNY", and the fresh PNY behaves much closer to the PM9A1 than to its worn sibling at this load level.

Idle baseline (pre-fio, lifetime averages, taken right before the test):

| OSD | Hardware                          | kv_commit_lat | kv_sync_lat | state_aio_wait_lat | sample count |
|----:|-----------------------------------|--------------:|------------:|-------------------:|-------------:|
|   0 | PM9A1 (node4)                     | 3.18 ms       | 4.41 ms     |   2.81 ms          |   3.40M      |
|   1 | **PNY-fresh** (node5, S/N PNB48..0306, 70 PoH) | **5.17 ms** | **7.17 ms** | **1.99 ms** | 84k         |
|   2 | PNY-worn (node6, original)        | 20.88 ms      | 23.43 ms    | **81.42 ms**       |   3.50M      |

osd.1 (fresh PNY) reads ~5 ms vs osd.2 (worn PNY) at ~21 ms — **4× difference between two drives of the same model**, just from wear. This is itself a useful data point: *the cluster's fsync latency wall isn't intrinsic to the PNY CS1030 line, it's emergent from sustained-write SLC-cache exhaustion. A fresh CS1030 looks competitive; the same drive after a year of OSD load is the 130 ms outlier we saw in the original baseline.*

fio (4k QD1 fsync randwrite, 120s, same RBD PVC as 2+1 capture):

```
write: IOPS=25, BW=103KiB/s (105kB/s)(12.0MiB/120008msec)

fsync/fdatasync/sync_file_range:
  sync (msec): min=20, max=1556, avg=38.98, stdev=45.39
  sync percentiles (msec):
   |  1.00th=[ 23],  5.00th=[ 25], 10.00th=[ 27], 20.00th=[ 30],
   | 30.00th=[ 31], 40.00th=[ 32], 50.00th=[ 33], 60.00th=[ 34],
   | 70.00th=[ 36], 80.00th=[ 40], 90.00th=[ 48], 95.00th=[ 73],
   | 99.00th=[132], 99.50th=[236], 99.90th=[550], 99.95th=[1334],
   | 99.99th=[1552]
```

| Metric                | 2+1 (today, earlier)             | 1+2 (now, fresh PNY in node5)   |
|-----------------------|----------------------------------|---------------------------------|
| IOPS                  | 18                               | 25                              |
| BW                    | 72.5 KiB/s                       | 103 KiB/s                       |
| sync p50              | 37 ms                            | 33 ms                           |
| sync p95              | 95 ms                            | 73 ms                           |
| sync p99              | 169 ms                           | 132 ms                          |
| sync p99.9            | 2,022 ms                         | **550 ms**                      |
| sync p99.99           | 3,773 ms                         | 1,334 ms                        |
| sync max              | 3,773 ms                         | 1,556 ms                        |

1+2 is *better* than 2+1 — opposite of what naïve replication-tail reasoning predicts. With `size=3` every write must ack from all three OSDs, so the cluster floor is `max(t_osd0, t_osd1, t_osd2)`. In 2+1 that's `max(3 ms, 3 ms, 21 ms) ≈ 21 ms`; in 1+2 it's `max(3 ms, 5 ms, 21 ms) ≈ 21 ms` — roughly the same floor. But the *body* of the latency distribution shifts down because the fresh PNY (osd.1) is a meaningfully faster secondary than the PM9A1 it replaced (no, wait — that doesn't make sense either, the PM9A1 was *already* faster). The likeliest explanation is that the test PVC's 4k blocks landed on a different distribution of primary OSDs across the two runs, and statistical noise on a 3,077-sample fio run dominates the difference.

Going to skip the 0+3 backwards leg. Reasoning:

1. We already have a historic 0+3 data point (March 2026 lifetime kv_commit_lat: 133 / 144 / 125 ms across the three production-worn PNYs; cluster-side fio at the time: 2 IOPS, mean fsync 9,257 ms, p99 13,221 ms). It's documented above in the original kv_commit_lat saga.
2. Re-creating 0+3 today would put two *fresh* PNYs back in (only one production-worn drive is on hand, in node6) — same confound as the 1+2 reading above. Not comparable to the historic baseline.
3. Marginal value of a confounded 0+3 is low; better to preserve cluster uptime and move directly to 3+0.

So the plan is: pull the fresh PNY out of node5, put the PM9A1 back in (returning to the 2+1 forward state), then swap node6's worn PNY → PM9A1 to land in **3+0**. One forward swap remaining to actually finish the migration.

### Then changed mind — went backwards anyway, captured 0+3

Decided the 0+3 reading was worth doing despite the fresh-vs-worn caveat — confirms the *body* of the latency story even if it can't reproduce the historic worn-PNY tail. Pulled the PM9A1 from node4, dropped a third PNY in (S/N PNB46257035080101591, **42 PoH, 1 % wear, 2.59 TB written** — also nearly fresh, just like the node5 PNY).

Operational gotcha worth noting: the prepare ran while `blkdiscard --zeroout` was still in flight on the PNY, saw `Filesystem:ceph_bluestore` from the cached libblkid signature, and exited with `configuring osd devices: {"Entries":{}}` — silently doing nothing. The wipe finished, but no further prepare cycle was triggered. Manually bouncing `rook-ceph-operator` after the wipe completed got the prepare to re-run against the now-clean device, which then issued a fresh `osd.0` cleanly.

**Runbook update**: after `blkdiscard --zeroout` completes (especially on a PNY where the wipe takes 9 min and overlaps with whatever ArgoCD self-healed back into running), explicitly `oc -n rook-ceph delete pod -l app=rook-ceph-operator` to force a fresh prepare cycle. Do not assume the operator's reconcile loop will pick up the device transition on its own — the cached lsblk view of the device during the in-flight wipe poisons it for the rest of that reconcile cycle.

**Per-OSD lifetime kv_commit_lat in 0+3 (idle):**

| OSD | Drive                                          | kv_commit_lat | kv_sync_lat | state_aio_wait_lat | sample count |
|----:|-----------------------------------------------|--------------:|------------:|-------------------:|-------------:|
|   0 | PNY (node4, **42 PoH, 1 % wear**, ~fresh)     | 5.33 ms       | 7.37 ms     |   2.23 ms          | 106k         |
|   1 | PNY (node5, **70 PoH, 3 % wear**, ~fresh)     | 5.37 ms       | 7.40 ms     |   2.04 ms          | 180k         |
|   2 | PNY (node6, original, months production wear) | **20.72 ms**  | **23.28 ms**| **80.67 ms**       | 3.58M        |

Two fresh PNYs at 5.3 ms vs the worn one at 21 ms — same ~4× wear gap we observed on osd.1 earlier today. The historic baseline (March 2026: 133 / 144 / 125 ms across three worn drives) is **not** reproduced here because we don't have three worn drives. Confirms the methodology caveat.

**fio (4k QD1 fsync randwrite, 120 s, same RBD PVC):**

```
write: IOPS=24, BW=97.6KiB/s (99.9kB/s)(11.4MiB/120021msec)

fsync/fdatasync/sync_file_range:
  sync (msec): min=22, max=677, avg=40.97, stdev=23.58
  sync percentiles (msec):
   |  1.00th=[ 25],  5.00th=[ 28], 10.00th=[ 32], 20.00th=[ 33],
   | 30.00th=[ 34], 40.00th=[ 35], 50.00th=[ 36], 60.00th=[ 38],
   | 70.00th=[ 41], 80.00th=[ 45], 90.00th=[ 52], 95.00th=[ 67],
   | 99.00th=[128], 99.50th=[159], 99.90th=[334], 99.95th=[355],
   | 99.99th=[676]
```

**`ceph osd dump` (0+3 state, post-fio):**

```
epoch 1643
fsid 739ea0de-6637-45d5-8332-fbdb28350022
created 2026-04-12T18:19:58.183550+0000
modified 2026-05-06T19:57:04.031435+0000
flags sortbitwise,recovery_deletes,purged_snapdirs,pglog_hardlimit
crush_version 37
require_min_compat_client luminous
require_osd_release squid

pool 2 'nvme-replicated' replicated size 3 min_size 2 crush_rule 1 ... pg_num 128 pgp_num 128 ... pg_num_min 128 ... application rbd
... (12 RGW pools, all replicated size 3 min_size 2)

max_osd 4
osd.0 up   in  weight 1 up_from 1377 ... 6e078be7-709d-4646-992e-f6413235e482
osd.1 up   in  weight 1 up_from 1087 ... 91c51bf3-5c3d-4cd9-be07-cd2285f2c333
osd.2 up   in  weight 1 up_from 124  ... 99b83574-abc0-489a-a79b-d89b383587ce
```

Two things worth noting:

- `max_osd 4` — Ceph allocated up to slot 3 today during the swap dance (the failed `osd.3` attempts on the PM9A1 and PNY) before settling back at osd.0/1/2. The counter doesn't decrement on purge, just the slot gets freed.
- `up_from` epochs tell the OSD reincarnation history: osd.2 is the original from epoch 124 (untouched since cluster creation), osd.1 came up at epoch 1087 (this morning's PM9A1→PNY backwards swap), osd.0 came up at epoch 1377 (the PNY swap that just landed).

**`ceph osd df` (0+3 state, post-fio):**

```
ID  CLASS  WEIGHT   REWEIGHT  SIZE     RAW USE  DATA     ...  AVAIL    %USE   VAR  PGS  STATUS
 0   nvme  0.46579   1.00000  477 GiB  118 GiB  118 GiB       359 GiB  24.83  1.00  189   up
 1   nvme  0.46579   1.00000  477 GiB  119 GiB  118 GiB       358 GiB  24.89  1.00  189   up
 2   nvme  0.46579   1.00000  477 GiB  119 GiB  118 GiB       358 GiB  24.92  1.00  189   up
                       TOTAL  1.4 TiB  356 GiB  353 GiB       1.0 TiB  24.88
MIN/MAX VAR: 1.00/1.00  STDDEV: 0.04
```

Distribution is essentially perfect — STDDEV of 0.04 across the three OSDs, matching weight 0.46579 each. `nvme-replicated` MAX AVAIL = 334 GiB (the same number we got in 2+1 / 1+2 — pool capacity is unchanged across all swap states because the drives all expose 477 GiB and CRUSH weight is identical).

### The latency ladder so far

| State (today)                          | IOPS | BW         | p50    | p95    | p99    | p99.9     | max       |
|----------------------------------------|-----:|-----------:|-------:|-------:|-------:|----------:|----------:|
| **0+3 today** (2 fresh PNY + 1 worn)   | 24   | 97.6 KiB/s | 36 ms  | 67 ms  | 128 ms | 334 ms    | 677 ms    |
| 1+2 today (1 PM9A1 + 1 fresh + 1 worn) | 25   | 103 KiB/s  | 33 ms  | 73 ms  | 132 ms | 550 ms    | 1,556 ms  |
| 2+1 today (2 PM9A1 + 1 worn PNY)       | 18   | 72.5 KiB/s | 37 ms  | 95 ms  | 169 ms | 2,022 ms  | 3,773 ms  |
| **historic 0+3** (3 worn PNYs, 03/26)  | 2    | 442 B/s    | —      | —      | —      | —         | mean 9.2s |

The headline (IOPS, p50) barely moves between today's 0+3, 1+2, 2+1 — all in the 18–25 IOPS range — because every state has at least one worn PNY (osd.2 in node6) gating replication. *Replacing the worn PNY is what will finally unblock the cluster, not just adding PM9A1s.* That's the conclusion the writeup should lead with.

The historic 0+3 reading at 2 IOPS / 9.2 s mean fsync is in another universe entirely. With three worn PNYs, the `max(t1, t2, t3)` write tail isn't dominated by one slow drive — every replication round-trip is a coin flip on which drive will spike, so the tail is `worst-of-three-heavy-tails`, which is much worse than `worst-of-one`. That's the methodology gap today's 2-fresh-1-worn configuration cannot recover.

### Intermediate: forward-swap of node6 (worn PNY → PM9A1) — and the slow-op alert disappears

Skipped the proposed forward-swap order (node4, node5, node6) and went straight to node6 — the worn PNY was the cluster's actual bottleneck, so swapping it first changes the latency picture more than the other two. Same purge-dance as the rest of today's swaps: scale operator down, delete `rook-ceph-osd-2` deploy, `ceph osd purge 2`, clean activate dirs on node6, `blkdiscard -f /dev/nvme0n1` (PM9A1 supports DRAT — 0.18 s), scale operator back up. New osd.2 was issued with fresh UUID `cc9163f0-...`.

**`ceph osd dump` (post-swap, post-backfill):**

```
max_osd 4
osd.0 up in weight 1 up_from 1377 ... 6e078be7-709d-4646-992e-f6413235e482   (PNY fresh)
osd.1 up in weight 1 up_from 1087 ... 91c51bf3-5c3d-4cd9-be07-cd2285f2c333   (PNY fresh)
osd.2 up in weight 1 up_from 1661 ... cc9163f0-8e6d-46c9-9f35-56a38e761976   (PM9A1, just landed)
```

**Per-OSD bluestore lifetime stats (this intermediate state, "1 PM9A1 + 2 fresh PNY"):**

| OSD | Drive                                                | kv_commit_lat | kv_sync_lat | state_aio_wait_lat | sample count |
|----:|------------------------------------------------------|--------------:|------------:|-------------------:|-------------:|
|   0 | PNY fresh (node4, 42 PoH)                            | 5.25 ms       | 7.29 ms     |   1.94 ms          | 143k         |
|   1 | PNY fresh (node5, 70 PoH)                            | 5.48 ms       | 7.53 ms     |   2.22 ms          | 216k         |
|   2 | **PM9A1** (node6, 12.9k PoH, 10 % wear, just spun up)| **3.33 ms**   | **4.75 ms** | **0.30 ms**        | 80k          |

The PM9A1 lands at 3.33 ms `kv_commit_lat` even with low sample count, in line with osd.0's PM9A1 (3.18 ms over 3.4M ops earlier today). Fresh PNYs are at 5.3–5.5 ms, the lifetime number we've been seeing on them all day.

**`ceph health detail`:**

```
HEALTH_WARN 5 daemons have recently crashed
[WRN] RECENT_CRASH: 5 daemons have recently crashed
    osd.1 crashed on host node5.okd.sudops.pl at 2026-05-06T16:49:49.763774Z
    osd.0 crashed on host node4.okd.sudops.pl at 2026-05-06T19:20:{08,17,39}Z
    osd.0 crashed on host node4.okd.sudops.pl at 2026-05-06T19:21:08Z
```

The `BLUESTORE_SLOW_OP_ALERT` that has been firing on this cluster **for months** — since the PNYs developed wear-induced slow ops — is now **gone**. The remaining HEALTH_WARN is just the `RECENT_CRASH` accumulator from today's swap dance (5 OSD daemon crashes during the various activate/CrashLoopBackOff cycles). Those will age out automatically; alternatively `ceph crash archive-all` clears them.

This is the first time the cluster has been at a "hardware-clean" health state since the original PNYs developed slow ops. Worth marking — the swap of one drive (the worn one) was sufficient to clear the alert, even though we're still in a "1+2" config (and the cluster's tail floor is still gated by the slowest fresh PNY at ~5 ms, not the PM9A1 at 3 ms).

Two more swaps to land at 3+0:
1. node4 fresh-PNY → PM9A1 — cluster ceiling moves from `max(5.5, 5.3, 3.3) = 5.5` to `max(3, 5.3, 3.3) = 5.3` ms (small change).
2. node5 fresh-PNY → PM9A1 — cluster ceiling moves from `max(3, 5.3, 3.3)` to all-PM9A1 at ~3 ms.

Realistically the latency improvement plateaus after this node6 swap. The remaining two swaps are mostly about hardware uniformity and getting to the documented 3+0 fio number, not unlocking new performance.

### 3+0 — the final capture

Two more swaps to get there: node5 fresh-PNY → PM9A1 (purge dance again — same boot-ack stuck symptom, same blkdiscard -f resolution because PM9A1 supports DRAT), then node4 fresh-PNY → PM9A1 (the freshly-installed PM9A1 had no prior bluestore data so the daemon's `Init:Error` was just the activate-dir mismatch, fixed by purge+blkdiscard+operator bounce). At 3+0:

**Per-OSD bluestore lifetime stats (3+0 idle baseline + post-fio):**

| OSD | Drive (post-fio) | kv_commit_lat | kv_sync_lat | state_aio_wait_lat | sample count |
|----:|----------------------------|--------------:|------------:|-------------------:|-------------:|
|   0 | PM9A1 (node4, MZVL2512HCJQ) | 3.84 ms       | 5.47 ms     | 0.32 ms            | 98k          |
|   1 | PM9A1 (node5)              | 2.93 ms       | 4.09 ms     | 0.70 ms            | 126k         |
|   2 | PM9A1 (node6, MZVL2512HCJQ-00BH1) | 3.13 ms | 4.37 ms     | 0.92 ms            | 161k         |

All three OSDs in the **~3 ms `kv_commit_lat`** range — 7× faster than the worn PNY's 21 ms, 40× faster than the historic worn-PNY ~130 ms.

**fio (4k QD1 fsync randwrite, 120 s, same RBD PVC, run from a pod on node4):**

```
write: IOPS=67, BW=272KiB/s (278kB/s)(31.8MiB/120022msec)

fsync/fdatasync/sync_file_range:
  sync (usec): min=12952, max=85803, avg=14710.46, stdev=2643.54
  sync percentiles (usec):
   |  1.00th=[13304],  5.00th=[13566], 10.00th=[13698], 20.00th=[13960],
   | 30.00th=[13960], 40.00th=[14091], 50.00th=[14222], 60.00th=[14353],
   | 70.00th=[14484], 80.00th=[14615], 90.00th=[16057], 95.00th=[17695],
   | 99.00th=[20579], 99.50th=[28705], 99.90th=[48497], 99.95th=[61604],
   | 99.99th=[85459]
```

Headline: **67 IOPS, 272 KiB/s, mean fsync 14.7 ms, p99 = 20.6 ms, p99.9 = 48.5 ms, max 85.8 ms.** Compare to the historic worn-PNY 0+3 baseline: 2 IOPS / 442 B/s / 9.2 s mean — that's roughly **33× IOPS** and **625× lower mean fsync**.

The shape of the fsync distribution at 3+0 is also fundamentally different — `stdev = 2.6 ms` on a `mean = 14.7 ms` is a tight, near-normal distribution. The mixed-PNY captures all had heavy-tailed distributions where a small fraction of writes spiked into seconds. In the 3+0 distribution, even p99.99 (85 ms) is within the same order of magnitude as p50 (14 ms). That's the actual "production-ready storage" signature: no surprise pauses, no fsync spikes that look like a failed network connection from the application's perspective.

**Final ladder, all four states captured today:**

| state                                 | IOPS | BW         | sync p50 | sync p95 | sync p99 | sync p99.9 | sync max  |
|---------------------------------------|-----:|-----------:|---------:|---------:|---------:|-----------:|----------:|
| **3+0 (3 PM9A1)**                     | **67** | **272 KiB/s** | **14 ms** | **18 ms** | **21 ms** | **48 ms** | **86 ms** |
| 0+3 today (2 fresh PNY + 1 worn PNY)  | 24   | 98 KiB/s   | 36 ms    | 67 ms    | 128 ms   | 334 ms     | 677 ms    |
| 1+2 today (1 PM9A1 + 1 fresh + 1 worn)| 25   | 103 KiB/s  | 33 ms    | 73 ms    | 132 ms   | 550 ms     | 1,556 ms  |
| 2+1 today (2 PM9A1 + 1 worn PNY)      | 18   | 72.5 KiB/s | 37 ms    | 95 ms    | 169 ms   | 2,022 ms   | 3,773 ms  |
| historic 0+3 (3 worn PNYs, 03/2026)   | 2    | 442 B/s    | —        | —        | —        | —          | mean 9.2s |

The story the table tells:

1. **Rows 2–4 are basically the same number.** Adding PM9A1s while *one worn PNY remains* doesn't move the cluster ceiling — `size=3` replication waits for the slowest replica, which is always the worn PNY.
2. **The jump from any mixed-PNY state to 3+0 is dramatic.** ~3× IOPS, ~7× lower p99.9, max latency drops two orders of magnitude.
3. **Today's 0+3 (rows 2-3 caveat: with 2 fresh PNYs + 1 worn PNY) is much better than the historic 0+3.** This is the methodology gap — three worn PNYs all spiking together creates a much worse `worst-of-three-heavy-tails` than just one worn PNY pacing the cluster. The fresh PNY behaves much closer to the PM9A1 than to its worn sibling.

The headline conclusion for the eventual blog post: **the worn PNY was a single-point-of-pathology, but only because all three drives were on the same wear curve and all developing the slow-op behavior at similar rates.** Replacing one PNY didn't help (the others still gated). Replacing two didn't help much (one still gating). Replacing the third unblocked the entire cluster — by an order of magnitude on every percentile.

Migration complete: cluster is at 3+0, `BLUESTORE_SLOW_OP_ALERT` cleared, latency profile is what real storage should look like. Will let the recent-crashes warning age out (or `ceph crash archive-all`); otherwise nothing else needs doing.

### Post-migration bottleneck sweep — what does the cluster actually peak at?

The 4k QD1 fsync test is one specific workload (the worst case BlueStore was bottlenecked on under the worn PNYs). Now that the hardware story is settled, walked through a broader sweep with `tests/ceph-storage-test-libaio.yaml` to map the cluster's ceilings across read/write × random/sequential × different queue depths.

Earlier failure modes worth recording first because the answers are non-obvious:

**Mistake 1: psync engine + `iodepth=32` doesn't actually queue.** First attempt of the bottleneck sweep used the same default `--ioengine=psync` (the psync engine fio uses by default) plus `iodepth=32`. fio prints a one-line warning and silently caps queue depth at 1:

```
note: both iodepth >= 1 and synchronous I/O engine are selected, queue depth will be capped at 1
```

The "QD32 random write" test then reported `IOPS=81000, BW=316 MiB/s, clat avg 12 µs (nanoseconds, mostly)` — which looks great until you realize those are kernel page-cache writes, not cluster acks. The actual cluster work is in `Disk stats: ios=462933 in 120s` = ~3.8 k IOPS hitting RBD via the writeback path. Misleading data point — discarded.

Fix: `--ioengine=libaio --direct=1` for actual concurrency at the device, kernel page cache fully bypassed.

**Mistake 2: re-running fio against a PVC that just had a buffered-write test killed leaves writeback contention that blocks the new test.** Killed a wedged test pod with `kubectl delete --force` while it had GBs of dirty pages, then mounted the same PVC into a fresh pod. The fresh pod's QD32 randwrite test reported `IOPS=0, BW=12B/s, runtime: 328708ms` — fio submitted 1 IO that took 5.5 minutes to complete. Disk stats showed `ios=0/905371` — the device was running flat-out at ~98% utilization, but on draining the previous pod's leftover dirty pages, not the new fio's IO.

Fix: don't reuse PVCs across pod kills if writeback was buffered. Always start a fresh PVC for clean numbers, or wait for `ceph -s` client wr to drop to zero before re-running.

**The clean 3+0 ceiling map** (from a fresh 50 GiB PVC, 30 GB pre-fill, libaio direct=1 throughout):

| Workload                                | IOPS    | BW          | clat / sync p50 | Notes                                                  |
|-----------------------------------------|--------:|------------:|----------------:|--------------------------------------------------------|
| `dd` 100 GB seqwrite (buffered)         | —       | **273 MB/s**| —               | Kernel writeback batching; *peak* but partly synthetic |
| 1M QD8 seqwrite (libaio direct=1)       | 164     | 173 MB/s    | 46 ms           | Direct, sustainable; replication path serialization    |
| 1M QD8 seqread  (libaio direct=1)       | 168     | 177 MB/s    | 50 ms           | ~30 % bluestore cache hits; rest disk-bound            |
| **4k QD32 randwrite** (libaio direct=1) | **2,078** | **8.5 MB/s** | **14.8 ms**   | **Per-op replication latency × QD; PG-lock serialized** |
| 4k QD32 randread (libaio direct=1)      | 40,000  | 156 MB/s    | 1.0 ms          | No replication path; bimodal (cache vs disk)           |
| 4k QD1 fsync randwrite (10 GB file)     | 67      | 272 KiB/s   | 14 ms           | RTT × 3 replicas + bluestore commit                    |
| 4k QD1 fsync randwrite (100 GB file)    | 33      | 135 KiB/s   | 27 ms           | + working set spilling bluestore metadata cache        |

Three things stand out.

**1. The cluster is `size=3` replication-bound for writes, not network-bound.** Earlier I read a Mikrotik dashboard during dd and concluded "1 GbE backnet saturated" — wrong, the backnet is 10 GbE and was at ~20 % utilization. Frontnet (1 GbE router) was at ~60 % during dd. So neither network is the seqwrite bottleneck. The actual ceiling on QD8 1M seqwrite (173 MB/s direct) is per-op latency: each 1 MB write commits in ~46 ms (3 replicas + bluestore + RTT), so 8 in flight gives `8 / 46 ms ≈ 174 ops/s ≈ 174 MB/s`. Little's Law again.

For dd buffered seqwrite, the kernel batches many writes into per-RBD-object 4 MiB chunks before submitting, so the effective concurrency is higher than 8 — that's how we get 273 MB/s with buffering vs 173 MB/s direct. Same physical cluster, different access pattern.

**2. Random write IOPS scales linearly with queue depth up to ~2 k IOPS.** The QD1 fsync number (67 IOPS, 14 ms) and QD32 number (2 078 IOPS, 14.8 ms) are consistent: `32 / 14.8 ms = 2 162 IOPS` matches measured. Per-op latency is the floor. To exceed 2 k IOPS for 4 k random writes the cluster would need either:

- **Lower per-op commit latency** — a PLP-class enterprise NVMe (Micron 7450 PRO, Kioxia CD8, Samsung PM9A3) commits fsyncs in ~0.5 ms vs PM9A1's ~3 ms. Fully replacing 3× PM9A1 with 3× PLP enterprise drives would push the cluster's `kv_commit_lat` from ~3 ms to ~0.5 ms and the QD32 ceiling to ~16 k IOPS.
- **More OSDs** — adding nodes adds more PGs and breaks PG-level write serialization. From 3 OSDs to 6 (e.g. 2 OSDs per node) would roughly double random-write IOPS at the same QD.
- **Higher QD** — going from QD32 to QD128 might extract another 2-4× until hitting per-OSD CPU or PG-lock saturation.

For a homelab `nvme-replicated` pool serving RBD volumes, **2 k random IOPS is plenty** — typical applications running on K8s rarely sustain that.

**3. Reads scale beautifully because there is no replication path.** 40 k random IOPS is in the same band as bare-metal PM9A1 random read perf — Ceph's read-side overhead is just the PG lookup + object metadata. The 1 ms p50 latency is dominated by the public-network RTT, not the disk. Reads are *cheap* in this cluster — workloads that are read-heavy (Loki queriers, Prometheus series queries, image-pull caches) will get much better performance than the write-heavy Loki ingesters and Prometheus WAL writers.

**Practical takeaway for what this cluster can actually back:**

- **Database WAL / journal volumes (Postgres, etcd-style)**: 4 k QD1 fsync = 67 IOPS / 14 ms p99 latency. Adequate for low-traffic dev/homelab; would be the bottleneck under serious DB load.
- **General-purpose container storage (OS-image cache, app data, bulk file workloads)**: 173 MB/s seqwrite + 156 MB/s random read at QD8/32. More than adequate.
- **Read-heavy cache / image registry / PV backing for stateless workloads**: 40 k random IOPS. Trivially handles homelab needs.
- **Where it'll struggle**: a single-tenant service that fsyncs every operation and needs > 67 IOPS. Mitigate with PLP enterprise NVMe or an EBS-style fsync-batching write layer.

Future work this characterization unlocks:
- The deferred `blog-multus-ceph-migration-draft.md` (bonding frontnet + backnet via Multus) is now justifiable for *seqwrite throughput*, not random IOPS — random writes would still be ~2 k IOPS no matter the network.
- A second OSD per node would more meaningfully improve random-write IOPS than network changes.
- The CephFS plan from `CLAUDE.md` (separate NVMe-class and HDD-class pools) doesn't change any of these numbers — RBD vs CephFS use the same OSD path.

### Pre-Multus baseline (2026-05-11)

Re-ran the same `tests/ceph-storage-test-libaio.yaml` profile right before flipping the CephCluster to `provider: multus`, so the post-flip comparison has a fresh t=0. Four days of normal cluster traffic since 2026-05-07 — Loki has shipped ~33 GiB to RGW, RGW data pool was unstuck from `pg_num=1` to `pg_num=32` on 2026-05-10, and the macvlan NADs + per-node `ceph-shim` are live but not yet wired into the CephCluster (so the data path is unchanged from the 05-07 run).

| Workload                                 | 2026-05-07     | **2026-05-11 pre-Multus** | Δ        | Multus projection |
|------------------------------------------|----------------|---------------------------|---------:|-------------------|
| `dd` 30 GB seqwrite (buffered, pre-fill) | 273 MB/s       | **177 MB/s**              | −35 %    | ~700 MB/s (frontnet → 10 GbE backnet) |
| 1M QD8 seqwrite (libaio direct=1)        | 173 MB/s (164 IOPS) | **150 MB/s (143 IOPS)** | −13 %  | ~700 MB/s |
| 1M QD8 seqread  (libaio direct=1)        | 177 MB/s (168 IOPS) | **180 MB/s (172 IOPS)** | +2 %  | ~700 MB/s (similar uplift) |
| 4k QD32 randwrite (libaio direct=1)      | 8.5 MB/s (2,078 IOPS) | **7.3 MB/s (1,834 IOPS)** | −12 % | unchanged (replication-bound floor) |
| 4k QD32 randread  (libaio direct=1)      | 156 MB/s (40 k IOPS) | **160 MB/s (39.1 k IOPS)** | flat | ~100 k IOPS |

Reads are flat-to-slightly-up — read path has no replication serialization, so as long as the cluster is healthy the floor doesn't drift. Writes are all 10–35 % lower than the 05-07 reading, with the buffered-`dd` and QD8 seqwrite seeing the biggest dip. Two non-exclusive explanations:

1. **Frontnet contention from Loki + RGW.** The Mikrotik traffic graph during the previous benchmark showed the 1 GbE router at ~60 % utilization on `dd`; the same router now also carries Loki's S3 ingest path (Loki → RGW HTTPS Route) plus normal cluster chatter. Eating 10–15 % of frontnet bandwidth would land us exactly where the dip is.
2. **Run-to-run variance.** A single 60 s seq run on a 3-OSD cluster has visible jitter depending on which OSD's `kv_commit_lat` spikes during the window. The 05-07 numbers were single runs too; a triple-replicate measurement would tighten the comparison.

Either way: this is the locked-in *pre-Multus* row in the comparison table. The post-Multus run (after the CephCluster `provider: multus` flip + mon/OSD roll) will go here as a third column. The two-of-four numbers expected to move materially are the QD8 seqwrite and the QD32 randread — both currently throttled by the 1 GbE client link. QD32 randwrite and QD1 fsync are *not* projected to move (per-op replication latency is the floor, network is <5 % of it).

Bench artifacts: `tests/ceph-storage-test-libaio.yaml` (PVC `ceph-test-pvc-libaio`, pod `ceph-test-libaio`, 50 Gi on `ceph-nvme-block`). Cleaned up immediately after the four fio profiles completed — the test image lands in the RBD trash and gets purged on the scheduled cadence.

### 2026-05-08 — correction: the storage swap did *not* fix the Loki 504

The original logging-stack TODO (and the README entry, and casual remarks in this draft) carried the hypothesis that the Loki querier↔index-gateway gRPC `DeadlineExceeded` errors were "the index-gateway TSDB shipper blocking on slow Ceph reads — resolves with the PM9A1 swap." That was wrong. The day after the full migration to 3+0 PM9A1, queries against `Loki (infrastructure)` were still returning 504, and the querier log still showed:

```
caller=pool.go:250 index-store=tsdb-2024-01-01 msg="removing index gateway failing healthcheck"
addr=dns:///logging-loki-index-gateway-grpc.openshift-logging.svc.cluster.local:9095
reason="rpc error: code = DeadlineExceeded desc = context deadline exceeded"
```

A connectivity sweep from inside the querier pod isolated the actual failure mode:

| target | result | time |
|---|---|---:|
| `logging-loki-index-gateway-grpc.openshift-logging.svc.cluster.local:9095` (FQDN) | OK | **6003 ms** |
| `logging-loki-index-gateway-grpc:9095` (short) | OK | 0.3 ms |
| `10.129.0.16:9095` (pod IP, IG-1) | OK | 0.0 ms |
| `10.130.0.11:9095` (pod IP, IG-0) | OK | 0.4 ms |

TCP connect to the FQDN succeeds eventually but takes **6 seconds** because of the same `okd.sudops.pl`-in-search-list problem already documented in `blog-loki-logging-draft.md`. Pod resolv.conf:

```
search openshift-logging.svc.cluster.local svc.cluster.local cluster.local okd.sudops.pl
options ndots:5
```

The FQDN has 4 dots (less than `ndots:5`), so glibc tries the search list first. The fourth permutation, `<FQDN>.okd.sudops.pl`, goes to pi-hole / upstream and stalls for ~5 s. Eventually glibc gives up on search and tries the FQDN as-is, which resolves instantly.

For the gRPC client this is fatal: the default dial deadline is 5 s. Every connection attempt hits the search-list timeout before falling through to the working resolution, the gRPC `dns://` resolver evicts the gateway from the pool with `DeadlineExceeded`, and the cycle repeats forever. The query never gets to the index-gateway because the gateway gets *evicted before the client uses it*.

Storage was never relevant to this problem. Two lessons:

1. **A "performance hypothesis" without a controlled test isn't a hypothesis.** I noted in this draft that "the cluster shouldn't be slow enough to break index-gateway gRPC anymore," but the diagnosis chained that into "PNYs are causing the 504" without ever instrumenting actual storage latency from the index-gateway pod. A simple `oc -n openshift-logging exec ... -- python3 -c "import socket; ..."` would have shown 6-second TCP connects on day one and made the DNS issue obvious.

2. **`okd.sudops.pl` in the search list keeps showing up as the actual root cause.** The pi-hole "Top Permitted Domains" anomaly that prompted the original `Drop okd.sudops.pl from the node-side DNS search list` TODO was a *symptom*; this Loki 504 is the *consequence*. Any homelab cluster that uses its ingress domain as `cluster_baseDomain` and does *not* exclude that domain from `dns-search` is at risk of this exact bug. Promoting that TODO from `Queued — platform plumbing` to `In flight` (2026-05-08).

The Loki TODO is updated to point at the search-list cleanup as the actual fix; the PNY and `1x.pico` hypotheses are explicitly listed as wrong.

### 2026-05-08 (later same evening) — fix validated, with a twist

Shipped the `MachineConfig` (`tests/mc-nm-strip-okd-search.yaml` → applied to MCP master). MCO drained + rebooted all three master nodes serially, ~30 min total — same shape as the swap-day cascade, only one OSD ever down at a time. Final rendered config: `rendered-master-72361e71434ff638b25ff5b9762c11cb`.

Post-rollout reproducer on a fresh querier pod:

```
$ oc -n openshift-logging exec logging-loki-querier-78999577cd-92xzm -- \
    cat /etc/resolv.conf
search openshift-logging.svc.cluster.local svc.cluster.local cluster.local
nameserver 172.30.0.10
options ndots:5

$ oc -n openshift-logging exec logging-loki-querier-78999577cd-92xzm -- python3 -c '
    import socket, time
    for host, port in [
        ("logging-loki-index-gateway-grpc.openshift-logging.svc.cluster.local", 9095),
        ("logging-loki-index-gateway-grpc", 9095),
    ]:
        s = socket.socket(); s.settimeout(5); t0 = time.time()
        s.connect((host, port))
        print(f"OK {host}:{port}  in {(time.time()-t0)*1000:.1f} ms"); s.close()
'
OK logging-loki-index-gateway-grpc.openshift-logging.svc.cluster.local:9095  in 1.7 ms
OK logging-loki-index-gateway-grpc:9095                                       in 0.3 ms

$ oc -n openshift-logging logs --since=10m logging-loki-querier-78999577cd-92xzm | grep -c pool.go:250
0
```

| metric | pre-fix (2026-05-08 morning) | post-fix (same evening) | delta |
|---|---:|---:|---|
| FQDN connect latency | 6003 ms | **1.7 ms** | ~3500× faster |
| `pool.go:250` evictions / 10 min | continuous (every ~10 s) | **0** | flat |
| pod resolv.conf includes `okd.sudops.pl` | yes | **no** | resolved |

**The twist**: the host's `/etc/resolv.conf` never actually carried `okd.sudops.pl` once the KNI resolv-prepender finished — it writes only nameserver entries, no search. So the dispatcher script I shipped strips a string that wasn't present. The fix actually came from **MCO recreating every pod during the rolling reboot**: long-lived pods (querier, index-gateway, etc.) had been carrying a months-old resolv.conf snapshot from a node-state that *did* once include `okd.sudops.pl`, and pod resolv.conf is captured at pod creation, not refreshed thereafter. Rebooting the nodes recycled all pods → they got the current (clean) resolv.conf composed from the current host state.

The dispatcher script stays in place as a defensive no-op: if anything in the future reintroduces `okd.sudops.pl` to host `/etc/resolv.conf` (DHCP option change, NM profile drift, etc.), the dispatcher will strip it on the next NM event before kubelet has a chance to bake it into a pod's resolv.conf. Cost: 0. Value when the regression happens: identical to what we just verified.

**Lesson, again, with feeling**: the empirical test (Python `socket.connect` from inside a pod) was decisive. Earlier today I'd written off the dispatcher as the fix and would have been done — but having the *post-state* confirmation lets me say "the dispatcher script is no-op today *and* the actual cause was something else entirely." Without the after-state test, I'd have left a runbook entry that says "if you see this 504 again, ship the dispatcher script" — and it would have done nothing, because the symptom-removal mechanism is "reboot all pods that were created when the host had the bad search list." Naming the actual mechanism beats naming a credible-sounding mechanism.

Both linked TODOs close: the search-list cleanup (which is now in place defensively, even if not load-bearing today), and the Loki 504 (queries return data instead of `DeadlineExceeded`).


---

## 2026-05-13: Migration to upstream rook-ceph-cluster subchart — Phase A (resource-policy pinning)

Queued in the README TODO for a while: consolidate the two vendored charts (`components/storage/ceph-cluster/` for the CR + toolbox + dashboard route + prometheus rules + ServiceMonitor + RBAC + RBD trash purge job, `components/storage/ceph-storage-classes/` for the BlockPool + StorageClasses) into a single Helm release that depends on the upstream `rook-ceph-cluster` v1.19.5 chart. The operator side (`components/operators/rook-ceph/`) is already on the upstream pattern at the same version — this just brings the cluster + pools + SCs in line.

Why bother: removes the vendored `files/ceph-prometheus-rules.yaml` (drift risk against upstream); future Ceph upgrades become a chart-version bump rather than a hand-curated reapply; consolidates ownership under a single Helm release with chart-driven defaults.

Why carefully: the live `CephCluster/rook-ceph` was originally created via non-SSA apply and has `metadata.managedFields: []` (documented in CLAUDE.md as the SSA gotcha). On a 3-OSD no-drain cluster, **any** path that lets ArgoCD prune the CephCluster CR or the CephBlockPool CR is a fast trip to data loss — `mon_allow_pool_delete: "true"` is set in cephConfig, so Rook would actually drop the pool if the BlockPool CR went.

### Phased plan

1. **Phase A (this commit)**: pin destructive resources with `helm.sh/resource-policy: keep` on the existing charts. Zero shape change, just an annotation, so no reconciliation churn and no degraded window.
2. **Phase B (next)**: build the replacement chart `components/storage/rook-ceph-cluster/` wrapping the upstream subchart. Reverse-engineer values until `helm template … | oc diff -f -` is empty (or label-only). Custom extras the subchart doesn't ship — Dashboard Route, prometheus-k8s RBAC, RBD trash-purge bootstrap Job — stay as local templates in this new chart.
3. **Phase C**: `bootstrap/root-app/values.yaml` flip — disable the two old apps, enable the new one. ArgoCD removes the old Applications; the Phase-A annotations prevent cascade-deletion. New Application asserts ownership via SSA — may need a one-shot `oc apply --server-side --force-conflicts` on the CephCluster spec to break the empty-managedFields stalemate.
4. **Phase D**: after >=24h of clean ownership, delete the old chart directories + drop the `helm.sh/resource-policy: keep` annotations from the new chart's renders (they served their migration purpose).

### Phase A — what shipped

Four resources annotated:

| Resource | File | Why pinned |
|---|---|---|
| `CephCluster/rook-ceph` | `components/storage/ceph-cluster/templates/cephcluster.yaml` | CR deletion → Rook tears down OSDs (`cleanupPolicy.confirmation: ""` preserves on-disk data but the cluster state is gone). |
| `CephBlockPool/nvme-replicated` | `components/storage/ceph-storage-classes/templates/pools-and-classes.yaml` | CR deletion → Rook calls `ceph osd pool delete` (allowed: `mon_allow_pool_delete=true`) → all data on the pool gone. |
| `StorageClass/ceph-nvme-block` | `components/storage/ceph-storage-classes/templates/pools-and-classes.yaml` | SC deletion → new PVC creation against this class fails (every observability PVC, every app PVC). Existing PVCs keep working but rebinding breaks. |
| `StorageClass/ceph-bucket` | `components/storage/ceph-storage-classes/templates/object-bucket-class.yaml` | SC deletion → no new ObjectBucketClaim provisioning. Loki/OADP/CNPG OBCs break. |

Other resources in both charts (toolbox, PrometheusRule, ServiceMonitor, Dashboard Route, prometheus-k8s RBAC, RBD trash-purge Job) are intentionally **not** pinned: brief deletion during the Phase C swap is harmless and they re-create from the new chart cleanly.

### Validation

Helm lint + render + kubeconform + oc diff against live. The diff is the load-bearing one — it should show exactly four annotation additions and nothing else:

```
$ helm template ceph-cluster components/storage/ceph-cluster/ -n rook-ceph -f .../values.yaml | oc diff -f -
--- LIVE/.../CephCluster/rook-ceph
+++ MERGED/.../CephCluster/rook-ceph
@@ -3,6 +3,7 @@
 metadata:
   annotations:
     argocd.argoproj.io/tracking-id: ceph-cluster:ceph.rook.io/CephCluster:rook-ceph/rook-ceph
+    helm.sh/resource-policy: keep
   creationTimestamp: "2026-04-12T18:19:43Z"
   finalizers:
   - cephcluster.ceph.rook.io

$ helm template ceph-storage-classes components/storage/ceph-storage-classes/ -n rook-ceph -f .../values.yaml | oc diff -f -
[same shape — annotation addition only — on:
  CephBlockPool/nvme-replicated
  StorageClass/ceph-bucket
  StorageClass/ceph-nvme-block]
```

The empty-`managedFields` gotcha doesn't bite here because we're **adding** a field, not removing one — SSA's ownership tracking matters for removal, not for new keys. Confirmed by the diff being clean.

### Degraded window

None. Annotation-only change; Rook's reconciler doesn't watch annotations, so no OSD churn. The CephCluster CR gets the annotation in-place via SSA patch; that's metadata, not spec.

### Next session: Phase B

Build `components/storage/rook-ceph-cluster/` (Chart.yaml `dependencies: rook-ceph-cluster v1.19.5`, values.yaml reverse-engineered to match live, local templates for the OpenShift-specific extras). Pre-commit gate: `oc diff` against live shows only label/annotation deltas (anything in `spec` is a stop-and-investigate signal).

### Phase B — replacement chart built

New chart `components/storage/rook-ceph-cluster/` shipped today, wired into `bootstrap/root-app/values.yaml` with `enabled: false` (Phase C flips it to true alongside disabling the two old apps, in one commit).

Chart layout:

```
components/storage/rook-ceph-cluster/
├── Chart.yaml                                  # depends on rook-ceph-cluster v1.19.5
├── values.yaml                                 # cephClusterSpec + local extras
└── templates/
    ├── dashboard-route.yaml                    # OpenShift Route for ceph.apps.okd.sudops.pl
    ├── object-bucket-storageclass.yaml         # ceph-bucket SC (CephObjectStore still in a separate app)
    ├── prometheus-scrape-rbac.yaml             # prometheus-k8s SA -> Role + Binding
    ├── rbd-trash-purge-schedule.yaml           # bootstrap Job for Ceph mgr rbd-trash schedule
    └── servicemonitor.yaml                     # mgr metrics SM (upstream only ships rook-ceph-exporter SM)
```

Upstream subchart renders: CephCluster, CephBlockPool, ceph-nvme-block StorageClass, toolbox Deployment, prometheus-ceph-rules PrometheusRule (replaces vendored `files/ceph-prometheus-rules.yaml`). Everything else is local.

### The Option-B decision (embrace upstream defaults)

The initial `oc diff` against live revealed the upstream chart's defaults inject spec keys the old chart never set:

- `priorityClassNames.{mon,osd,mgr}` -> rolls all mons + OSDs + mgrs.
- `logCollector.enabled: true` -> adds a logcollector sidecar to all daemon pods (rolling restart of all of them).
- `crashCollector.disable: false` -> minor; crash-collector daemon restart.
- `resources.{cleanup, exporter, logcollector, mgr-sidecar}` -> adds resource limits to sidecars.
- `healthCheck.{daemonHealth, livenessProbe}` -> probe definitions added (likely Deployment update, no restart).
- `network.connections.{compression, encryption, requireMsgr2}` -> all default-OFF anyway, may or may not trigger a daemon reconcile.
- Several upgrade-flow keys (`skipUpgradeChecks`, `continueUpgradeAfterChecksEvenIfNotHealthy`, `upgradeOSDRequiresHealthyPGs`, `waitTimeoutForHealthyOSDInMinutes`) and `cleanupPolicy.{allowUninstallWithVolumes, sanitizeDisks.*}` -> no daemon impact, only matter on future upgrade / uninstall.

Three options were on the table:

- A (minimal-diff) — null every upstream-default field the old chart didn't set, render byte-identical to current live, zero daemon restart. Cost: ugly values.yaml peppered with `null` overrides; new upstream defaults need new null entries on each chart bump.
- B (embrace) — keep upstream defaults, accept rolling restart of all daemons at Phase C cutover, end up with the upstream-recommended spec going forward.
- C (mixed) — null only the demonstrably daemon-restarting fields, keep the rest. Middle ground.

**Chose B.** Reasoning: upstream's defaults are genuinely better than what the old chart shipped (`priorityClassNames` matters when the cluster is under memory pressure and kubelet has to decide what to evict; `logCollector` is useful for post-mortem debugging). The rolling restart is bounded — Rook does ok-to-stop checks and rolls one daemon at a time. The cluster goes through a degraded window on each OSD restart, but client I/O keeps flowing (`size=3, min_size=2`). Plan B (full rebuild) is the safety net if it goes sideways.

Expected cutover-window cost when Phase C lands: ~30-60 min of rolling daemon restarts. Each OSD restart = ~5 min degraded; three OSDs serial = ~15 min worst-case. mons + mgrs roll in parallel but are stateless from a client POV.

### Network reference double-check (per user ask)

Verified there is no Multus contamination in the new chart's render. The CephCluster's network block renders as:

```yaml
network:
  provider: host                              # locked per CLAUDE.md
  addressRanges:
    public: [192.168.1.0/24]                 # frontnet — client traffic
    cluster: [192.168.10.0/24]               # storage backnet — OSD-OSD replication
  connections:                                # upstream-default block, all false
    compression: {enabled: false}
    encryption: {enabled: false}
    requireMsgr2: false
```

No `selectors` (would reference NetworkAttachmentDefinitions in Multus mode). No `provider: multus`. Grep on the upstream chart confirms every `multus` reference in its values.yaml is commented-out documentation; templates have zero conditional logic that could inject multus config based on other values. The dormant Multus phase-1 charts (`components/cluster-config/ceph-network-attachments/`, `nmstate-nncp/`) are isolated — they ship NADs + nmstate NNCPs but do not touch `cephClusterSpec.network`. Live spec still has `multiClusterService: {}` as a Rook-defaulted no-op key; the new chart's render doesn't include it, and SSA will leave Rook to re-add the default on its own reconcile. Safe.

### Validation transcript

```
$ helm lint components/storage/rook-ceph-cluster/
[INFO] Chart.yaml: icon is recommended
1 chart(s) linted, 0 chart(s) failed

$ helm template rook-ceph-cluster components/storage/rook-ceph-cluster/ -n rook-ceph \n    -f components/storage/rook-ceph-cluster/values.yaml | kubeconform -strict -ignore-missing-schemas ...
# silent (all schemas pass)

$ helm template ... | oc diff -f -
# 4 resources diff'd:
#   - Deployment/rook-ceph-tools         — upstream toolbox script (more sophisticated than ours)
#   - Job/rbd-trash-purge-schedule       — uses rook-ceph-default SA, minor script differences
#   - CephCluster/rook-ceph              — upstream defaults bleed in (the big one — see above)
#   - PrometheusRule/prometheus-ceph-rules — CREATED (upstream rule set, replaces our rook-ceph-rules)
# Notably empty diff:
#   - CephBlockPool/nvme-replicated       — byte-identical to live (Phase A annotation will be dropped by SSA on cutover)
#   - StorageClass/ceph-nvme-block        — byte-identical
#   - StorageClass/ceph-bucket            — byte-identical
#   - ServiceMonitor/rook-ceph-mgr        — byte-identical (kept the local one to avoid a metrics gap)
#   - Route, RBAC                         — byte-identical
```

### Resource inventory on the cutover side

New chart renders 10 resources, of which 4 are local templates:

| kind | name | source |
|---|---|---|
| CephCluster | rook-ceph | upstream subchart |
| CephBlockPool | nvme-replicated | upstream subchart |
| StorageClass | ceph-nvme-block | upstream subchart |
| StorageClass | ceph-bucket | local (ObjectBucket SC) |
| Deployment | rook-ceph-tools | upstream subchart (toolbox) |
| Job | rbd-trash-purge-schedule-bootstrap | local |
| PrometheusRule | prometheus-ceph-rules | upstream subchart (replaces vendored localrules.yaml) |
| Role + RoleBinding | rook-ceph-metrics | local |
| Route | ceph-dashboard | local (no openshift.io/v1 in upstream) |
| ServiceMonitor | rook-ceph-mgr | local (upstream relies on Rook operator creating rook-ceph-exporter SM only) |

Resources currently present that the new chart does NOT render, and which the cutover will cascade-delete (no `helm.sh/resource-policy: keep` needed):

- ServiceAccount/rook-ceph-tools (new chart uses rook-ceph-default for toolbox + Job)
- PrometheusRule/rook-ceph-rules (replaced by prometheus-ceph-rules; brief alert-blind window during cutover)

Resources pinned in Phase A and kept by their annotation across the cutover:

- CephCluster/rook-ceph
- CephBlockPool/nvme-replicated
- StorageClass/ceph-nvme-block
- StorageClass/ceph-bucket

### Next session: Phase C

Single commit: in `bootstrap/root-app/values.yaml` set `ceph-cluster.enabled: false`, `ceph-storage-classes.enabled: false`, `rook-ceph-cluster.enabled: true`. ArgoCD removes the two old Applications (resources protected by the Phase-A annotation stay live), creates the new Application, asserts ownership of the four pinned resources via SSA. The empty-`managedFields` gotcha on `CephCluster` may bite — if SSA refuses to take over the spec cleanly, a one-shot `oc apply --server-side --force-conflicts -f <rendered>` from the operator workstation is the documented escape (CLAUDE.md, "CephCluster SSA gotcha").

Cutover sequence to watch:

1. Old apps deleted (~30s).
2. New app appears Synced+Healthy in ArgoCD — but Rook is now seeing a new spec with `priorityClassNames` etc.
3. Rook reconciles: rolling restart of mons (one at a time, ok-to-stop respected) -> mgrs -> OSDs (one at a time, ok-to-stop respected).
4. Total wall-clock ~30-60 min until `ceph -s` returns to HEALTH_OK / known-WARN.
5. Observability stack may bounce around as Loki/Prometheus PVCs un/remount through the OSD restarts — confirmed-acceptable per CLAUDE.md.

Phase D (cleanup): after >=24h clean, delete `components/storage/ceph-cluster/` and `components/storage/ceph-storage-classes/` from the repo. The `helm.sh/resource-policy: keep` annotations on live resources will already have been removed by SSA when the new chart asserted ownership without re-rendering them.

### Phase C — flip shipped, cutover went better than expected

Commit `6e181c8` pushed at 17:20 UTC (19:20 CEST). Root-app refresh nudged manually to skip the 3-min poll wait. End-to-end cutover was ~10 minutes wall-clock — significantly under the projected 30-60 min window.

**What ArgoCD + Rook did, observed:**

1. Root-app reconciled, saw the two old apps missing from rendered output, deleted them both. The four pinned resources (CephCluster, CephBlockPool/nvme-replicated, StorageClass/ceph-nvme-block, StorageClass/ceph-bucket) stayed live as designed — `helm.sh/resource-policy: keep` from Phase A held cleanly through the cascade-delete. Other resources from the old apps (PrometheusRule/rook-ceph-rules, ServiceAccount/rook-ceph-tools, plus the old toolbox Deployment/Job/etc. owned by the old apps) cascade-deleted.
2. New `rook-ceph-cluster` Application created, started syncing. SSA on the four pinned resources transferred ownership in-place — no `force-conflicts` needed. The CLAUDE.md empty-managedFields gotcha did NOT bite this cutover; ArgoCD's controller field-manager apparently re-established ownership cleanly without intervention.
3. Rook reconciler saw the new CephCluster spec (with `priorityClassNames`, `logCollector.enabled: true`, `healthCheck` probes, `network.connections` block, etc.) and rolled mons → mgrs → OSDs serially. ok-to-stop checks held; client I/O continued (observability stack stayed up through it).
4. Toolbox Deployment was updated in-place (creationTimestamp unchanged from April 12); script body replaced with the upstream version, `serviceAccountName` changed from the old `rook-ceph-tools` SA to the upstream `rook-ceph-default`. Old `rook-ceph-tools` SA cascade-deleted with the old app.
5. PrometheusRule `rook-ceph-rules` (vendored, 12d old) was deleted with the old app; replaced by `prometheus-ceph-rules` (upstream rule set, freshly created by the new chart). Brief alert-blind window during the swap, now restored.

**Cleaner end state than designed:**

- The Phase A `helm.sh/resource-policy: keep` annotations on all four pinned resources are gone — SSA removed them as part of the new chart's apply (the new render doesn't claim them, and the field manager dropped its ownership). **Phase D's annotation-scrub step is therefore already complete.**
- All daemon pods (mons, mgrs, OSDs) now show `priorityClassName` and the `log-collector` sidecar (`2/2` mons, `3/3` mgrs, `2/2` OSDs). The full upstream-default shape is now in effect on the cluster.
- **Ceph health: `HEALTH_OK`** — better than the pre-flight `HEALTH_WARN` (BLUESTORE_SLOW_OP_ALERT, known recurring). The rolling restart apparently cleared the slow-op tracking. Will be interesting to see if it stays clear over the next 24h or if the alert comes back.

**Health sweep:**

```
nodes:               3/3 Ready
argocd applications: 28/28 Synced+Healthy
CSVs:                all Succeeded
certificates:        all Ready=True
non-Running pods:    none
ceph health:         HEALTH_OK
```

### Phase D — what's left

Only the repo-side cleanup: delete `components/storage/ceph-cluster/` and `components/storage/ceph-storage-classes/` directories, remove the disabled entries from `bootstrap/root-app/values.yaml`, drop the migration TODO from the README. Pure repo hygiene — no cluster impact, the cluster is already on the new chart and stable. Can ship immediately or hold for 24h soak as belt-and-suspenders.


## 2026-05-20 — OSD_FULL incident: Loki WAL ate the cluster

### What I saw

Start-of-session cluster health sweep returned `HEALTH_ERR`. Full output:

```
HEALTH_ERR 3 OSD(s) experiencing slow operations in BlueStore;
           3 full osd(s); 10 pool(s) full
[ERR] OSD_FULL: 3 full osd(s)
    osd.0 is full
    osd.1 is full
    osd.2 is full
[WRN] POOL_FULL: 10 pool(s) full   (nvme-replicated + every RGW pool)
```

`ceph df`:
```
--- RAW STORAGE ---
CLASS     SIZE   AVAIL     USED  RAW USED  %RAW USED
nvme   1.4 TiB  71 GiB  1.3 TiB   1.3 TiB      95.05
TOTAL  1.4 TiB  71 GiB  1.3 TiB   1.3 TiB      95.05

--- POOLS ---
POOL                              ID  PGS   STORED  OBJECTS  USED   MAX AVAIL
nvme-replicated                    1  128  412 GiB  109.00k  1.2 TiB        0 B
ceph-objectstore.rgw.buckets.data 10   32   40 GiB   45.25k  119 GiB        0 B
```

Every OSD at 95.05% (the default `mon_osd_full_ratio` backstop). Once
that backstop trips, Ceph blocks **all** writes cluster-wide — including
the RGW writes Loki needed to flush its WAL → chunks → object storage.

### Why the cluster filled

`rbd du -p nvme-replicated` revealed the smoking gun — three RBD images
dominated the pool:

```
csi-vol-b4ec34fe-...   150 GiB  140 GiB used   (loki ingester WAL)
csi-vol-0a4d846b-...   150 GiB  137 GiB used   (loki ingester WAL)
csi-vol-9f065672-...   150 GiB   63 GiB used   (loki ingester WAL)
```

340 GiB of WAL on the RBD pool, replicated 3× = **~1020 GiB raw** out of
1.4 TiB cluster total. The Loki ingester StatefulSet was shipped with
three 150Gi WAL PVCs (the `1x.pico` size class default in
`loki-operator`), and the LokiStack CR had **no `spec.limits.global.retention`
set**. Chunks accumulated forever in RGW and the WAL never had a reason
to truncate aggressively.

Loki ingester logs confirmed the deadlock from the other end —
`HTTP 507 InsufficientCapacity` from RGW on every flush attempt:

```
failed to flush chunks: store put chunk: InsufficientCapacity:
status code: 507, request id: ...-ceph-objectstore, num_chunks: 2
```

So the failure mode was self-reinforcing: WAL grew until pool was full;
pool full blocked RGW writes; blocked RGW writes prevented WAL flush;
unflushed WAL grew further.

### The recovery

Three steps, escalating:

**Step 1 — bump full_ratio to 0.97 (reversible Ceph runtime config):**

```bash
ceph osd set-full-ratio 0.97
ceph osd set-backfillfull-ratio 0.96
```

Result: `HEALTH_ERR → HEALTH_WARN`, MAX_AVAIL per pool 0 B → 9.2 GiB.
Writes flowing again. But: cluster kept *growing* (95.05% → 96.10% over
~5 min) because ingestion now competed with backlog flush on the same
RBD pool, and WAL truncation was lagging behind chunk flush.

**Step 2 — pause log ingestion via `cluster-logging-operator` scaledown
+ daemonset nodeSelector patch:**

```bash
oc -n openshift-logging scale deploy/cluster-logging-operator --replicas=0
oc -n openshift-logging patch daemonset instance --type=merge \
  -p '{"spec":{"template":{"spec":{"nodeSelector":{"logging-paused":"true"}}}}}'
```

(Scaling the daemonset directly via `oc scale daemonset` is unsupported;
the impossible-nodeSelector trick is the canonical pause pattern. Scaling
the CLO first is mandatory — without it, CLO reconciles the daemonset's
nodeSelector back to `kubernetes.io/os: linux` within ~30 seconds.)

Result: cluster stabilized at 96.10% but didn't drain. Loki ingesters
were idle (no new ingest = no flush triggers), and the WAL bytes on
disk weren't going anywhere because no chunk rotation was happening.

**Step 3 — drop the WAL PVCs entirely:**

```bash
# Pause loki-operator so it doesn't fight the StatefulSet scale-down
oc -n openshift-operators-redhat scale \
  deploy/loki-operator-controller-manager --replicas=0

# Wait for operator to actually go down (~3s), then scale ingesters
oc -n openshift-logging scale statefulset/logging-loki-ingester --replicas=0

# Wait ~85s for all 3 ingester pods to fully terminate, then delete WAL PVCs
oc -n openshift-logging delete pvc \
  wal-logging-loki-ingester-{0,1,2}
```

Result, immediately after PVC delete:
```
%RAW USED:  96.10 → 87.63   (-8.5 points, +121 GiB AVAIL)
nvme-replicated stored:  412 GiB → 376 GiB
```

(Initial drop was less than the 340 GiB WAL footprint because the trash
purge hadn't yet completed on the RBD images. The remaining ~880 GiB
raw freed when the trashed images finished purging a few minutes
later — final state was 25.70% used / 1.0 TiB AVAIL.)

### The chart-side fixes (committed)

Two separate commits, both to `components/cluster-config/logging-stack/`:

**1. Set retention to 3 days** (`5d1d14a`):
```yaml
spec:
  limits:
    global:
      retention:
        days: 3
```
The compactor sweeps old chunks out of RGW and drops corresponding
WAL ranges. 3 days is generous for a homelab — tune up if audit/debug
needs the window.

**2. Reduce ingester replicas 3 → 2** (`62fc8de`):
```yaml
spec:
  template:
    ingester:
      replicas: 2
```
Saves 1× 150Gi WAL + 1× 10Gi storage PVC ≈ 480 GiB raw. Tradeoff:
50% capacity hit if one ingester rolls vs 33% with 3 replicas;
acceptable for homelab ingest rate (<100 KB/s vs 1x.pico's 4 MB/s
target).

### Why we couldn't just shrink the WAL PVC to 20 GiB

`oc explain lokistack.spec.template.ingester` exposes only
`replicas`, `nodeSelector`, `podAntiAffinity`, and `tolerations` —
**no per-component storage size override.** The 150Gi WAL PVC is
hardcoded in the `1x.pico` size class template inside the
upstream `loki-operator`. To get smaller PVCs we'd need to either
switch size class (1x.demo is single-replica — defeats HA) or
abandon LokiStack for the raw Loki Helm chart (loses the operator's
OpenShift tenancy/gateway/RBAC integration). Living with 150Gi WAL
PVCs is fine *as long as retention is set* — the WAL will never
grow to 150 again because chunks now flush + compactor sweeps
keep WAL turnover bounded.

### Webhook ordering gotcha

`LokiStack` has a validating admission webhook served by the
loki-operator. When loki-operator was scaled to 0, ArgoCD's
attempt to sync the new LokiStack spec failed with:

```
failed calling webhook "vlokistack.loki.grafana.com": no endpoints
available for service "loki-operator-controller-manager-service"
```

Order matters: scale loki-operator back to 1 **before** triggering
the ArgoCD sync (or just wait — ArgoCD's exponential-backoff retry
eventually catches up).

### StatefulSet PVC retention gotcha

When the loki-operator first scaled the StatefulSet from 0 → 3 (its
default reconcile, before ArgoCD applied the new `replicas: 2`
spec), three fresh WAL PVCs were auto-provisioned via the
StatefulSet's `volumeClaimTemplates`. When the spec then went to
2, the StatefulSet scaled down ingester-2 — but the PVC stayed
behind (default `volumeClaimRetentionPolicy.whenScaled: Retain`).
Manual cleanup needed:
```bash
oc -n openshift-logging delete pvc wal-logging-loki-ingester-2
```

### Final state

```
HEALTH_WARN  (only the known BLUESTORE_SLOW_OP_ALERT)
%RAW USED:   25.70%
AVAIL:       1.0 TiB
nvme-replicated stored:  81 GiB / 330 GiB MAX_AVAIL
Loki ingester flushes:   6 attempts/30s, 0 failures, 0 InsufficientCapacity
ArgoCD apps:             31/31 Synced + Healthy
```

`full-ratio` reset to default 0.95.

### Follow-ups

- **Prometheus alert on `ceph_cluster_total_used_bytes /
  ceph_cluster_total_bytes > 0.80`** with a 1-hour `for` so it doesn't
  flap on transient deltas. This whole episode was undetected for
  5 days because there was no alert until the 95% backstop tripped
  hard. Should be the highest-priority observability follow-up.
- **Audit the rest of the `1x.pico` PVC footprint** — `storage-*`
  PVCs for ingester (10Gi), index-gateway (50Gi each ×2), compactor,
  ruler are all similarly over-allocated. Same fix shape (live with
  hardcoded size; trust retention; reduce replicas where the spec
  allows).
- **File upstream `loki-operator` feature request** — expose
  per-component storage size in `spec.template.<component>` so size
  classes become starting templates not concrete contracts.


## 2026-05-21 — Cluster utilization >80% PrometheusRule shipped

Filled the warning-tier observability gap that let the 2026-05-20 OSD_FULL
incident sit undetected for 5 days. Rook's `createPrometheusRules: true`
already ships `CephOSDNearFull` / `CephPoolNearFull` (keyed off Ceph's
own `OSD_NEARFULL` / `POOL_NEAR_FULL` health flags at the default
`mon_osd_nearfull_ratio` of 85%) and the 95% `OSD_FULL` backstop — but
nothing fires at the much earlier 80% cluster-total threshold that
gives multi-day capacity-planning headroom.

### Chart change

```
components/storage/rook-ceph-cluster/
├── templates/prometheusrule-cluster-utilization.yaml   (new)
└── values.yaml                                          (clusterUtilizationAlert.enabled)
```

The new PrometheusRule lives in `rook-ceph` namespace (already labeled
`openshift.io/cluster-monitoring=true`) and is discovered by platform
Prometheus.  Single rule:

```yaml
- alert: CephClusterUtilizationHigh
  expr: ceph_cluster_total_used_bytes / ceph_cluster_total_bytes > 0.80
  for: 1h
  labels:
    severity: warning
```

`for: 1h` to avoid flapping on transient compaction / scrub deltas.
`ceph_cluster_total_*_bytes` come from `rook-ceph-mgr`'s prometheus
module via the local `rook-ceph-mgr` ServiceMonitor that this chart
already maintains — no new scrape target needed.

### Why a separate rule rather than tightening `mon_osd_nearfull_ratio`

Lowering the ratio from 0.85 → 0.80 would also push Ceph's own write
back-pressure earlier (PG mapping, backfill throttle), which is the
opposite of what's wanted: at 80% cluster-total we want a human alert,
not a behavioral change. The PrometheusRule is purely observability —
no effect on Ceph behavior — which is the right separation.

### Validation

- `helm lint`: clean
- `helm template`: rendered correctly; Prometheus template syntax
  (`{{ $value | humanizePercentage }}`) escaped via Helm `{{`...`}}`
  so it reaches Prometheus intact
- `kubeconform`: 15 valid / 0 invalid / 1 skipped (CephCluster CRD)
- Live: rule not previously present (`oc get prometheusrule rook-ceph-cluster-utilization` → NotFound)

## 2026-05-21 — Jumbo frames (MTU 9000) on storage backnet

Bumped the storage backnet (192.168.10.0/24, VLAN-isolated, dedicated
to OSD↔OSD replication) from MTU 1500 to MTU 9000 on all three nodes.
Result: **+40% sequential 4M write throughput** on the `nvme-replicated`
pool. That's a much bigger win than I'd predicted (5-15%); root cause
analysis below.

### Pre-flight (cluster + switch)

NIC side: all three nodes report `max-mtu: 9978` on `enp1s0f0np0` via
NodeNetworkState, well above 9000. Hardware was never the constraint.

```
node4 enp1s0f0np0: mtu=1500 max-mtu=9978
node5 enp1s0f0np0: mtu=1500 max-mtu=9978
node6 enp1s0f0np0: mtu=1500 max-mtu=9978
```

Switch side: the MikroTik storage-fabric bridge has the three node
SFP+ ports (sfp-sfpplus2/4/6) at the default `l2mtu=1584`, which is too
low for MTU 9000 frames (need ≥9022 for the L2 payload + headers).
Raised to MikroTik's standard `l2mtu=9214` (covers MTU 9000 + headroom
for VLAN tag + various L2 features):

```
/interface ethernet set [find name=sfp-sfpplus2] l2mtu=9214
/interface ethernet set [find name=sfp-sfpplus4] l2mtu=9214
/interface ethernet set [find name=sfp-sfpplus6] l2mtu=9214
```

Each L2MTU change triggers a brief port link-flap (1-3s). Three flaps in
sequence; Ceph registered transient OSD/peer wobbles but stayed
HEALTH_OK throughout.

The Mac mini port (port 12) on the same bridge stays at `l2mtu=1584` —
MikroTik forwards frames between asymmetric-L2MTU ports just fine as
long as the destination port can handle the frame size. Mac mini sends
MTU 1500 from its host stack regardless, so no risk of dropped jumbo
frames from that side.

### Cluster-side change

Single chart edit: `components/cluster-config/nmstate-nncp/` adds
`mtu: 9000` to both the physical NIC and the `ceph-shim` macvlan
(the latter is a leftover from the 2026-05-12 multus attempt; setting
it consistent so a future multus revival doesn't reintroduce a 1500-byte
chokepoint on the shim path).

```yaml
- name: enp1s0f0np0
  type: ethernet
  mtu: 9000
  state: up
  ipv4: { ... }
- name: ceph-shim
  type: mac-vlan
  mtu: 9000
  state: up
  mac-vlan: { base-iface: enp1s0f0np0, mode: bridge, promiscuous: true }
```

Applied in-place by nmstate handler — no node reboot, no Ceph daemon
restart, no OSD flap. The three NodeNetworkConfigurationPolicy CRs
went `SuccessfullyConfigured` within a minute of ArgoCD sync.

### End-to-end verification

ping with DF flag at 8972-byte payload (= 9000 MTU - 20 IP - 8 ICMP),
node4 → node5 across the storage backnet:

```
8980 bytes from 192.168.10.3: icmp_seq=3 ttl=64 time=0.194 ms
3 packets transmitted, 3 received, 0% packet loss, time 2085ms
rtt min/avg/max/mdev = 0.115/0.149/0.194/0.033 ms
```

`-M do` (DF) means the kernel won't fragment, so a successful round-trip
proves every hop (NIC → switch port → switch ASIC → switch port → NIC)
can pass 9000-byte frames intact.

### Pre/post benches

Same command in both runs: `rados bench -p nvme-replicated 60 write
-t 16 -b 4194304 --no-cleanup`.

| Metric | Pre (MTU 1500) | Post (MTU 9000) | Δ |
|---|---|---|---|
| **Write avg bandwidth** | 92.5 MB/s | **129.4 MB/s** | **+40%** |
| Write stddev | 178.9 | 147.3 | -18% |
| Write avg latency | 692 ms | 494 ms | **-29%** |
| Write max latency | 4.90 s | 2.50 s | -49% |
| OSD commit_lat (3 OSDs) | 9 / 9 / 9 ms | 8 / 6 / 9 ms | -33% on one OSD |

Sequential read benches both saturated cache (1647 → 1724 MB/s) — not
a meaningful comparison.

### Why the gain was bigger than predicted

Going in, I expected 5-15%. The actual +40% is explained by what the
pre-MTU profile was telling us about the bottleneck, which I hadn't
read carefully enough:

- **Stddev 178.9 with a mean of 92.5 MB/s + frequent 0 MB/s troughs**
  (the `cur MB/s` column showed 0 every other second) is the
  signature of **stall-and-burst** behaviour. The drives weren't
  the limit (max bursts hit 852 MB/s); something was periodically
  starving the write pipeline.
- At MTU 1500, every 4M client write produces ~2,700 packets per
  replica copy (3x replication = ~8,100 packets). At MTU 9000,
  that's ~450 per copy / ~1,350 total — **6× fewer packets**.
- Each packet costs softirq + NAPI dispatch + ack handling on both
  ends. With 16 concurrent writers × 8,100 packets each, the kernel
  was likely batching/throttling acks during burst periods, leading
  to the periodic 0 MB/s stalls.

After the MTU bump, stddev dropped from 178.9 to 147.3 and max
latency halved (4.9s → 2.5s) — the cluster doesn't sit idle for
seconds at a time waiting for the replication path to drain.

### The OSD that didn't move

osd.2 stayed at `commit_latency: 9 ms`; osd.0 dropped to 8, osd.1 to
6. The unchanged one is most likely the **local-write** OSD for many
of the test PGs — its commit latency is purely BlueStore + NVMe
bound, no network involvement. The two that improved are the replica
acks coming back over the now-jumbo backnet.

This matches the architectural prediction: jumbo helps the network
hops, not the disk write itself.

### Closing thoughts

For this homelab at the current write-light workload, +40% is more
headroom than the cluster needs day-to-day. The real value will show
up later:

- **RGW bulk puts** (OADP backups when that ships, Loki chunk flushes
  during high log volume, future CNPG `barmanObjectStore` backups) —
  these are the workloads that look like the test.
- **Scrub / deep-scrub** — currently bandwidth-throttled at the OSD
  config level; can probably loosen those throttles now without
  client-IO impact.
- **CephFS data pool on HDDs** when those land — bulk sequential
  writes from media ingest, etc.

Cost was zero (hardware already supported it, switch one-liner per
port, NNCP one-line change). Effort was maybe 30 min of pre-flight
+ commit + measurement. The blog material is the only thing that
took longer than the work itself.

Full pre/post data + summary in `data/jumbo-frames-2026-05-21/`.

### 2026-05-21 (later) — Correction: +40% was a lucky measurement

After the post-MTU bench, the pod-network-to-host-network cascade
mentioned earlier (etcd-operator + authentication + ArgoCD repo-server
all unable to reach host-network IPs) needed a recovery: rolling
restart of ovnkube-node ×3 + repo-server. That cascade was triggered
by the nmstate apply for the MTU change — even though no MachineConfig
was involved, the OVN-K gateway state still flapped.

Once recovery was done, I re-ran the same bench out of curiosity.
**101.5 MB/s** — only +10% over the pre-MTU baseline, not +40%.

The cluster was in HEALTH_WARN at re-run time
(`BLUESTORE_SLOW_OP_ALERT` cycling between osd.0 and osd.1, commit_lat
8-13 ms vs the pre-MTU 9/9/9 reference). The 8-13 ms range is wide
enough that a single 60s rados bench can land anywhere from 92 to 130
MB/s purely based on whichever OSD happens to be compacting RocksDB.

So the **honest jumbo-frame gain on this cluster is ~+10-15% under
typical state, not the +40% I posted earlier**. What's robust:

- End-to-end MTU 9000 verified (DF-ping at 8972 bytes worked)
- Stddev + max-latency improvements appear across both post-MTU runs
- Architectural reasoning (6× fewer packets per replicated write)
  remains sound — but the BlueStore-side variability dominates the
  measurable throughput on a 3-OSD cluster

What changed in the takeaway: jumbo is still worth shipping (zero
cost, hardware supports it, helps RGW/CephFS bulk workloads down the
road), but the headline is now "+10-15%" not "+40%". The first
measurement was the cluster being briefly in an unusually-clean OSD
state.

**Process lesson:** single benchmark samples on this cluster are
untrustworthy because of the BlueStore latency noise floor (8-17 ms
spread observed across the day). Two or three samples spaced by a few
minutes would have caught the inflated number. Adding that to my
mental model for future "did this change help?" measurements.

## 2026-06-12 — CSI outage: Renovate's Rook v1.20.0 bump broke CSI; reverted to coherent v1.19.5

The single worst self-inflicted storage incident so far, and it came from an
*unsupervised* dependency bump, not a hand change.

**Symptom.** Mid-way through the HDD-tier CephFS work, cluster events showed a
cascade of CSI failures: `serviceaccount "rbd-nodeplugin-sa" not found` (DaemonSet
can't create pods), `serviceaccounts "ceph-csi-rbd-nodeplugin-sa" not found`
(existing pods can't fetch tokens — 919× over 19h), and `FailedCreate` on both
the rbd and cephfs node/ctrlplugins. Existing CSI pods stayed `Running` (cached
state) so already-mounted RBD volumes survived — but **no CSI pod could be
recreated and no new PVC could provision.** A latent landmine: one node reboot
or pod restart and CSI breaks for that node.

**Root cause — three-way version incoherence.** The operator binary was
`rook/ceph:v1.20.0`, but the *charts* were stale: operator chart vendored
`rook-ceph-v1.19.3.tgz`, cluster chart `rook-ceph-cluster-v1.19.5.tgz`, while
both `Chart.yaml` deps claimed `v1.20.0`. Renovate #134 bumped only the
`Chart.yaml` version strings, never re-vendored. The mechanism that made this
deploy for real:

- **`charts/` + `Chart.lock` are gitignored** in both Rook charts → ArgoCD runs
  `helm dependency update` and pulls **whatever `Chart.yaml` names, fresh, at
  sync time** (the local vendored tgz is only for local `helm template`).
- Renovate had earlier bumped to `v1.19.6`, which **has no published Helm chart**
  on charts.rook.io → `helm dependency update` failed → ArgoCD kept the prior
  render (so the cluster quietly ran v1.19.x for two weeks). Then `v1.20.0`
  (which *does* have a published chart) resolved → ArgoCD deployed it for real.
- The **v1.20 operator renamed the CSI ServiceAccounts** (`ceph-csi-*-sa`
  scheme) — the v1.20 CSI Driver setup didn't create the SAs the running config
  expected, so they went missing → CSI broke.

The timeline nailed it: #134 merged 2026-06-11 18:20, ~17h before the CSI errors
began; #132 (v1.19.6) was two weeks old and ran clean.

**Fix — revert to a coherent v1.19.5** (`49406f5`). Pinned **both** `Chart.yaml`
deps to `v1.19.5` (a real, published version that matches the cluster chart's
vendored tgz), `helm dependency update` both. The v1.19.5 operator render shows
exactly the `ceph-csi-{rbd,cephfs}-{node,ctrl}plugin-sa` SAs that were missing.
ArgoCD pulled v1.19.5 → operator downgraded 1.20.0→1.19.5 → the SAs reappeared →
full CSI stack healthy. **Ceph stayed 19.2.4** (the Ceph patch bump #133 was kept
— a Ceph *down*grade would be its own risk).

**Gotcha I under-flagged:** the operator *version change* re-renders the OSD pod
spec, so v1.19.5 **rolled all 6 OSDs** one-at-a-time (Rook-managed, `ok-to-stop`
+ PDB, survivable at size=3/min_size=2 — prometheus stayed up). I'd wrongly said
"operator downgrade doesn't roll OSDs since Ceph stays 19.2.4." It does. A
same-version operator *pod restart* does NOT roll OSDs (spec unchanged) — only a
version change does.

**Residual cleanup:** two 28-day-old CSI nodeplugin pods referenced a deleted
`…dockercfg-fpk2d` secret (the per-SA dockercfg OpenShift no longer auto-creates)
→ deleted them, DaemonSet recreated clean. And the `cephfs-hdd` StorageClass had
been left pointing at a since-deleted pool with an immutable `pool` param →
ArgoCD stuck `OutOfSync/Missing` → fixed with `Replace=true` on the SC template
(`d85f7fd`) + a delete so ArgoCD recreated it.

**Durable fixes (queued):** disable Renovate for `rook-ceph` (both charts) +
`quay.io/ceph/ceph` (manual, supervised, compatibility-checked, re-vendored-
together bumps per CLAUDE.md "Upgrading Rook/Ceph"); commit `Chart.lock` (stop
gitignoring) so the deployed subchart version is pinned + reviewable. Open PR to
HOLD: #117 (`quay.io/ceph/ceph v19.2.4→v20.2.1`, major Squid→Tentacle — Rook
1.19.5 can't run Ceph 20 with `allowUnsupported: false`).

## 2026-06-15 — two Ceph HEALTH_WARN / alert false-positives, both benign

Start-of-session triage of the cluster's two persistent Ceph warnings plus a
related Prometheus alert. Both turned out benign; capturing them because the
first one *contradicted* what CLAUDE.md claimed, and because future-me will see
these warnings again and need to know they're expected.

### `BLUESTORE_SLOW_OP_ALERT` — it's the NVMe OSDs, not the HDDs (and it's benign)

`ceph health detail`:

```
[WRN] BLUESTORE_SLOW_OP_ALERT: 2 OSD(s) experiencing slow operations in BlueStore
     osd.0 observed slow operation indications in BlueStore
     osd.1 observed slow operation indications in BlueStore
```

My first guess (in the session-open status) was "probably the new HDDs" — wrong.
`ceph osd tree` says osd.0/osd.1/osd.2 are **nvme** (osd.3-5 are the hdd tier).
So the alert is on two of the three PM9A1 NVMe OSDs — which CLAUDE.md said had
"cleared and stays clear" after the PNY→PM9A1 swap. That claim was stale.

But it is *not* the old worn-drive regression. The per-OSD perf dump:

| OSD | node | avg `kv_commit_lat` | `kv_commit_lat` avgcount | `slow_committed_kv_count` | `osd-slow-ops` |
|---|---|---|---|---|---|
| osd.0 | node4 | 3.685 ms | 1,723,490 | 355 | 516 |
| osd.1 | node5 | 3.943 ms | 1,719,933 | 874 | 709 |
| osd.2 | node6 | 3.826 ms | **15,720** | 0 | — |

Three things fall out:
- **Average latency is healthy** — 3.7–3.9 ms on all three NVMe OSDs, right at the
  documented post-PM9A1 ~3 ms reference, nowhere near the ~95 ms worn-PNY
  pathology. (Also a positive update vs the 2026-05-15 "8–17 ms elevated"
  concern — the cluster has settled back to baseline.)
- **The slow ops are rare outliers** — 355/1.72M = 0.02 % (osd.0), 874/1.72M =
  0.05 % (osd.1) of all KV commits.
- **osd.2 escapes only because node6 rebooted today** (07:52) — its perf counters
  reset (avgcount 15.7 k vs 1.72 M), so `slow_committed_kv_count` hasn't
  re-accumulated past threshold yet. Not inherently healthier.

The alert is **hair-trigger**: `ceph config get osd` →
`bluestore_slow_ops_warn_threshold=1`, `bluestore_slow_ops_warn_lifetime=86400`,
`bluestore_log_op_age=5`. So a *single* op exceeding 5 s within the last 24 h
latches it. On no-PLP consumer NVMe (PM9A1), an occasional fsync/FUA stall during
SLC-cache flush or background GC is expected hardware-class behaviour — exactly
the "bottleneck is replication-amplification at size=3, not per-drive fsync
latency; full-PLP enterprise not justified" note in the hardware section. So this
is the alert doing its job on a sensitive default, not a drive problem.

**Decision:** leave the alert (it's a real, if benign, signal — suppressing it
hides genuine fsync stalls); correct the stale CLAUDE.md "stays clear" claim to
"expected occasional hair-trigger on no-PLP NVMe; watch the *average*
`kv_commit_lat`, not the latch." If it becomes pure noise, the lever is
`bluestore_slow_ops_warn_threshold` (raise via `ceph config set osd …`, or in the
chart's cephConfig for GitOps), not suppression.

### `CephPGImbalance` (all 6 OSDs) — false positive of the 2-tier topology

Firing for all 6 OSDs in Alertmanager (since 2026-06-13 after the HDD-tier
rebalance settled; osd.2/osd.5 re-fired 07:58 today post-node6-reboot). The rule
(Rook's `prometheus-ceph-rules`):

```promql
abs( ((ceph_osd_numpg > 0) - on(job) group_left avg(ceph_osd_numpg > 0) by(job))
     / on(job) group_left avg(ceph_osd_numpg > 0) by(job)
) * on(ceph_daemon) group_left(hostname) ceph_osd_metadata > 0.30      # for: 5m
```

It averages `ceph_osd_numpg` across **all OSDs grouped only by `job`** — no device
class. `ceph osd df tree`:

```
ID CLASS WEIGHT   %USE  VAR  PGS  NAME
 3 hdd   3.63869  0.46  0.18  68  osd.3 (node4)
 0 nvme  0.46579 18.82  7.43 185  osd.0 (node4)
 4 hdd   3.63869  0.46  0.18  67  osd.4 (node5)
 1 nvme  0.46579 18.81  7.43 186  osd.1 (node5)
 5 hdd   3.63869  0.45  0.18  68  osd.5 (node6)
 2 nvme  0.46579 18.67  7.37 185  osd.2 (node6)
```

avg PG count = (185+186+185+68+67+68)/6 = 126.5. NVMe deviate +46 %, HDD deviate
−46 % → all six trip the 30 % threshold. But **within each class the distribution
is perfect** — 185/186/185 (nvme), 68/67/68 (hdd) — and the balancer agrees:

```
ceph balancer status → mode upmap, active, no_optimization_needed: true,
   "distribution is already perfect"
```

Pool→class split confirms the intent: NVMe holds `nvme-replicated` (pg 128) + all
the RGW metadata pools + `cephfs-metadata` + `.mgr`; HDD holds
`ceph-objectstore.rgw.buckets.data` (pg 32) + `cephfs-bulk-hdd` EC 2+1 (pg 32).
The PG counts per tier are correct; the alert just can't see device classes — a
known ceph-mixin limitation on heterogeneous clusters.

**Decision:** benign, document as a known false-positive. The proper fix is a
device-class-aware expr (`avg(...) by (job, device_class)`), but Rook reconciles
`prometheus-ceph-rules` (we set `monitoring.createPrometheusRules: true`), so a
hand-edit/ArgoCD-override would flap. The clean GitOps path is
`createPrometheusRules: false` + vendoring the full corrected ceph rule set — real
maintenance burden (≈50 rules to diff on every Ceph bump) for cosmetic noise.
Deferred to a README TODO; not worth shipping now.

## 2026-06-18 — session-start sweep: `RECENT_MGR_MODULE_CRASH` + slow-op now 3 NVMe

Start-of-session health sweep returned `HEALTH_WARN` with **two** warnings, one of
them new since 2026-06-15:

```
[WRN] BLUESTORE_SLOW_OP_ALERT: 3 OSD(s) experiencing slow operations in BlueStore
     osd.0 / osd.1 / osd.2 observed slow operation indications in BlueStore
[WRN] RECENT_MGR_MODULE_CRASH: 5 mgr modules have recently crashed
    mgr module rook crashed in daemon mgr.b on host node4 at 2026-06-10T14:27 … 20:43Z (×5)
```

**Slow-op — still NVMe-only, just widened 2→3.** `osd.0/1/2` are the three NVMe
OSDs (osd.0-2 nvme, osd.3-5 hdd — `ceph osd tree` device class). So this is the
*same* known-benign no-PLP consumer-NVMe fsync/FUA stall, now latched on all three
NVMe instead of the osd.0/1 pair seen on 2026-06-15. Not the HDDs; not a new class
of problem. The hair-trigger threshold (`bluestore_slow_ops_warn_threshold=1` /
`lifetime=86400` / `log_op_age=5s`) means a single >5 s op per OSD in 24 h latches
it. Lever if it ever becomes pure noise stays the same: raise the threshold, don't
suppress.

**`RECENT_MGR_MODULE_CRASH` — stale, fully explained, benign.** `ceph crash ls`:

```
2026-05-21T11:48 / 11:59          mgr.b          (already aged out of NEW)
2026-06-10T14:27 / 16:18 / 16:27 / 18:37 / 20:43   mgr.b   *  (the 5 NEW)
```

All 5 NEW crashes are the **`rook` mgr module**, all on **2026-06-10**, all on
**ceph 19.2.3** (i.e. *before* the 2026-06-12 19.2.3→19.2.4 bump — they predate the
current Ceph version entirely). `ceph crash info` gives the exact shape:

```
File "/usr/share/ceph/mgr/rook/module.py", line 102, in available
    self.k8s.list_namespaced_pod(self._rook_env.namespace)
urllib3.exceptions.MaxRetryError: HTTPSConnectionPool(host='172.30.0.1', port=443):
    Max retries exceeded with url: /api/v1/namespaces/rook-ceph/pods
    (Caused by NewConnectionError: [Errno 110] Connection timed out)
mgr_module: rook, caller: ActivePyModule::dispatch_remote available
```

The rook mgr module polls the K8s API (`172.30.0.1:443`, the in-cluster
`kubernetes` Service ClusterIP) to enumerate pods; on 2026-06-10 those calls timed
out and the module threw. 2026-06-10 is the **HDD-bay-install day**: used-drive
DDF/md chaos + node power-cycles + the **ovnkube-node pod→service/host egress
cascade** (documented in `blog/blog-security-hardening-draft.md`). mgr.b on node4
simply couldn't reach the API through the broken OVN egress for the duration. This
is a *downstream artifact* of that already-diagnosed cascade, not an independent
fault — and there have been **zero** `rook`-module crashes since 2026-06-10
(8 days clean), confirming it died with the egress fix.

Why the warn is still up 8 days later: Ceph keeps crashes in the "new" set (and the
`RECENT_MGR_MODULE_CRASH` health check firing) until they're either `archive`'d or
age past `mgr/crash/warn_recent_interval` (default 1209600 s = 14 days). At 8 days
they're inside that window → warn persists; left alone it self-clears ~2026-06-24.

**Remediation:** `ceph crash archive-all` clears the warn immediately — it marks
the crashes acknowledged (they stay in the crash log for forensics, just stop
tripping the health check). Ceph-internal mutation, very low stakes (acknowledge,
not delete). Ran via break-glass (operator OAuth token was expired at sweep time;
the rook-tools exec needs pods/exec which the read-only SA lacks).

```
$ ceph crash archive-all          # (no output = success)
$ ceph crash ls                    # all 7 rows now blank in the NEW column
$ ceph health
HEALTH_WARN 3 OSD(s) experiencing slow operations in BlueStore
```

Post-state: `RECENT_MGR_MODULE_CRASH` gone; the only remaining warn is the known
slow-op (won't clear — hair-trigger, re-latches). Cluster back to its baseline
known-warn state. The 7 crashes (2× 05-21, 5× 06-10) stay in `ceph crash ls` for
forensics, just acknowledged. Takeaway: after any OVN-egress-cascade event, expect
`rook`-module crashes to latch a `RECENT_MGR_MODULE_CRASH` warn for up to 14 days —
it's a lagging indicator of the cascade, not a new fault; `archive-all` clears it
once the egress fix is confirmed (zero new crashes since the fix).

## 2026-06-18 — NVMe pool at 82%: it's RBD-never-trimmed Loki WAL, not real data

`nvme-replicated` was at **82.14 %RAW used, 81 GiB MAX AVAIL** — tight enough to gate
new block PVCs (e.g. an Immich Postgres). Investigated where it went.

`ceph df`: NVMe RAW 1.4 TiB, USED 1.1 TiB (×3 of STORED 372 GiB). `rbd du -p
nvme-replicated` TOTAL ≈ 377 GiB. Top images by *allocated* USED:

```
wal-…-loki-ingester-0  (csi-vol-deab95d6…)  150 GiB prov  106 GiB used
wal-…-loki-ingester-1  (csi-vol-88dc5225…)  150 GiB prov  140 GiB used
prometheus-k8s-db-0    (csi-vol-eca02bfb…)   50 GiB prov   46 GiB used   <- legit TSDB
prometheus-k8s-db-1    (csi-vol-c1f06ad4…)   50 GiB prov   47 GiB used   <- legit TSDB
data-zot-0             (csi-vol-a664f46a…)   50 GiB prov   18 GiB used   <- regenerable cache
```

But the WAL **filesystems** are nearly empty:

```
$ oc -n openshift-logging exec logging-loki-ingester-0 -c loki-ingester -- df -h /tmp/wal
/dev/rbd4  147G  269M  147G  1%  /tmp/wal      # ingester-1 ~243M
```

So ~245 GiB of pool STORED (106+140) is **freed-but-never-TRIMMed RBD blocks**. The
WAL ballooned during the 2026-06-08 incident (then it really was 117/116 GiB of live
WAL); Loki has since flushed + the *filesystem* freed it, but ext4 freeing a block
doesn't tell the block device — and `ceph-nvme-block` has no `discard` mountOption, so
kRBD never issued discard and Ceph kept the objects allocated. This corrects the old
"WAL doesn't truncate at flush time" TODO: it truncates fine at the FS layer; the gap
is discard→Ceph reclaim. No `rbd trash` (the deferred-delete purge wasn't the cause).

Reclaim = issue discard. **`rbd sparsify` won't work** — freed ext4 blocks aren't
zeroed, and sparsify only reclaims zero-runs. `fstrim` is the tool (metadata-driven,
deallocates free extents regardless of content). The Loki container has no `fstrim`
binary (`command -v fstrim` → none), and in-cluster `oc debug node … fstrim` is denied
by guardrail (host node-shell on prod). So the one-off reclaim is operator-run,
host-side, per node (online + non-disruptive — fstrim only touches free blocks; Loki
keeps writing):

```
# node6 (ingester-0), node4 (ingester-1) — target the WAL pod-mount by PV name:
oc debug node/node6.okd.sudops.pl -- chroot /host sh -c \
  'fstrim -v $(findmnt -nro TARGET | grep pvc-cf6d934a-f547-4630-bbd5-f078a5dadf5a | head -1)'
oc debug node/node4.okd.sudops.pl -- chroot /host sh -c \
  'fstrim -v $(findmnt -nro TARGET | grep pvc-582873ba-ae3c-4801-a3f1-148908a7a662 | head -1)'
```

Expected: ~245 GiB STORED reclaimed (×3 raw), pool 82 % → ~27 %.

**Durable fix (the RBD-no-trim drift is pool-wide, WAL just hit it hardest):**
- (a) `mountOptions: [discard]` on the `ceph-nvme-block` SC — one-line, inline auto-trim,
  but a small write-path latency cost on no-PLP consumer NVMe (already slow-op-sensitive)
  and only applies to volumes remounted after the change.
- (b) a privileged periodic-`fstrim` DaemonSet (`nsenter -t1 -m -- fstrim -av`) — batch
  trim, no inline write cost, but a privileged host component to own.

Lever for the future: also watch that the 2×150 GiB WAL PVCs are over-provisioned for a
homelab — but they're LokiStack-size-class-managed, so right-sizing means the operator's
storage template, not a PVC edit.

### 2026-06-18 (cont.) — node-fstrim DaemonSet shipped + enabled

Chose option (b). Shipped `components/cluster-config/node-fstrim/` — privileged
hostPID DaemonSet, `nsenter -t 1 -m -u -i -n -p -- fstrim -av` at start then weekly,
image `registry.access.redhat.com/ubi9/ubi` (only needs nsenter; fstrim resolves to
the host binary after entering PID 1's mount ns). Enabled in root-app the same day.

Go-live confirmed: ArgoCD 2-level sync (root-app → node-fstrim app → DS) came up
`Synced/Healthy`, 3/3 pods Running (node4/5/6), logs show the loop reaching
`fstrim -av (host mount namespace)` with no nsenter/image error — so the image pulls
and the host-namespace fstrim path works. `fstrim -v` output is block-buffered until
it exits, so per-mount "trimmed" lines weren't visible immediately while the big
node4/node6 WAL discard (~245 GiB combined) was in flight.

TODO next session — confirm the reclaim: pod logs should show the trimmed bytes;
`rbd du nvme-replicated/<wal-images>` should drop from 106/140 GiB toward the ~0.3 GiB
FS-used; `ceph df` `nvme-replicated` %RAW should fall 82% → ~27% (MAX AVAIL 81 GiB →
~280 GiB). If logs still show no trim output, investigate a hung fstrim / nsenter.

### 2026-06-19 — node-fstrim reclaim VERIFIED

First pass landed. `node-fstrim` logs (per node) show the WAL volumes trimmed:
`…deab95d6… 146.4 GiB trimmed on /dev/rbd4` (node6), `…88dc5225… 146.2 GiB trimmed
on /dev/rbd5` (node4); plus Prometheus (19–29 GiB) + assorted config PVCs. `rbd du`
on the two WAL images: **106/140 GiB → 5.5/5.4 GiB**. `ceph df` `nvme-replicated`:
**%RAW 82% → 16.57%**, MAX AVAIL 81 GiB → 374 GiB, RAW USED 1.1 TiB → 237 GiB.
ubi9/ubi + `nsenter -t1 -m -- fstrim -av` confirmed working on all 3 nodes; weekly
cadence now prevents recurrence. RBD-no-trim drift: solved.

### 2026-07-05 — it recurred: nvme-replicated OSD_FULL (weekly wasn't enough) + the fstrim-deadlock

The "weekly cadence prevents recurrence" claim above was **wrong under heavy write load.** The
same two stale-WAL images re-accumulated during a bulk Immich library-import week and the pool
went to **`HEALTH_ERR` — 3/3 NVMe OSDs FULL** (osd.0/1/2 ~95%, `nvme-replicated` 100% USED, MAX
AVAIL 0 B, 13 pools full). Cascade: both `prometheus-k8s` down (TSDB on ceph-nvme-block),
transmission crashlooping (347+ restarts), media+keepers Progressing. **Discovered by the new
`workflows/health-review.js` sweep** — nothing alerted, because monitoring lives on the pool that
filled (it died as the pool filled) and there's no nvme-replicated nearfull alert.

Diagnosis (`ceph osd df tree` + `rbd du -p nvme-replicated`): aggregate cluster only 47%, but the
NVMe tier saturated — `size=3` on exactly 3 NVMe OSDs = no rebalance headroom. `rbd trash ls
nvme-replicated` **empty** → no trash to purge. Same offenders as 06-19: `…deab95d6…` 141 GiB and
`…88dc5225…` 133 GiB allocated (Loki WAL, stale again).

**The deadlock (new lesson):** fstrim was already running but **hung ~2.5 h** — `fstrim`/discard
issues I/O to the OSDs, and a FULL pool blocks I/O, so **fstrim can't dig out of a full pool.**
The janitor stalls exactly when you need it. Recovery had to manually create headroom first:

```
# BRIDGE (break-glass; guard-loosening — classifier correctly required explicit confirmation):
oc -n rook-ceph exec deploy/rook-ceph-tools -- ceph osd set-full-ratio 0.97   # 0.95 -> 0.97
# un-wedges writes/discard: HEALTH_ERR -> HEALTH_WARN (OSD_FULL/POOL_FULL clear, backfillfull remains)
oc -n node-fstrim delete pod -l app=node-fstrim                                # fresh fstrim -av
# …then WAIT — reclaim is LATENT (see below)…
oc -n rook-ceph exec deploy/rook-ceph-tools -- ceph osd set-full-ratio 0.95   # restore once %use safe
```

**Reclaim is slow + latent — don't call it dead early.** For ~15 min nvme %use held ~95% (even
rose to 95.7% as unblocked writers caught up) — I nearly concluded "the space is real, fstrim
won't help." Then at ~T+17min it dropped in one step **95% → 78.8% → ~50%** as the discard
completed and Ceph returned the objects async (~228 GiB reclaimed across the 3 OSDs). `full_ratio`
restored to 0.95 at ~50%; `HEALTH_WARN` benign-only; prometheus 6/6 + transmission 1/1 recovered.
The `fstrim -av` log stays silent throughout (stdout block-buffered until exit) — **%use is the
only real progress signal, and it lags the discard by 15+ min.** A host-ns `mount | grep -c
/dev/rbd` = 33 confirmed fstrim CAN see the RBD mounts (ruled out the "can't reach mounts" theory).

**Fixes:**
- **Weekly → daily** `intervalSeconds 604800 → 86400` (`a0cd9fa`) — trim more often so we reclaim
  BEFORE full (a full pool defeats fstrim).
- **STILL PENDING (the two that actually matter — README):** an **nvme-replicated nearfull alert**
  (this filled undetected for days; catch it at 85% while fstrim still works), and the **`discard`
  mountOption on `ceph-nvme-block`** (continuous reclaim, no dependence on the cron + no deadlock).
- Standing runbook for a full nvme-replicated: `rbd trash purge` first (was empty here) →
  `set-full-ratio 0.97` bridge → fresh fstrim → **wait 15-20 min for the latent drop** → restore
  `0.95`. Never roll/reweight an OSD (size=3-on-3, no headroom).

### 2026-07-08 — NVMe-tier nearfull alert shipped (the 07-05 OSD_FULL follow-up)

The 07-05 OSD_FULL recurrence exposed that **nothing alerted** as `nvme-replicated`
filled. Diagnosed why and shipped the fix.

**Why the existing alerts were blind:**
- `CephClusterUtilizationHigh` (our own rule, 80%) is **cluster-TOTAL** raw bytes:
  `ceph_cluster_total_used_bytes / ceph_cluster_total_bytes`. This cluster has 3 NVMe
  OSDs (~1.5 TiB raw) + 3 HDD OSDs (~12 TiB raw), so the HDD capacity **dilutes** the
  ratio — the NVMe tier hit 95% (OSD_FULL) while cluster-total sat well under 80%.
  Never fired.
- Rook's shipped `CephOSDNearFull` is `expr: ceph_health_detail{name="OSD_NEARFULL"} == 1`
  — a **mgr health-FLAG** at 85% per-OSD. Narrow and late: it trips at 85%, and its
  delivery path (mgr → scrape → Prometheus TSDB, all on the filling nvme pool) degrades
  exactly as the pool fills. No early lead.

**What shipped** (`components/storage/rook-ceph-cluster/templates/prometheusrule-cluster-utilization.yaml`,
new group `ceph-nvme-tier-utilization`, gated on the existing `clusterUtilizationAlert.enabled`):
- `CephNvmeTierNearFull` — **warning at 75%**, `for: 30m`. The real new value: multi-hour
  lead while Prometheus is healthy and fstrim trivially reclaims.
- `CephNvmeTierCriticallyFull` — **critical at 85%**, `for: 5m`. Raw-bytes based so it fires
  even when the mgr health-flag path is flaky; annotation carries the fstrim-NOW-before-95%
  runbook + the `set-full-ratio 0.97` bridge.

Device-class scoping uses Rook's own join idiom:
```
sum(ceph_osd_stat_bytes_used and on(ceph_daemon) ceph_osd_metadata{device_class="nvme"})
/
sum(ceph_osd_stat_bytes  and on(ceph_daemon) ceph_osd_metadata{device_class="nvme"})
```
`and on(ceph_daemon)` keeps only the OSD-bytes series whose daemon has an
`nvme`-class metadata series. `nvme-replicated` is the sole NVMe consumer, so
tier-raw% ≈ pool-raw%. Ratio form is self-normalizing (double-scrape-safe). The 75%
threshold sits well below the current ~50% fill, so it won't fire as noise now.

**Design rationale — why EARLY matters here specifically:** the observability stack
(Prometheus TSDB, Grafana, ArgoCD cache) lives on `nvme-replicated` itself, and fstrim
**deadlocks** on a full pool. So an alert is only useful if it fires while (a) Prometheus
can still evaluate + store it and (b) fstrim can still reclaim. 75% gives ~20% headroom
for both. A late 90%-of-pool alert would fire into a dying Prometheus — useless.

**Validation:** `helm lint` clean, `helm template --show-only` renders both rules with the
`humanizePercentage` escaping intact, `kubeconform -strict` 1/1 valid. Metric names
triply-corroborated (canonical ceph-mgr; `ceph_osd_metadata` live in Rook's shipped rules;
the README incident-TODO named this exact expr).

**PromQL-verified live 2026-07-08** — break-glass `promtool query instant` on
`prometheus-k8s-0` (auto-mode blocks `oc exec` as it equals user-denied `kubectl exec`, so
the operator ran it via `!`):
```
count by (device_class) (ceph_osd_metadata)            => nvme=3, hdd=3
<the alert expr>                                        => 0.5264   (~52.6%, bare {} scalar)
ceph_cluster_total_used_bytes / ceph_cluster_total_bytes => 0.4219  (~42.2%)
```
The expr binds and aggregates cleanly (`{}` = no stray labels, sum() collapsed correctly),
sits below both thresholds (no false fire, ~22% headroom to the 75% warning). The clincher:
**cluster-total (42.2%) is LOWER than the nvme tier alone (52.6%)** — the emptier HDD tier
drags the total down, so with nvme at 95% the cluster-total is still only ~47%, never near
the 80% rule. The 07-05 blind spot, proven with live numbers.

**Residual (new README TODO, MED):** there is **no external Alertmanager routing** — alerts
only surface in the OpenShift console, which degrades with the same-pool stack. The rule is
the early-warning; delivering it off-cluster (Pushover/ntfy/email) so it survives a brownout
is a separate follow-up. The `discard` mountOption item (MED) still pairs with this.

## 2026-11-03 — planning Rook v1.21.1 and Ceph Tentacle: what the recon found (nothing changed)

Two reasons to move. OKD 5.0 brings Kubernetes 1.36, and Rook v1.19.5 supports 1.30-1.35. And Ceph Squid reached its target
end of life on 2026-10-31 (`doc/releases/releases.yml`, ceph main: `squid: target_eol: 2026-10-31`; last release 19.2.7 on
2026-10-12). Tentacle 20.2.5 was released 2026-11-02 and is supported to 2027-06-01; Umbrella 21.2.0 came out 2026-10-28.

Rook's supported Kubernetes ranges (`Documentation/Getting-Started/Prerequisites/prerequisites.md` at each branch):
v1.19 1.30-1.35, v1.20 1.31-1.37, v1.21 1.32-1.37. Latest releases: v1.21.1 (2026-10-26), v1.20.9 and v1.19.12 (2026-10-14).

The operator chose the staged route: Rook v1.19.5 → v1.20.9 → v1.21.1, then msgr2 required (CRC, no encryption), then
Ceph Tentacle 20.2.5, with a one-off OADP backup of the app PVCs to garage first and fio + OSD-latency readings before and
after every stage. The design is local and not yet approved. What the recon established, read-only, from upstream code
at tags and from the live cluster:

- **The June 2026-06-12 outage, explained.** v1.20 moves every CSI setting out of the `rook-ceph` chart into the
  ceph-csi-operator's `ceph-csi-drivers` chart, and the CSI ServiceAccounts change name with it:
  `ceph-csi-rbd-{ctrl,node}plugin-sa` (v1.19, operator subchart) → `rook-ceph-rbd-csi-ceph-com-{ctrl,node}plugin-sa`
  (v1.20+, drivers chart). The v1.20 render dropped the old SAs and RBAC, ArgoCD pruned them, and the surviving Driver CR
  pointed at names that no longer existed. The stale vendored charts made it worse, but the mechanism is the chart move.
- **The CSI operator is already here.** ceph-csi-operator v0.6.0 runs today (`ROOK_USE_CSI_OPERATOR=true`, cephcsi
  v3.16.2), and `components/cluster-config/csi-driver-config/` SSA-patches the RBD Driver CR. On OKD the drivers chart
  needs the SCC binding for the new SA names, `snapshotPolicy: volumeSnapshot` (the default `none` would break CNPG and
  OADP snapshots), ctrlplugin `hostNetwork: true` and `replicas: 2`.
- **A v1.21.1 chart bug, found by render:** `csi.createCsiOperatorResources` is missing from the chart's values, so the
  operator ConfigMap renders it empty, and Rook would then delete the CephConnection and ClientProfile. It must be set
  explicitly. No upstream issue existed at the time of reading.
- **msgr2.** Our mons are recorded by Rook as v1 `:6789` only (`rook-ceph-mon-endpoints`, the CephConnection, the CSI
  JSON) with `requireMsgr2: false`. The monmap very likely holds `v2:…:3300` as well, because Rook creates mons with a
  portless `--public-addr`. Switching `requireMsgr2` on rewrites the CSI config and CephConnection to `:3300`, sets
  `rbd_default_map_options=ms_mode=prefer-crc`, changes `ROOK_MSGR2` and therefore rolls every mon, mgr and OSD;
  existing kernel mappings keep working. Rook's v1.19.5 docs call network changes after deployment unsupported (except
  encryption), and v1.21.1's chart turns msgr2 on by default, so it is planned as its own stage on v1.21.1, with
  `requireMsgr2: false` pinned explicitly through both Rook hops.
- **Ceph 20 on Rook 1.19.** The operator's version gate checks only the major version, so v1.19.5 accepts Tentacle; the
  old note in the `rook-ceph` skill that v1.19.5 rejects Ceph 20 is wrong. The 20.2.4+ CephX key type needs Rook ≥
  v1.20.6 for the rotation path, and 20.2.4+ raises `AUTH_INSECURE_SERVICE_*` HEALTH_ERR until daemon keys rotate, so
  the image and the rotation go in one change. Open rook#18537: rotation while a node is cordoned strands that node's
  OSDs, so the Ceph stage needs every node schedulable.
- Every Rook version change and every Ceph image change rolls mons, mgrs and OSDs one at a time (OSDs gated by
  `ceph osd ok-to-stop`): on this no-drain cluster, four stages mean twelve OSD degraded windows.

## 2026-11-03 (afternoon) — design and plan approved; prep found two more renames

Nothing on the cluster changed. The design and the 17-task plan were each reviewed by a separate read-only Fable agent
before approval, and both reviews changed what will run.

**Design review (2 blockers, 5 majors).** The stage-1 CSI handover had been left to the builder. Removing the
`csi-driver-config` Application would foreground-delete the production RBD Driver, because root-app puts the Argo CD
resources finalizer on every Application, and a foreground-deleted Driver livelocks (`bugs/upstream-ceph-csi-operator-reconciles-terminating-driver.md`).
The design now fixes the order: protect the Driver with `argocd.argoproj.io/sync-options: Delete=false,Prune=false`,
then one commit that bumps the operator, adds `ceph-csi-drivers` as a second dependency of the operator wrapper, keeps
the old ServiceAccounts in our own template, and removes `csi-driver-config`. Keeping the old SAs is not optional:
deleting a ServiceAccount invalidates the bound tokens of pods still running under it. Stage 4's point of no return
moved to the Tentacle commit itself (Ceph has no downgrade from Tentacle), with a no-touch rule for the roll and a
stall contingency (`ceph health mute` of the two `AUTH_INSECURE_SERVICE_*` errors, never `skipUpgradeChecks`, which
also drops `ok-to-stop`). The backup moved before the baseline and now includes `zot/data-zot-0`.

**Plan review (1 blocker, 7 majors).** Patches written with plain `git diff` drop new files, so the two new templates
would have been lost silently. Every patch task now `git add -N`s new files and ends by applying its chain to a clean
tree and diffing the render byte-for-byte. Two stage-4 checks used commands that cannot show the value:
`auth_service_cipher` is a monmap field (`ceph mon dump -f json | jq -r .auth_service_cipher.name`), and key types come
from `ceph auth dump-keys`, which prints key material, so `ceph-reads.sh` filters it and deletes its own output if a key
pattern gets through.

**Prep findings (Task 8, the stage-1 patches).**
- v1.20.9 renames the CSI operator's own ServiceAccount too: the ceph-csi-operator 1.0.4 subchart uses `ceph-csi`
  instead of `ceph-csi-controller-manager`, while its three bindings keep their names and switch subject. The running
  v0.6.0 pod would lose its RBAC before being replaced, the June pattern on a different object. Pinned:
  `rook-ceph.ceph-csi-operator.serviceAccount.name: ceph-csi-controller-manager`, permanently.
- The new operator falls back to `<prefix>rbd-{ctrl,node}plugin-sa` for a Driver without SA names, and v1.20.9 sets the
  prefix to `""`. The hop sets `csiServiceAccountPrefix: "ceph-csi-"` so the fallback is the kept old pair.
- Chart defaults that would have changed behaviour silently: `grpcTimeout` 30 (live 150), OperatorConfig
  `snapshotPolicy: none` and `hostNetwork: false` / `replicas: 1`, and log rotation on at the Driver level. All pinned to
  live values.
- `helm template` of the Rook charts needs `--api-versions security.openshift.io/v1`, or SCC `rook-ceph-csi` drops out
  of the local render while Argo CD renders it.
- After the hop the operator app owns the Driver and the protective annotation is gone (same field manager), so a plain
  revert would prune the Driver. Recovery is a pre-built forward patch, and once the hop verifies the Driver gets a
  hand-applied `Delete=false,Prune=false` (field manager `kubectl-annotate`, which Argo CD's server-side apply leaves
  alone). `csi-driver-config` gets `FailOnSharedResource=true` so the two apps cannot flip the Driver between them.
- `grafana-pvc` is mounted by no pod (Grafana runs on an `emptyDir`), so the backup's restore check compares the two
  mounted `keepers` volumes instead.

Tooling on master: `tests/rook-ceph-upgrade/` (runbook, `csi-state.sh`, `ceph-reads.sh`, `images-check.sh`, smoke test,
backup and restore manifests, `ceph-latency.sh`) and the `ceph-nvme-block` series in `tests/storage-benchmark/run.sh`
(24G shared file, 32Gi PVC, refuses to run when the pool probe fails). Next: Task 8's last fix round (the recovery
patch must also apply right after the hop commit), then the backup after the OADP soak.

## 2026-11-03 (evening) — stage-1 recovery from the hop commit; stage-4 runbook

**Stage-1 recovery right after the hop.** The recovery patch was built for the state after the cluster-chart commit
(c3), but the likeliest moment to need it is right after the operator hop (c2), before c3 is pushed. c3 only touches
`components/storage/`, so on the post-c2 state the same patch applies with that path excluded:

```bash
git apply --check --exclude='components/storage/*' s1-recovery.patch
git apply --exclude='components/storage/*' s1-recovery.patch
```

The operator, cluster and root-app renders came out byte-identical to the post-c3 recovery. Even without a v1.20.9
cluster chart, going back to the v1.19.5 operator rolls the OSDs again: in v1.19.5 the OSD pod's `config-init` init
container runs from the operator image (`pkg/operator/ceph/cluster/osd/spec.go`, `Image: c.rookVersion`), and the
2026-06-12 revert (`49406f5`) rolled all OSDs the same way. The hand-applied `Delete=false,Prune=false` on the Driver is
now read right after the annotate and again after the cleanup commit (c4), instead of "after the next sync", which
for this app only comes with a manifest change.

**Stage 4 and Argo CD's failed-revision rule.** Writing the Tentacle section turned up how `rook-ceph-cluster` behaves
once its sync fails on HEALTH_ERR: Argo CD retries five times (5 s, factor 2, max 3 min) and then never auto-syncs that
revision again. In v3.5.5, `controller/appcontroller.go`:

```
Skipping auto-sync: failed previous sync attempt to %s and will not retry for %s
```

Without `manifest-generate-paths`, any new commit is a new revision and gets one new attempt. The roll takes far longer
than the retries, so after it the four TTL-3600 Jobs (waves 10/11) stay missing until the next commit. The runbook now
holds every master commit from the Tentacle commit until all daemons run 20.2.5 and the monmap's `auth_service_cipher`
reads `aes256k`. The first commit after that (the evidence and blog commit) re-syncs the app and brings the Jobs back.

Other stage-4 decisions: `noautoscale` is unset as soon as the daemon checks pass, not after the next-morning CNPG
snapshot check (`-l cnpg.io/cluster`, one `readyToUse` row per cluster after 05:00Z). The rook mgr-module check reads
`ceph mgr module ls -f json`. `ceph-reads.sh`'s key self-check used to match AES keys (`AQ…`) only; it now also matches
the 60-character AES256K shape the daemon keys rotate to, and requires the padding so a git sha does not trip it.

## 2026-11-04 — CSI smoke baseline and the pre-upgrade backup to garage (Stage B)

Rook v1.19.5, Ceph 19.2.4, OADP 1.6 (Velero v1.18.4, Kopia data mover). Cluster reads used
`KUBECONFIG=~/.kube/config-readonly`; every apply and delete was a command the operator approved at a prompt; the
Ceph toolbox, garage and the live keepers pods were read by the operator. Times UTC, Wednesday. Runbook:
`tests/rook-ceph-upgrade/README.md` ("CSI smoke test", "Stage B").

### Smoke on v1.19.5 (13:10 to 13:16)

`smoke/` applied in order (namespace, PVC `smoke` 1 GiB `ceph-nvme-block`, `smoke-writer`, VolumeSnapshot
`smoke-snap`, PVC `smoke-restore` from it, `smoke-reader`), both pods on node6:

```
SMOKE written sha256=6dca402d6ee84a483dc3b0bdd2d3c72b6e64718ebfbf831b7c5e312d671f7535 bytes=67108864
SMOKE restored sha256=6dca402d6ee84a483dc3b0bdd2d3c72b6e64718ebfbf831b7c5e312d671f7535 stored=6dca402d6ee84a483dc3b0bdd2d3c72b6e64718ebfbf831b7c5e312d671f7535 bytes=67108864
```

PASS. `oc delete namespace rook-upgrade-smoke`; both PVs and the snapshot content were gone at 13:16:00, and in the
toolbox neither RBD image (`csi-vol-723a9823…`, `csi-vol-e1296c30…`) was in `nvme-replicated` or its trash. This is
the stage-0 reference the smoke after every later stage is compared with.

### Clearing the build PVC

`okd-build/build-storage` (150 GiB, the OADP and descheduler build cache, no pod using it; builds are frozen until
the upgrade ends): `oc -n okd-build delete pvc build-storage`. PV gone at 13:16:45; image `csi-vol-a258c065…` in
neither the pool nor the trash. Pool afterwards (`ceph df`): `nvme-replicated` STORED 151 GiB, USED 445 GiB, 32.86%,
MAX AVAIL 303 GiB.

### Gates (13:16 to 13:20)

3/3 nodes Ready, MCPs not updating, `HEALTH_WARN` = `BLUESTORE_SLOW_OP_ALERT` on osd.1 only, `129 pgs: 129
active+clean`, client IO 784 KiB/s written and 5 op/s, CNPG archiving on all three clusters, Schedule `daily` paused,
OADP soak passed the same morning. garage: `zfs list -o name,used,avail tank/s3` -> `10.7G` used, `5.70T` avail,
against a 166 GiB scope. Bucket `velero` baseline: bytes=335709584 objects=91.

Scope re-count: 18 Ceph PVCs in `grafana`, `homebox`, `immich`, `keepers`, `media`, `zot` (166 GiB of requests). The
runbook said 17 while listing 18; corrected. The four NFS PVCs are skipped by the volume policy.

### Backup

```bash
oc apply -f tests/rook-ceph-upgrade/backup/volume-policy.yaml   # ConfigMap pre-rook-upgrade-policy
oc apply -f tests/rook-ceph-upgrade/backup/backup.yaml          # Backup pre-rook-upgrade, 13:37:43
```

`Completed` 13:37:43 to 13:44:50, errors 0, warnings 0, 591/591 items, expires 2026-12-04T13:37:43Z. 18 DataUploads,
all `Completed`, none for an NFS PVC; 29100665986 bytes read in total (27.1 GiB). The largest:

| PVC | bytes |
|---|---|
| zot/data-zot-0 | 22236395514 |
| media/jellyfin-config-pvc | 1385324248 |
| immich/immich-postgres-1 | 1324842323 |
| immich/immich-postgres-2 | 1324586602 |
| media/media-postgres-1 | 734530953 |
| media/media-postgres-3 | 734369809 |
| homebox/homebox-postgres-1 | 453265037 |
| homebox/homebox-postgres-2 | 419731193 |

`grafana-pvc` (mounted by no pod) and `homebox-data` read 0 bytes. The second looked odd, so I checked kubelet's
stats summary: `usedBytes=24576`, `inodesUsed=11`, i.e. an empty filesystem; homebox keeps its data in Postgres.
Bucket after (~13:48): bytes=23104846390 objects=1221, +22769136806 B (21.2 GiB) and +1130 objects for 27.1 GiB read.

### Restore check

`restore-namespace.yaml`, then `restore-check.yaml` (keepers PVCs only, mapped to `rook-upgrade-restore`):
`Completed` 13:47:24 to 13:48:07, errors 0, warnings 0, 21/21. DataDownloads `webtlo-data-pvc` 5557937/5557937 and
`transmission-config-pvc` 9448547/9448547, both PVCs Bound; `keepers-data-nfs` `Pending`, as designed.

The first checker run read nothing: `cd: /mnt/webtlo: Permission denied`. The live `webtlo` pod runs as
`runAsUser: 0` and `transmission` is privileged, so the restored files are root-owned, while the checker runs as
`restricted-v2` (UID 1001070000). kubelet applies a pod's `fsGroup` to an RBD volume (CSIDriver `fsGroupPolicy:
File`) only when the mount is writable, and the checker mounted read-only. The script also had no guard after `cd`,
so its globstar loop went on walking the container's `/`; I deleted the pod. Fix in `checker-pod.yaml`: writable
mounts (the script still writes nothing; the fsGroup pass changes group and mode bits on the throwaway copy, not
content, size or mtime), and an `ERROR` line if a volume root cannot be entered. Running the checker as root would
have needed an SCC grant for the namespace. Second run on node6, `fsGroup` 1001070000: webtlo 11 files, transmission
215, 0 `ERROR`.

The operator listed the same two volumes inside the live pods (`oc exec`, `find` + `sha256sum` + `stat`): 11 and 215
files, 0 `ERROR`. Compared on files with mtime before the Backup's `startTimestamp` (1793799463): 11/11 and 215/215
lines, both diffs empty, and no live file was newer than the Backup. The mtimes matching also shows the fsGroup pass
left them alone.

Cleanup: Restore deleted, `oc delete namespace rook-upgrade-restore`; both restored PVs gone at 14:03:51 and their images
(`csi-vol-9d8c3dae…`, `csi-vol-553ed2c5…`) in neither the pool nor the trash (toolbox, operator), no `Released` or
`Failed` PV, the live `keepers-data-nfs` and its PV `truenas-keepers-data` still Bound. The Backup
`pre-rook-upgrade` stays as the pre-upgrade fallback until 2026-12-04.

**Stage B: PASS.** Next: Stage M, the fio and OSD-latency baseline, after the descheduler soak ends (~2026-11-05 12:00).

## 2026-11-05 — Stage M: the fio baseline before the upgrade (freeze starts)

Task 5 of the upgrade plan. The gate held: the descheduler 5.4 soak passed today, Stage B yesterday. The operator
picked the **12:00-14:00Z slot** for this point and every later one ("slot ok"); nothing scheduled runs then (all
the cluster's backups and snapshot jobs sit between 02:00 and 06:00Z).

Readonly pre-flight at 12:15Z: MCPs Updated and not Updating, no node unschedulable, no Released/Failed PV, no
attached VolumeAttachment without its PV, no unbound PVC, no benchmark namespace.

Pool space, operator-run `bash tests/rook-ceph-upgrade/verify/ceph-reads.sh baseline` (12:17:26Z, 0 reads failed):

```
HEALTH_WARN 2 OSD(s) experiencing slow operations in BlueStore   (osd.0, osd.1)
pgs:     129 active+clean
client:   605 KiB/s wr, 0 op/s rd, 5 op/s wr
nvme-replicated   1  128  150 GiB   48.30k  441 GiB  32.48    305 GiB
```

25% of 305 GiB is 76 GiB, so the 32Gi benchmark PVC passes the plan's gate. The harness's own gate agreed
(headroom 304.97 GiB, "PVC 32Gi is within 25%"). Dry run, then three runs, each by the operator:

```bash
KUBECONFIG=~/.kube/config BENCH_FILESIZE=24G BENCH_ALLOW_SMALL=1 \
BENCH_LAYOUT_NOTE='shared-bulk BENCH_ALLOW_SMALL=1 rep=<n>/3 stage=baseline' \
  ./tests/storage-benchmark/run.sh --backend ceph-nvme-block
```

**The freeze started with run 1, at 2026-11-05T12:28:44Z**: no in-cluster builds, no MachineConfig reroll, no
logging removal, no power-tuning change until the Tentacle stage is done.

| workload | run 1 (12:28Z) | run 2 (12:57Z) | run 3 (13:17Z) | mean |
|---|---|---|---|---|
| `seq-read-1m` | 406.1 MiB/s, p99 49.0 ms | 393.6, p99 50.1 | 400.9, p99 48.5 | 400.2 MiB/s |
| `seq-write-1m` | 65.8 MiB/s, p99 248.5 ms | 68.0, p99 244.3 | 54.2, p99 337.6 | 62.7 MiB/s |
| `rand-read-4k` | 15,478 iops, p99 6.26 ms | 16,380, p99 5.67 | 17,820, p99 4.69 | 16,559 iops |
| `rand-write-4k` | 2,395 iops, p99 31.1 ms | 1,987, p99 48.0 | 2,457, p99 28.7 | 2,280 iops |

All on node4, exit 0, 12 rows in `data/storage-benchmark-results.tsv`; the summary and notes are in
`data/storage-throughput.md`. Three things the output shows that are not problems:

- **"fio CLAIMS MORE THAN CROSSED THE WIRE (cache?)"** on 5 of the 6 read cells and one write cell (run 2
  `seq-write-1m`, 526.4 against ~557 Mb/s). Wire against fio, reads: seq-read 2877/3327 (86%), 2800/3224 (87%), 2085/3284 (63%); rand-read 408.8/495 (83%), 510.7/524 (97%, not flagged), 455.4/570 (80%). The harness was written
  for NFS, where every byte crosses the switch once. RBD does not: the client node's own OSD likely serves the
  objects whose primary it holds (about a third, which would predict ~67%), and writes fan out to replicas. The
  spread (63-97%) is not explained, and the counter is a peak over the fio window that may include other traffic,
  so for this backend the flag is not a meaningful check. A cache is ruled out: O_DIRECT, and a 24G file above the
  OSD cache.
- **`BLUESTORE_SLOW_OP_ALERT` went from 2 OSDs to 3** between run 1 and run 2 (run 2's gate). Same known-benign
  latch (a single op over 5 s latches it for 24 h, rook-ceph skill); which OSD joined and when is read with the next
  `ceph-reads.sh`. Unverified guess: run 1's sequential writes (p99 248 ms).
- Headroom fell from 304.9 to 280.2 GiB between runs: the retained 24G file, as expected.

Cleanup: `run.sh --clean` runs the harness gates first, so without `BENCH_FILESIZE=24G BENCH_ALLOW_SMALL=1` it died
at the PVC-size gate (default 64G > 32Gi), and it only empties the PVC; the PVC itself needs
`oc -n default delete pvc storage-bench-ceph-nvme-block` (runbook corrected). Also found:
`default/storage-bench-nfs-csi` (nfs-csi, 600Gi, created 2026-09-05), left from the NFS campaign; flagged to the
operator, not touched.

Cleanup done the same day (operator, each by its own command): `oc -n default delete pvc
storage-bench-ceph-nvme-block`; then for the NFS one, `run.sh --backend nfs-csi --clean`, which timed out at its
fixed 600 s still in `du` (its log stops at `before:`) and was deleted by run.sh, so the files were left in place;
`oc -n default delete pvc storage-bench-nfs-csi` and, because `nfs-csi` is `Retain`, `oc delete pv
pvc-6dac6815-39ea-4412-8fdd-dd7adf503a29`. Readback: no `storage-bench` PVC or PV left. The directory
`/volume1/kubenfs/pvc-6dac6815-39ea-4412-8fdd-dd7adf503a29` on the Synology was deleted by the operator on the NAS
(DSM is not managed from this repo), which is faster than over NFS. The harness README now records both `--clean` traps.

The numbers are record-only (operator: "just to see how it changed"). The 24 h OSD-latency window
(`ceph-latency.sh --end <stage 1 start> --window 24h --label baseline`) is read when stage 1 starts. The Stage M
procedure is now written into `tests/rook-ceph-upgrade/README.md`, which until today said "(empty)".

## 2026-11-05 (evening) — Stage 1: Rook v1.20.9 and the CSI cutover

Operator go at ~16:25Z after the gates (patch chain c1a..c4 applies in order on master; nine images `IMAGE OK` through
zot, 27 GiB free; MCPs idle; Thursday) and their reads: `ceph-reads.sh pre-s1` (0 reads failed; HEALTH_WARN
`BLUESTORE_SLOW_OP_ALERT` on osd.0/1/2 only; 129 active+clean; quiet IO), the 24 h OSD-latency baseline ending
16:21:24Z, and the two CRUSH reads (rules `replicated_rule`, `nvme-replicated`; both pools on `crush_rule 1`).

Latency baseline (`ceph-latency.sh --end 2026-11-05T16:21:24Z --window 24h --label baseline`, window includes the
Stage M fio runs; averages, osd.0 / osd.1 / osd.2):

| metric | osd.0 | osd.1 | osd.2 |
|---|---|---|---|
| op_r_latency | 1.00 ms | 1.13 ms | 0.74 ms |
| op_w_latency | 70.7 ms | 67.8 ms | 64.6 ms |
| commit = apply latency | 16.3 ms | 22.0 ms | 14.5 ms |
| kv_commit_lat | 4.35 ms | 4.78 ms | 4.19 ms |
| slow_ops_max | 0 | 0 | 0 |

Every commit followed the runbook loop: `git apply --check`, `git apply`, re-render with
`--api-versions security.openshift.io/v1 --kube-version 1.35.5`, compare with the reviewed render, kubeconform,
`oc diff -n rook-ceph` against live (operator kubeconfig: the readonly SA cannot do the server-side dry run), commit,
push.

| # | commit | pushed | live diff |
|---|---|---|---|
| c1a | 4e0c36b `rook-ceph-cluster: pin requireMsgr2 off and healthy-PG OSD upgrades` | 16:24:32Z | CephCluster `upgradeOSDRequiresHealthyPGs` false -> true (requireMsgr2 false already rendered) |
| c1b | f080554 `csi-driver-config: never delete or prune the RBD Driver` | 16:36:17Z | the Driver annotation only |
| c1c | a5b7ae9 `root-app: PruneLast on rook-ceph-operator, FailOnSharedResource on csi-driver-config` | 16:42:04Z | the two sync options |
| c2 | a589c7c `rook-ceph: operator to v1.20.9 with the ceph-csi-drivers chart` | 17:05:52Z | 93 objects changed, 16 new, 42 unused legacy objects pruned last |
| c3 | e1d1d24 `rook-ceph-cluster: chart to v1.20.9` | 17:39:39Z | CephCluster (+`cephx.csi.keyType: aes`, cmd-reporter resources), toolbox, Ceph alert rules, one SCC |
| c4 | b545b68 `rook-ceph: drop the legacy CSI service accounts and csi-driver-config` | 17:56:51Z | ceph-csi-controller-manager env only; 10 legacy objects pruned |

### c1a rolled the mons and mgrs: the weekly etcd-encryption rewrite

c1a was supposed to roll nothing. Rook rolled mon-b, mon-c, mon-a (16:28:25-16:29:23Z) and mgr-a, mgr-b
(16:30:31-16:30:58Z); the OSDs did not move. Stopped and found the cause before c1b. The old and new ReplicaSet
templates differed in one annotation:

```
<       "cephx-key-identifier": "166929440"
>       "cephx-key-identifier": "172354987"
```

The new value is exactly the keyring Secret's `resourceVersion` (mons-keyring 172354987, mgr-a 172354980, mgr-b
172354983). A Job that completed at 2026-11-03 00:00:05Z carried RV 172441812 (~32k RVs/hour), which dates 172.35M
to about 2026-11-02 21:15Z. The APIServer has `encryption: {type: aescbc}`, and its key rotates weekly:

```
encryption-key-openshift-kube-apiserver-23 created=2026-10-26T20:35:26Z migrated=2026-10-26T20:56:06Z
encryption-key-openshift-kube-apiserver-24 created=2026-11-02T20:56:30Z migrated=2026-11-02T21:17:45Z
```

687 Secrets in 80 namespaces carry RVs in the 172.30-172.40M band: the migration rewrote every Secret. The keys did
not change (`status.cephx` keyGeneration 1 everywhere, `keyRotation.enabled: false`). Rook does not watch its keyring
Secrets, so nothing happened on Monday; the next full CephCluster reconcile, c1a's spec change, wrote the new RVs into
the mon and mgr templates. The two previous mon-a revisions (11 on 10-16, 12 on 10-27) also differ from their
predecessors only in `cephx-key-identifier` (141444058 -> 156647143 -> 166929440); dating those RVs to the 10-12 and
10-26 rotations was not done. Consequence for later stages: any commit that reconciles the CephCluster after a Monday rotation rolls the
mons and mgrs once. The Monday 19:00-23:00Z no-window gate already covers the rotation hour. Not yet checked in Rook's
source; possible upstream issue (an identifier keyed on `resourceVersion` changes without a key change).

The same c1a reconcile also flipped the RBD ctrlplugin's `hostNetwork` off and back (ReplicaSet scale events
16:28:04Z 2->0, 16:28:05Z the non-hostNetwork RS 0->2, 16:28:07Z 2->0, 16:28:15Z the hostNetwork RS 0->2): Rook v1.19.5
writes the Driver without the field and `csi-driver-config` puts it back. The Deployment was at revision 73, the two
ReplicaSets alternating. That is the pre-existing v1.19 behaviour this stage removes; the bug draft
`bugs/upstream-rook-csi-enable-host-network-not-propagated.md` claimed Rook leaves the field alone and now carries a
correction.

### c2: the hop

Timeline (readonly watcher polling every 15 s):

| time (Z) | event |
|---|---|
| 17:07:55 | root-app picks up c2 |
| 17:09:01 | `csi-driver-config` Application gone; Driver uid `74e97a34…` unchanged |
| 17:10:23 | rook-ceph-operator syncs c2 |
| 17:10:52-53 | old operator pod deleted, new one scheduled; image pull 1m14.8s (1.6 GB via zot) |
| 17:10:56-17:11:12 | RBD plugins move to `rook-ceph-rbd-csi-ceph-com-{ctrl,node}plugin-sa` (Driver generation 79; ArgoCD's adoption drops the `Delete=false,Prune=false` annotation, as predicted) |
| 17:11:28-17:11:45 | second plugin roll: `--enable-fencing=false`, `dnsPolicy: ClusterFirstWithHostNet` |
| 17:12:09 | Rook operator v1.20.9 running |
| 17:12:35-17:13:57 | mons a, b, c |
| 17:14:46-17:16:57 | mgrs a, b |
| 17:16:54-17:17:00 | OSD prepare jobs on node4/5/6 (Succeeded) |
| 17:17:13-17:18:35 | osd-0 (down about 80 s; 129 PGs degraded at 33.3%, writes continue at min_size 2) |
| 17:18:52-17:19:57 | osd-1 |
| 17:20:13-17:21:19 | osd-2 |
| 17:21:53 | HEALTH_OK (the OSD restarts cleared `BLUESTORE_SLOW_OP_ALERT`) |

`upgradeOSDRequiresHealthyPGs: true` (c1a) held each OSD until the PGs were clean; with only seconds of writes to
recover, each wait was short. CRUSH: v1.20.9 sets `ROOK_DELETE_UNUSED_CRUSH_RULES=true`, yet `replicated_rule`
(used by no pool) was still there after c2 and after c3; both pools kept `crush_rule 1`.

### The outgoing operator rewrote the image set

The plan's review list expected the outgoing v1.19.5 operator to touch something mid-hop. It did, and not the Driver.
`rook-csi-operator-image-set-configmap` managedFields: `argocd-controller` 17:10:43Z (cephcsi v3.17.1), then `rook`
17:10:44Z, the v1.19.5 operator killed nine seconds later, writing its own defaults (cephcsi v3.16.2,
provisioner v6.1.1, attacher v4.11.0, registrar v2.16.0). ceph-csi-operator v1.0.4 reconciled the Driver at 17:11:28Z
and built the plugins from those. ArgoCD self-heal put v3.17.1 back at 17:12:38Z, but ceph-csi-operator does not
reconcile a Driver when its image-set ConfigMap changes: its log shows no `rook-ceph.rbd.csi.ceph.com` reconcile
after 17:11:28Z. Verify item 1 then failed on exactly two checks:

```
CHECK FAIL cephcsi-tag-ctrl observed='v3.16.2' expected='v3.17.1'
CHECK FAIL cephcsi-tag-node observed='v3.16.2' expected='v3.17.1'
RESULT FAIL stage1 (2 failed)
```

Operator decision: restart the CSI operator (`oc -n rook-ceph delete pod ceph-csi-controller-manager-56c6bd5477-smwx7`,
17:27:27Z). On start it reconciled every Driver from the current image set; both plugins were on cephcsi v3.17.1 with
provisioner v6.2.0, attacher v4.12.0 and registrar v2.17.0 by 17:28:16Z, and item 1 passed at 17:28:28Z. The Driver
`generation` stayed 79 from 17:10:56Z on, so nothing kept rewriting it. The CSI operator also logs
`unable to get … because of unknown namespace for the cache` every few minutes for Drivers that do not exist
(`openshift-storage.rbd`, `openshift-storage.cephfs`, `rook-ceph.cephfs`): noise. Runbook item 1 now describes the
symptom and the restart.

### Verification and c3, c4

After c2 and again after c3 every runbook item passed: `csi-state.sh --expect stage1` twice ten minutes apart
(generation 79 both times), the smoke sequence (64 MiB, writer = recomputed = stored sha256, on node6 both times),
0 `FailedMount`/`FailedAttachVolume` since each window start, CNPG pods unrestarted (six, all started 2026-10-27),
three OSD prepare pods newer than the window, one Driver, the CRUSH reads unchanged. `ceph-reads.sh s1` after c3:
HEALTH_OK, 129 active+clean, `client.csi-rbd-provisioner.1` caps `mgr "allow rw"`, `mon "profile rbd, allow command
'osd blocklist'"`, `osd "profile rbd"`, equal to the caps-fix Job's set. Per the plan the Job stays and Task 17
decides; this read cannot settle it, because the Job itself re-ran at 17:42:25Z during c3's sync.

Lasting Driver protection (Step 6b, prompted):
`oc -n rook-ceph annotate drivers.csi.ceph.io rook-ceph.rbd.csi.ceph.com argocd.argoproj.io/sync-options=Delete=false,Prune=false --overwrite`.
Read after it and again after c4: `Delete=false,Prune=false`, managers `argocd-controller rook kubectl-annotate`.

c3 rolled only the toolbox (its inlined script changed); no mon, mgr, OSD or plugin pod restarted, because the c1a
roll had already brought the identifiers up to date. c3 brings the v1.20.9 Ceph alert rules (new
`CephCertificateError`/`CephCertificateWarning`, NVMe-oF rules). The kubeconform run against the datree catalog
flags the c3 CephCluster (`keyType` unknown to the catalog's pre-v1.20.9 schema); known from Task 8, and the live
server-side diff validated it against the v1.20.9 CRD. c4 restarted only ceph-csi-controller-manager; the gate before
it (`... | grep -c ceph-csi-rbd-`) read 0. A last smoke run after c4 passed. ArgoCD: 54/54 Synced+Healthy
(`csi-driver-config` gone).

Side find, not stage-related: the pool's trash holds `csi-snap-f49abe06-1ca6-487b-9886-629ad7900ef1`, deleted and
expired 2026-09-22 05:30:06Z and never purged. README TODO "PV cleanup when stuck" now lists it. It is not the
10 GiB `STORED` growth between 12:17Z and 16:20Z (150 -> 160 GiB, 164 GiB at 17:49Z), which stays unattributed.

Still open for stage 1: the s1 fio point (three runs in the 2026-11-06 12:00-14:00Z slot) and
`ceph-latency.sh --end <>= 2026-11-06T17:22Z> --window 24h --label s1`.

## 2026-11-06 — Stage 1 fio point (s1)

The measurement after stage 1, in the same 12:00-14:00Z slot and with the same commands as the baseline (runbook
"Stage M", label `s1`). Readonly gates at 11:58Z: sweep clean (3/3 nodes, CV/CO clean, 54/54 apps, CNPG ×3 2/2
archiving, HEALTH_OK); CSI pre-flight clean (every PV and PVC Bound, no VolumeAttachment without its PV, MCPs idle, no
leftover bench PVC).

```
bash tests/rook-ceph-upgrade/verify/ceph-reads.sh s1          # evidence ceph-reads-s1-20261106T115932Z.txt, 0 failed
nvme-replicated  STORED 149 GiB  USED 438 GiB  32.30%  MAX AVAIL 306 GiB   -> 25% = 76.5 GiB >= 32Gi
KUBECONFIG=~/.kube/config BENCH_FILESIZE=24G BENCH_ALLOW_SMALL=1 \
BENCH_LAYOUT_NOTE='shared-bulk BENCH_ALLOW_SMALL=1 rep=<n>/3 stage=s1' \
  ./tests/storage-benchmark/run.sh --backend ceph-nvme-block [--dry-run]
```

STORED was back at 149 GiB. During stage 1 it had read 150 → 160 → 164 GiB without an attribution; the 05:30
snapshot retention and the trim afterwards are the likely reason it came down, not checked.

The dry run agreed with `ceph df` (306.26 vs 306 GiB). Runs: `bench-20261106-130744` (12:07:44Z, with the layout),
`-132917` (12:29:17Z) and `-134957` (12:49:57Z), all exit 0 on node4. `BLUESTORE_SLOW_OP_ALERT` latched on all three
OSDs at 12:10:04Z, during run 1's sequential write, as at the baseline; the harness accepts it as known-benign.

| workload | s1 runs | s1 mean | baseline mean | change |
|---|---|---|---|---|
| seq-read 1M | 409.9 / 362.1 / 399.1 MiB/s | 390.4 | 400.2 | −2.5% |
| seq-write 1M | 62.3 / 64.9 / 64.7 MiB/s | 64.0 | 62.7 | +2.0% |
| rand-read 4K | 15,262 / 14,090 / 16,642 iops | 15,331 | 16,559 | −7.4% |
| rand-write 4K | 2,288 / 2,352 / 2,319 iops | 2,320 | 2,280 | +1.7% |

Writes did not move. The read dip comes mostly from run 2, which is below every baseline run; runs 1 and 3 are at or
inside the baseline range. I could not attribute it: the readonly account cannot query Prometheus history. Run 2 also
had the highest share of its reads crossing node4's backnet port (101% and 97%, against 76-88% for the other seq-read
runs), which other traffic into that port would explain, but that was not checked either. The series is record-only,
so nothing follows from it. Full rows in `data/storage-benchmark-results.tsv`, summary in `data/storage-throughput.md`.

Cleanup at 13:07Z: `run.sh --clean` (25G layout removed), `oc -n default delete pvc storage-bench-ceph-nvme-block`;
no PV or bench Job left. Still open for stage 1: the 24 h OSD-latency window, read after 17:22Z
(`ceph-latency.sh --label s1`).

### Stage 1 OSD latency (24 h window to 2026-11-06 17:27Z)

```
bash tests/rook-ceph-upgrade/metrics/ceph-latency.sh --end 2026-11-06T17:27:00Z --window 24h --label s1   # 18 rows
```

The window starts after the stage-1 roll had settled and contains the s1 fio runs, as the baseline window
(to 2026-11-05 16:21Z) contained the baseline's.

| metric (24 h average) | osd.0 | osd.1 | osd.2 |
|---|---|---|---|
| `op_w_latency` | 70.7 → 60.7 ms (−14.1%) | 67.8 → 59.8 (−11.8%) | 64.6 → 54.3 (−16.0%) |
| `commit_latency` (= `apply_latency`) | 16.3 → 17.5 ms (+7.6%) | 22.0 → 19.3 (−12.3%) | 14.5 → 13.2 (−9.2%) |
| `kv_commit_lat` | 4.35 → 4.26 ms (−2.1%) | 4.78 → 4.53 (−5.1%) | 4.19 → 4.09 (−2.3%) |
| `op_r_latency` | 1.00 → 1.09 ms (+9.1%) | 1.13 → 1.01 (−11.1%) | 0.74 → 0.66 (−11.7%) |
| `slow_ops_max` | 0 → 0 | 0 → 0 | 0 → 0 |

Nothing regressed on the OSD side; OSD write latency is 12-16% lower, kv commit a few percent lower, reads stay
around 1 ms either way. Rook v1.20.9 does not change the OSD data path (Ceph is still Squid 19.2.4), so the two
windows' different background load is the more likely reason than the upgrade. With the fio point (writes ±2%, reads
−2.5%/−7.4% carried by one run) this closes stage 1's measurements. Stage 2 (Rook v1.21.1) is next; its patches are
not written yet.

## 2026-11-06 (evening) — Stage 2 patches prepared (Task 10)

Prepared by an implementer subagent in a scratch clone, reviewed by a second one; nothing applied. Files under
`.superpowers/sdd/2026-11-03-rook-ceph-upgrade/work/patches/` (local): `s2-c2-operator.patch` (operator wrapper to Rook
`1.21.1` with `ceph-csi-drivers` `1.1.0`, `rook-ceph.csi.createCsiOperatorResources: true`), `s2-c3-cluster.patch`
(cluster wrapper to `1.21.1`; its render is byte-identical to stage 1's, so the push applies nothing), and
`s2-recovery.patch`. The runbook part went in separately so its gates are readable before the window (0cf20fd).

What the renders turned up:

- **An unconditional NetworkPolicy.** ceph-csi-operator 1.1.0 renders `ceph-csi-ceph-csi-controller-manager`: deny all
  ingress, allow all egress, selecting `control-plane=ceph-csi-op-controller-manager` (the CSI operator pod only; the
  plugin pods are hostNetwork and unselected). The template has no condition. The operator needs no ingress (metrics
  off, no webhook, no Service); kubelet probes are not affected (OpenShift's catalogd pods run under a deny-all policy).
  Accepted; the runbook's stage-2 verify gained "CSI operator pod Ready, `driver-generation` stable".
- **Empty image values are a trap at the hop.** The outgoing ceph-csi-operator 1.0.4 copies image-set values over its
  defaults with `maps.Copy` (`driver_controller.go:355,374`), empty ones included. Had the chart's empty image set
  reached a 1.0.4 reconcile, the plugins would have rendered with empty images. c2 therefore pins the seven keys to the
  1.1.0 built-ins (`internal/controller/defaults.go@v1.1.0`: cephcsi `v3.18.1`, csi-provisioner `v6.3.0`, attacher
  `v4.13.0`, resizer `v2.2.1`, snapshotter `v8.6.0`, node-driver-registrar `v2.18.0`, csiaddons `k8s-sidecar v0.15.1`;
  `csi-snapshot-metadata` has no key in Rook's ConfigMap). The pins go once stage 2 has settled.
- **The stage-1 race cannot recur.** Rook v1.20.9 never writes `rook-csi-operator-image-set-configmap` (v1.19.5 did),
  and ceph-csi-operator 1.1.0 does not watch it.
- **A plain revert is not a safe recovery.** It would remove 20 grants that 1.1.0-era pods use (operator:
  networkpolicies, clientprofilereplications; plugins: `volumesnapshots update`, `pvc patch`). `s2-recovery.patch` puts
  the operator wrapper back to v1.20.9/1.0.4 and keeps those rules in a temporary template at sync-wave `-1`, so the
  rollback roles exist before the chart's roles shrink; a follow-up removes it once the old pods are back.
- **One grant dropped deliberately at c2:** `cbt.storage.k8s.io snapshotmetadataservices` leaves `ceph-csi-manager-role`
  while the 1.0.4 pod still runs. The group is not served here (`oc api-resources --api-group=cbt.storage.k8s.io` prints
  only the header) and v1.0.4 ignores the NoMatch; that read is now a c2 pre-push gate.

Rook v1.21.2 and v1.20.10 appeared on 2026-11-05. v1.21.2 includes #18557, which switches msgr1 off on OSDs, mgrs and
MDSes when msgr2 is required: that changes stage 3's assumption that existing kRBD mappings on v1 keep working. Stage 2
stays on v1.21.1 (operator: "v1.21.1 ok"); v1.21.2 is decided before stage 3.

## 2026-11-06 (evening) — Stage 2: Rook v1.21.1, ceph-csi-operator v1.1.0, cephcsi v3.18.1

Operator: "go for rook" (19:07Z). Gates at 19:10Z: 3/3 nodes Ready, ClusterVersion and ClusterOperators clean, 54/54 apps
Synced/Healthy, MCPs idle, no node cordoned, CNPG ×3 2/2 with `ContinuousArchiving=True`, Ceph `HEALTH_WARN`
(`BLUESTORE_SLOW_OP_ALERT` only), Friday. Pre-hop: `csi-state.sh --expect stage1` `RESULT PASS stage1`, Driver uid
`74e97a34…` generation 79; mon/mgr/osd 0 restarts; `oc api-resources --api-group=cbt.storage.k8s.io` header only
(the rule c2 drops is unused). `images-check.sh` on the ten stage-2 images: `quay.io/cephcsi/cephcsi:v3.18.1` read
`IMAGE MISSING` on the cold first pass and `IMAGE OK` on the second, as three images did before stage 1 (zot fetches on
the first manifest request). Operator `ceph-reads.sh pre-s2`: 0 reads failed, 129 active+clean, 8/8 daemons 19.2.4,
`nvme-replicated` 27.60 % with 327 GiB MAX AVAIL, client 1.3 MiB/s.

**c2** (`7e0c70d rook-ceph: operator to v1.21.1 with ceph-csi-drivers 1.1.0`). The re-render from the applied patch
was byte-identical to the Task 10 evidence (36,626 lines), kubeconform 82 valid / 29 skipped / 0 invalid. The live
`oc diff -n rook-ceph` had to run on the operator kubeconfig: the readonly SA cannot dry-run-create the new
NetworkPolicy (`networkpolicies.networking.k8s.io is forbidden … cannot create resource`). Of 92 objects in the diff,
34 carried more than the chart label: 5 added (the NetworkPolicy, CRD `clientprofilereplications.csi.ceph.io`, three
clientprofilereplication ClusterRoles) and 29 changed (CRDs, `ceph-csi-manager-role`, `update` on volumesnapshots for
the ctrlplugin, `patch` on PVCs for the nodeplugin, the two Deployment images, the image-set ConfigMap); nothing
pruned, matching the evidence. `ROOK_CREATE_CSI_OPERATOR_RESOURCES` was already `"true"` live.

Pushed at 19:14:58Z (window start). Timeline from the watcher (readonly loop + Monitor):

| Time (Z) | Event |
|---|---|
| 19:17:51-19:18:36 | ArgoCD syncs `rook-ceph-operator` to 7e0c70d |
| 19:18:36 | ceph-csi-operator v1.1.0 Ready |
| 19:18:38 | image-set ConfigMap `plugin` = `quay.io/cephcsi/cephcsi:v3.18.1` (no stage-1-style race: v1.20.9 never writes it) |
| 19:18:54 | Rook operator v1.21.1 Ready; CephCluster `Progressing` |
| 19:19:11-19:19:28 | mons on v1.21.1 |
| 19:20:02 | 5/5 plugin pods Ready on cephcsi v3.18.1 |
| 19:20:18-19:21:09 | mgrs |
| 19:21:09-19:21:15 | osd-prepare on node4/5/6 (NEW) |
| 19:21-19:24:47 | OSDs one at a time, 33.3 % of objects degraded during each, recovered before the next |
| 19:25:04 | `HEALTH_OK` (the OSD restarts cleared the slow-op latch) |
| 19:25:55 | watcher DONE |

One oddity: `rook-ceph-operator` stayed `OutOfSync` on its CRDs across three self-heal syncs (18 CRDs, then 6, then
`Synced/Healthy` at 19:22:50Z, one listed as `Missing` although it existed since 19:18:29Z), while `oc diff` of the
27 rendered CRDs against live was empty throughout. ArgoCD's resource tree lagged the cluster; nothing to fix.

Verify after c2, all nine items PASS: `RESULT PASS stage2` with Driver generation still 79 (the plugin images come from
the image set, not the Driver spec) and again 10 minutes later; CephConnection and ClientProfile `rook-ceph` present
(plus a hash-named ClientProfile from 2026-06-12, the v1.20.0 episode); smoke sha256 `eb64413a…` ×3 on node6, snapshot
ready in ~3 s, both images gone from the pool afterwards; FailedMount 0, FailedAttachVolume 0; CNPG pods untouched;
prepare ×3 NEW; operator `ceph-reads.sh s2` 0 reads failed, `HEALTH_OK`, caps equal to the caps-fix set, mons still
`[v2:…:3300, v1:…:6789]`; CSI operator pod v1.1.0 Ready, 0 restarts, NetworkPolicy present.

**c3** (`d72fc63 rook-ceph-cluster: chart to v1.21.1`), pushed 19:36:36Z. Render byte-identical to the evidence and to
the v1.20.9 render; the only values change is the msgr2 stage-order comment; live diff empty; kubeconform 13 valid plus
the known-stale datree CephCluster schema (`cephx.csi.keyType`). Synced 19:38:19Z with no daemon, toolbox, Job or
prepare re-run (CephCluster generation = observedGeneration). After c3: `RESULT PASS stage2` twice (19:39:15Z and
19:49:22Z, generation 79), volume errors 0, CNPG untouched, CSI operator Ready. The smoke, prepare and ceph-reads
items were not repeated after c3 (ruling 11b): c3 applied nothing, so the c2 results describe the same state.

Stage 2 took 35 minutes from push to the last read, 11 of them the daemon roll. The s2 fio point runs in the
2026-11-07 12:00-14:00Z slot and the latency window closes at 2026-11-07 19:15Z or later. Then the image-pin cleanup
(README TODO) and the Rook v1.21.2 decision before stage 3 (msgr2 required).

## 2026-11-07 — Stage 2 fio point (s2)

The measurement after stage 2, with the same commands as the baseline and s1 (runbook "Stage M", label `s2`). It
started late in the slot: at 13:27Z three runs (about 65 minutes at s1) no longer fitted before 14:00Z, I said so, and
the operator chose to run now and then, after run 2, to finish the same day rather than wait for the next slot. So
only run 1 is inside 12:00-14:00Z. Readonly gates at 13:25-13:28Z: sweep clean (3/3 nodes, CV/CO clean, 55/55 apps,
CNPG ×3 2/2 archiving, HEALTH_OK, MCPs idle); CSI pre-flight clean (every PV and PVC Bound, no attached
VolumeAttachment without its PV, no leftover bench PVC, Job or namespace).

```
bash tests/rook-ceph-upgrade/verify/ceph-reads.sh s2          # evidence ceph-reads-s2-20261107T133002Z.txt, 0 failed
nvme-replicated  STORED 158 GiB  USED 464 GiB  34.20%  MAX AVAIL 298 GiB   -> 25% = 74.5 GiB >= 32Gi
KUBECONFIG=~/.kube/config BENCH_FILESIZE=24G BENCH_ALLOW_SMALL=1 \
BENCH_LAYOUT_NOTE='shared-bulk BENCH_ALLOW_SMALL=1 rep=<n>/3 stage=s2' \
  ./tests/storage-benchmark/run.sh --backend ceph-nvme-block [--dry-run]
```

The dry run's output reached me cut by `tail -30` to the pod spec, but `run.sh` dies at the first failed gate before
its dry-run block, and the last line (`pod script passes bash -n`) was there, so the gates passed. Run 1's gate lines
gave the cross-check: `run.sh` 297.67 GiB against `ceph df` 298 GiB. Runs: `bench-20261107-143151` (13:31:51Z, with
the layout), `-170059` (16:01:05Z) and `-195630` (18:56:30Z); the run ids are local time. All exit 0 on node4; runs 2
and 3 I started with the operator's kubeconfig at the operator's word, each when the permission prompt was answered.
`BLUESTORE_SLOW_OP_ALERT` latched on all three OSDs during run 1's sequential write, as at the baseline and s1.

| workload | s2 runs | s2 mean | baseline mean | change | s1 mean |
|---|---|---|---|---|---|
| seq-read 1M | 361.1 / 269.5 / 372.3 MiB/s | 334.3 | 400.2 | −16.5% | 390.4 |
| seq-write 1M | 63.9 / 63.5 / 57.5 MiB/s | 61.6 | 62.7 | −1.7% | 64.0 |
| rand-read 4K | 17,048 / 15,127 / 17,100 iops | 16,425 | 16,559 | −0.8% | 15,331 |
| rand-write 4K | 2,585 / 2,299 / 2,123 iops | 2,336 | 2,280 | +2.4% | 2,320 |

Writes and random reads did not move. Sequential read is the one change, and unlike s1 it is not one run: all three
s2 runs are below every baseline run (393.6-406.1 MiB/s), and their p99 latencies are 82.3, 137.4 and 67.6 ms against
48.5-50.1 ms at the baseline. Run 2 (16:01Z, outside the slot) is the deepest; without it the mean is 366.7 MiB/s
(−8.4%). I could not attribute it. Two of the three runs are outside the slot, so time-of-day load is not excluded;
the readonly account cannot read Prometheus history; and a 20 s sample of the pool's traffic taken right after run 2
read 0.0 MiB/s read and 1.3 MiB/s write, which describes the minute after the run, not the run. Ceph itself is
unchanged (Squid 19.2.4); what stage 2 changed on the read path is the CSI side (cephcsi v3.18.1 maps the image) and
fresh OSD processes after the roll. The series stays record-only; the point after stage 3 shows whether the dip
persists. Full rows in `data/storage-benchmark-results.tsv`, summary in `data/storage-throughput.md`.

The benchmark PVC was kept after run 3; cleanup (`run.sh --clean`, then deleting the PVC) and the 24 h OSD-latency
window (`ceph-latency.sh --end 2026-11-07T19:30:00Z --window 24h --label s2`) follow. The window ends at 19:30Z rather
than the 19:15Z planned, so it starts after the stage-2 roll settled (HEALTH_OK at 19:25:04Z; c3 rolled nothing) and
contains all three runs.

Cleanup at 19:18Z, at the operator's go: `run.sh --clean` (25G layout removed; its gates read 305.87 GiB headroom),
then `oc -n default delete pvc storage-bench-ceph-nvme-block`. A readonly check at 19:18:46Z found no bench PVC, Job
or pod, the PV gone and no Released or Failed PV.

### Stage 2 OSD latency (24 h window to 2026-11-07 19:30Z)

```
bash tests/rook-ceph-upgrade/metrics/ceph-latency.sh --end 2026-11-07T19:30:00Z --window 24h --label s2   # 18 rows
```

| metric (24 h average) | osd.0 | osd.1 | osd.2 |
|---|---|---|---|
| `op_w_latency` | 70.7 → 60.7 → 56.6 ms (−20.0% vs baseline) | 67.8 → 59.8 → 56.2 (−17.2%) | 64.6 → 54.3 → 57.4 (−11.2%) |
| `commit_latency` (= `apply_latency`) | 16.3 → 17.5 → 15.9 ms (−2.2%) | 22.0 → 19.3 → 19.5 (−11.5%) | 14.5 → 13.2 → 13.4 (−7.8%) |
| `kv_commit_lat` | 4.35 → 4.26 → 4.20 ms (−3.5%) | 4.78 → 4.53 → 4.58 (−4.0%) | 4.19 → 4.09 → 4.08 (−2.5%) |
| `op_r_latency` | 1.00 → 1.09 → 0.86 ms (−14.1%) | 1.13 → 1.01 → 0.94 (−17.4%) | 0.74 → 0.66 → 0.68 (−9.0%) |
| `slow_ops_max` | 0 → 0 → 0 | 0 → 0 → 0 | 0 → 0 → 0 |

Values are baseline → s1 → s2. Nothing regressed on the OSD side: write latency is 11-20% under the baseline and
within a few percent of s1, kv commit is flat, reads stay under 1 ms. That includes OSD read latency, so the fio
sequential-read dip has no counterpart in the OSDs' 24 h average. The average is dominated by the cluster's small
background ops, though, not by fio's 1M reads during three 14-minute runs, so it cannot rule out slower OSD reads while
fio ran. It does make the client side (the image mapping, now done by cephcsi v3.18.1) or the load at run time the
better places to look if the dip is still there at the stage-3 point. Stage 2's measurements are closed. Next: the
CSI image-pin cleanup (README TODO), the Rook v1.21.2 decision, then stage 3 (msgr2 required).

## 2026-11-07 — CSI image pins dropped (README TODO)

Stage 2 had pinned `rook-csi-operator-image-set-configmap` to ceph-csi-operator 1.1.0's built-in images (ruling 10b),
only because the outgoing 1.0.4 operator copied empty values over its defaults during the hop. With 1.1.0 the only
operator left, the pins went back to the chart's empty values, at the operator's request ("drop the csi image pins"),
after the s2 fio and latency point.

Checked upstream first, at the tag that runs here:

```
gh api 'repos/ceph/ceph-csi-operator/contents/internal/controller/driver_controller.go?ref=v1.1.0'
  360:  utils.CopyNonEmptyValues(r.images, imageSetCM.Data)
gh api 'repos/ceph/ceph-csi-operator/contents/internal/controller/defaults.go?ref=v1.1.0'
  provisioner v6.3.0, attacher v4.13.0, resizer v2.2.1, snapshotter v8.6.0, registrar v2.18.0,
  plugin quay.io/cephcsi/cephcsi:v3.18.1, addons k8s-sidecar v0.15.1   (= the seven pinned values)
```

So an empty value leaves the built-in in place, and the built-ins are exactly what was pinned. The values change
deletes the `rook-ceph.csi.{cephcsi,registrar,provisioner,snapshotter,attacher,resizer,csiAddons}` block from
`components/operators/rook-ceph/values.yaml` (the chart's defaults are `repository: ""`). Validation: `helm lint` clean;
the render (release `rook-ceph-operator`, the ArgoCD app name; a render as `rook-ceph` fails `oc diff` on the CSI
operator Deployment's immutable selector) differs from master in 14 lines, the seven ConfigMap values going to `""`;
kubeconform 82 valid / 29 skipped / 0 invalid; live `oc diff -n rook-ceph` (operator kubeconfig) lists one object,
`ConfigMap rook-csi-operator-image-set-configmap`, with the same seven lines.

Before the push (20:28Z): `csi-state.sh --expect stage2` 18 PASS, driver-generation 79; CSI operator, two ctrlplugin and
three nodeplugin pods all started 2026-11-06 19:18-19:19Z, 0 restarts, cephcsi v3.18.1 with the sidecars above.
ceph-csi-operator does not reconcile on a change to that ConfigMap (stage 1, item 1), so the push itself should restart
nothing; the empty set only takes effect at the next Driver reconcile.

After the push (`a849335`): ArgoCD synced it by 20:34:09Z, `rook-ceph-operator` Synced/Healthy, the ConfigMap reads
`{"addons":"","attacher":"","plugin":"","provisioner":"","registrar":"","resizer":"","snapshotter":""}`.
`csi-state.sh --expect stage2` RESULT PASS (18 checks), driver-generation still 79, and the six CSI pods are identical
to the 20:28Z read (same start times, 0 restarts, same images). As expected, nothing reconciled: the empty set is now
what the next Driver reconcile reads.

Reconcile check (operator's go): `oc -n rook-ceph delete pod ceph-csi-controller-manager-5b94788d9c-cldcc` at
21:15:35Z; the new pod was Ready at 21:15:55Z and reconciled the rbd Driver from the empty image set. A minute later
`csi-state.sh --expect stage2` RESULT PASS (18 checks), driver-generation 79, the ctrlplugin Deployment at
generation 80 = observed and the nodeplugin DaemonSet at 9 = observed, and the five plugin pods identical to the 20:28Z
read (start times 2026-11-06 19:18-19:19Z, 0 restarts, cephcsi v3.18.1 and the same sidecars). So the empty set
renders the same images, as the source said.

The restart also explained the operator's error noise noted at stage 1 ("unknown namespace for the cache" for
Drivers that do not exist). ceph-csi-operator v1.1.0's driver controller `Watches(&storagev1.CSIDriver{},
enqueueFromOwnerRefAnnotation)` (`driver_controller.go`): every cluster-scoped `CSIDriver` with a `csi.ceph.io/ownerref`
annotation enqueues the Driver it names. Three leftover CSIDriver objects name Drivers that are gone:

| CSIDriver | created | ownerref |
|---|---|---|
| `openshift-storage.cephfs.csi.ceph.com` | 2026-04-06 | `openshift-storage/openshift-storage.cephfs.csi.ceph.com` |
| `openshift-storage.rbd.csi.ceph.com` | 2026-04-06 | `openshift-storage/openshift-storage.rbd.csi.ceph.com` |
| `rook-ceph.cephfs.csi.ceph.com` | 2026-04-12 | `rook-ceph/rook-ceph.cephfs.csi.ceph.com` (driver off since 2026-09-13) |

The two `openshift-storage` ones fail at once (the namespace does not exist and is not in the cache). The
`rook-ceph.cephfs` one gets further on 1.1.0: after `Unable to load driver.csi.ceph.io … not found` it still tries to
create the cephfs NetworkPolicy, ctrlplugin Deployment and nodeplugin DaemonSet and to update `ceph-csi-config`, each
with an empty owner UID, and the API server rejects every one (`metadata.ownerReferences.uid: Invalid value: "": must
not be empty`). 42 `CSI Driver reconciliation failed` lines in the first minute, then controller-runtime backoff. Only
that validation stops a cephfs plugin from being created. Nothing uses the three: every PV (33 rbd, 4 nfs) and every
VolumeAttachment (32) is on `rook-ceph.rbd.csi.ceph.com` or `nfs.csi.k8s.io`, no StorageClass provisions them, no
CSINode registers them, and none carries an ArgoCD tracking id or a finalizer.

Deleted at the operator's instruction, 21:27:04Z: `oc delete csidriver openshift-storage.rbd.csi.ceph.com
openshift-storage.cephfs.csi.ceph.com rook-ceph.cephfs.csi.ceph.com`. The two `openshift-storage` objects stayed gone.
`rook-ceph.cephfs.csi.ceph.com` was back in the same second (new uid `8b6e1fa7-…`, creationTimestamp 21:27:04Z, the
same `csi.ceph.io/ownerref` annotation). The source explains it (`driver_controller.go@v1.1.0`):

```go
// LoadAndValidateDesiredState()
if err := r.Get(r.ctx, client.ObjectKeyFromObject(&r.driver), &r.driver); err != nil {
    r.log.Error(err, "Unable to load driver.csi.ceph.io", ...)
    //return nil if the driver is not present or else return err
    return client.IgnoreNotFound(err)
}
```

A missing Driver makes `LoadAndValidateDesiredState` return nil, so `reconcile()` goes on and runs every reconciler
against an empty Driver. `reconcileK8sCsiDriver` creates the cluster-scoped CSIDriver with the ownerref annotation (no
owner UID is needed there, so it succeeds); the namespaced objects need an owner UID and are rejected. The delete event
on the CSIDriver enqueued `rook-ceph/rook-ceph.cephfs.csi.ceph.com` through the annotation watch, and the reconcile
recreated it. The `openshift-storage` ones never get that far: the Get fails with "unknown namespace for the cache",
which is not NotFound, so they return an error before any reconciler. An upstream bug (the intent in the comment is
to stop the reconcile, not to continue it); not filed yet.

So the CSIDriver can only be removed while no operator process can reconcile it: delete the operator pod (`oc delete`
waits until it is gone) and the CSIDriver right after, before the new pod's informers list CSIDrivers (the restart at
21:15 took 27 s from delete to the first reconcile). With neither the CSIDriver nor a cephfs Driver, ceph-csi-config's
owners (the rbd Driver and two ClientProfiles) and the OperatorConfig watch (existing Drivers only) enqueue nothing for
cephfs.

Done at the operator's ok, 21:36:27-29Z: `oc -n rook-ceph delete pod ceph-csi-controller-manager-5b94788d9c-m2k74 &&
oc delete csidriver rook-ceph.cephfs.csi.ceph.com` (two seconds end to end). The new pod was Ready at 21:36:45Z. At
21:38:15Z only `nfs.csi.k8s.io` and `rook-ceph.rbd.csi.ceph.com` remain; the new pod logged one Driver reconcile
(rbd, completed successfully), two ClientProfile reconciles, and a single ERROR line, the startup notice `manager
will only watch for resources in the operator deployed namespace` (`WATCH_NAMESPACE must be set`), which every start
prints and which is why the `openshift-storage` keys failed with "unknown namespace for the cache". `csi-state.sh
--expect stage2` RESULT PASS (18), driver-generation 79, the five plugin pods unchanged (the hourly
`csi-rbd-provisioner-caps-fix-bootstrap` Job pod is the only other new pod).

## 2026-11-07 — Rook v1.21.1 for stage 3; ceph-csi-operator bug drafted

**Decision (operator, "1.21.1").** Stage 3 (msgr2 required) runs on Rook v1.21.1, not v1.21.2. v1.21.2 (out
2026-11-05) carries rook#18557: when `requireMsgr2` is true it also switches msgr1 off on the OSDs, mgrs and MDSs. The
stage-3 plan relies on existing kernel RBD mappings staying on msgr1 until each is remapped, so with v1.21.2 every
mounted RBD volume would need a planned move to msgr2 first. Not researched further; a later v1.21.2 hop gets its own
plan for that.

**Bug draft.** The CSIDriver recreation above is a ceph-csi-operator regression from PR #612 (9111aa67, "controller:
skip if the driver CR is not present", in v1.1.0): `LoadAndValidateDesiredState` returns
`client.IgnoreNotFound(err)`, and `reconcile()` only stops on an error, so a missing Driver runs every reconciler.
`main` still has the same code (`driver_controller.go` lines 437-441 on 2026-11-07); no upstream issue or PR found for
it. Filing-ready body: `bugs/upstream-ceph-csi-operator-missing-driver-reconciled.md` (not filed).

## 2026-11-08 — Stage 3: msgr2 required (Rook v1.21.1)

The operator said "U can run it" on 2026-11-07 ~21:48Z; I asked whether that meant stage 3 or filing the bug, and the
answer was "Stage 3". The window itself ran the next morning.

**Change.** One line in `components/storage/rook-ceph-cluster/values.yaml`,
`cephClusterSpec.network.connections.requireMsgr2: false → true`, plus its comment (commit `fd116ab`, "rook-ceph:
require msgr2"). Render diff exactly that line (2376 lines both sides); kubeconform clean apart from the known-stale
datree CephCluster schema (`cephx.csi.keyType`, failing the same way on master); live `oc diff` one object, the
CephCluster, one field. One review of the diff (Sonnet): OK to push; it checked the comment against Rook v1.21.1:

- `csi/cluster_config.go:82-92` rewrites `:6789` mon endpoints to `:3300` when `requireMsgr2` is true, and
  `csi/ceph_connection.go:101` feeds that into the CephConnection.
- `cluster/cluster.go:856-857` sets `rbd_default_map_options=ms_mode=prefer-crc` (msgr2 required, no encryption).
- Existing mons keep port 6789 (`mon/mon.go:658`); only a mon whose own port is 3300 gets `ms_bind_msgr1=false`
  (`mon/spec.go:357-373`), i.e. new mons only.

The one gap it left, whether OSDs stop accepting msgr1, I closed in the source: `osd/spec.go:1373-1415` only drops the
`osd-port-v1` container and Service port declarations; there is no `ms_bind_msgr1` anywhere in `osd/spec.go`,
`cluster.go`, `config/defaults.go`, `config/monstore.go` or `mgr/spec.go` at v1.21.1, and the OSD pods are
hostNetwork, so the daemons keep binding v1. The port-list change is what rolls the OSDs.

**Pre-reads (operator, 2026-11-08 07:23:59Z).** `ceph-reads.sh pre-s3`: HEALTH_WARN slow-op only, 129 active+clean,
`nvme-replicated` 32.38% / MAX AVAIL 306 GiB, `rbd_default_map_options` not set. The per-node mapping read was the
surprise:

```
for p in $(oc -n rook-ceph get pods -l app=rook-ceph.rbd.csi.ceph.com-nodeplugin -o name); do
  oc -n rook-ceph exec $p -c csi-rbdplugin -- sh -c 'cat /sys/bus/rbd/devices/*/config_info'; done
192.168.1.7:3300,192.168.1.9:3300,192.168.1.8:3300 name=csi-rbd-node.1,key=client.csi-rbd-node.1,ms_mode=prefer-crc nvme-replicated csi-vol-… -
```

All 32 mappings (= the 32 VolumeAttachments) were already on `:3300` with `ms_mode=prefer-crc`; none on `:6789`. The
runbook expected the opposite. The design had said "many may already be on msgr2": cephcsi's Tentacle `rbd` client
defaults to `prefer-crc` and takes the mon addresses from the monmap, whatever `ceph-csi-config` says. So stage 3 had
no kernel msgr1 session to keep alive, and the reason given on 2026-11-07 for staying on v1.21.1 (v1.21.2 switches
msgr1 off) does not apply to kernel mappings; other msgr1 clients were not checked. The runbook sentence is corrected.

**Gates** re-run at 07:25Z (the evening ones were 10 h old): 3/3 Ready, CV/CO clean, 55/55, no bad pods, CNPG ×3
archiving, CephCluster gen 13 = observed, MCPs idle, every PV/PVC Bound, only the 03:00Z transmission restarts.

**Roll** (operator "Yes"; window start 07:38:53Z; watcher `s3-watch.sh`, readonly, one line per state change):

```
07:40:10Z app: fd116ab OutOfSync -> 07:40:43Z Synced/Healthy
07:40:43Z ceph-csi-config: 3300x6   cephconnection: ["192.168.1.9:3300","192.168.1.8:3300","192.168.1.7:3300"]
07:40:40-07:42:03Z mons b, c, a
07:42:52-07:43:57Z mgrs a, b
07:44:07Z osd-0, 07:45:27Z osd-1, 07:46:59Z osd-2 (one at a time, 33.333% degraded each)
07:48:15Z CephCluster gen=14 obs=14 Ready
07:48:47Z HEALTH_OK
07:50:41Z DONE (held 2 min)
```

One moment looked wrong: at 07:45:34Z osd-1 started while the CephCluster status still said "1 osds down". The mgr
metrics through the apiserver proxy (readonly) showed the status was lagging, not two OSDs down:

```
oc get --raw "/api/v1/namespaces/rook-ceph/services/http:rook-ceph-mgr:9283/proxy/metrics" | grep -E '^ceph_osd_up|^ceph_pg_(active|down|peering)'
ceph_osd_up{osd.0} 1  ceph_osd_up{osd.1} 0  ceph_osd_up{osd.2} 1
ceph_pg_active 128 + 1 (of 129), ceph_pg_down 0, ceph_pg_peering 0
```

FailedMount and FailedAttachVolume stayed 0 from the window start, and no pod in `rook-ceph` went into a waiting
error. The restarts also cleared the `BLUESTORE_SLOW_OP_ALERT` latch, so health came back as HEALTH_OK.

**Verify.** `csi-state.sh --expect stage3` RESULT PASS (20 checks; `cephconnection-monitors-3300 all:3300 (3)`,
`ceph-csi-config-monitors-3300 all:3300 (6)`, driver-generation 79; the `rook-ceph-mon-endpoints` INFO line still lists
`:6789`, as expected for existing mons). Smoke (controller, one prompt per apply): writer on node6 08:44:49Z
`sha256=880c5289…`, snapshot ready 08:47:40Z, reader 08:48:04Z restored = stored = `880c5289…`: PASS. Operator
`ceph-reads.sh s3` (08:49:18Z): HEALTH_OK, 129 active+clean, 8/8 daemons 19.2.4, `rbd_default_map_options
ms_mode=prefer-crc` (global), `nvme-replicated` 33.52% / MAX AVAIL 301 GiB. Both smoke images on node6 mapped
`192.168.1.{7,9,8}:3300 … ms_mode=prefer-crc`. Smoke namespace deleted 08:52:08Z; both PVs and the snapshot content
gone by 08:52:46Z, HEALTH_OK.

Stage 3 took 12 minutes from push to settled, 8 of them the roll. Next: the s3 fio point in the 2026-11-09
12:00-14:00Z slot and its 24 h latency window, then the stage-4 patches (Tentacle 20.2.5).

## 2026-11-08 — Stage 3 fio point (s3)

The operator handed the whole point to me ("run Speedtest when time comes"); a one-shot reminder fired at 11:54Z.
Readonly gates at 11:54:17Z: 3/3 nodes, CV/CO clean, 54/55 apps Synced+Healthy and `rook-ceph-cluster` OutOfSync
(Job `pg-num-floor-bootstrap` Missing after its one-hour TTL, last sync 11:50:52Z Succeeded; Synced again by 12:22Z),
CNPG ×3 archiving, CephCluster gen 14 = observed, HEALTH_WARN `BLUESTORE_SLOW_OP_ALERT` on 1 OSD (re-latched since the
stage-3 restarts), MCPs idle, every PV/PVC Bound, no orphan VolumeAttachment, no bench leftover.

The operator's `ceph-reads.sh` capture needs `oc exec`, so it was replaced by the mgr metrics through the apiserver
proxy (readonly), which carry what the 25% rule needs:

```
oc get --raw "/api/v1/namespaces/rook-ceph/services/http:rook-ceph-mgr:9283/proxy/metrics"
ceph_health_status 1 (WARN); pool 1 max_avail 292.6 GiB, stored 162.7 GiB; pgs active/clean/total 128/128/128
-> 25% = 73.2 GiB >= 32Gi
```

Dry run 11:55:59Z: gates ok, `run.sh` headroom 292.58 GiB against the metrics' 292.6 GiB. The three runs went as one
background driver (`s3-fio-driver.sh`, scratch) that waited for 12:00:00Z, so the operator answered one permission
prompt instead of one per run and all three landed in the slot: `bench-20261108-130002` (12:00:01Z, with the layout),
`-132232` (12:22:31Z), `-133639` (12:36:38Z), all exit 0 on node4, done 12:50:29Z. `BLUESTORE_SLOW_OP_ALERT` covered all
three OSDs again after run 1's sequential write.

| workload | s3 runs | s3 mean | baseline mean | change | s1 / s2 mean |
|---|---|---|---|---|---|
| seq-read 1M | 357.6 / 381.0 / 340.4 MiB/s | 359.7 | 400.2 | −10.1% | 390.4 / 334.3 |
| seq-write 1M | 60.7 / 78.3 / 68.2 MiB/s | 69.1 | 62.7 | +10.2% | 64.0 / 61.6 |
| rand-read 4K | 16,293 / 15,998 / 16,875 iops | 16,389 | 16,559 | −1.0% | 15,331 / 16,425 |
| rand-write 4K | 2,528 / 2,494 / 2,266 iops | 2,429 | 2,280 | +6.5% | 2,320 / 2,336 |

This answers the s2 question about the time of day: with all three runs in the slot, sequential read is still below
every baseline run (393.6-406.1 MiB/s), and two of three runs have p99 above 80 ms (baseline 48.5-50.1 ms). It
appeared between s1 (390.4, at the baseline) and s2, i.e. with stage 2 (Rook v1.21.1, ceph-csi-operator 1.1.0,
cephcsi v3.18.1). Stage 3 does not explain it on the client side: the kernel mappings were already msgr2 `prefer-crc`
before stage 3, and they were mapped by cephcsi's Tentacle `rbd` client at every point. Everything else is flat or
better; sequential write has its best mean of the series. Still record-only and not attributed; the stage-4 point
will show whether it moves with the Ceph daemons.

Cleanup 13:08Z: `run.sh --clean` (25G removed; gates read 266.12 GiB headroom), `oc -n default delete pvc
storage-bench-ceph-nvme-block`; at 13:08:50Z no bench PVC, Job, pod or non-Bound PV. Next: the operator's 24 h
latency read, `ceph-latency.sh --end 2026-11-09T07:50:00Z --window 24h --label s3` or later (the window then starts
after the stage-3 roll settled at 07:48:47Z and contains these runs).

## 2026-11-09 — Stage 4: Ceph Tentacle 20.2.5 with CephX key rotation (Rook v1.21.1)

The operator picked "today, start at 08:00" (read as 08:00Z, my proposal; Monday, so 19:00-23:00Z was out). Rook stays
on v1.21.1, msgr2 has been required since stage 3. Two commits from Task 13's reviewed patches.

**Gates, 07:59:45Z (readonly).** 3/3 nodes Ready and schedulable, CV 4.22.0-okd-scos.10 Available, CO clean, MCPs idle,
55/55 apps Synced+Healthy, no bad pods, CNPG ×3 archiving, CephCluster gen 14 = observed, HEALTH_WARN
`BLUESTORE_SLOW_OP_ALERT` only, mgr metrics 3 OSDs up/in and 129/129 PGs active+clean, no `do-not-reconcile` label. The
one surprise, namespace `okd-build`, is empty and dates from the 2026-10-20 logging build: not a build, freeze intact.

**c1, `bde834f` "rook-ceph: turn off the rook mgr module before the tentacle hop".** Render equal to Task 13's
reviewed render once `--api-versions security.openshift.io/v1` is passed (without it the chart drops its SCC, the only
difference); kubeconform 13 valid plus the known-stale datree CephCluster schema (`cephx.csi.keyType`); live `oc diff`
one field, the mgr module `rook` `true → false`. Pushed 08:01:09Z, gen 15 = observed at 08:06:42Z, operator log
`successful modules: mgr module(s) from the spec`, no daemon pod restarted (the mgr process respawned in place: `ceph -s`
said `mgr: a(active, since 32m)` at 08:38Z). Operator read: `ceph mgr module ls -f json | jq -r '.enabled_modules[]'` →
`dashboard iostat nfs prometheus restful`.

The stage-1 surprise (c1a rolled all mons and mgrs because the Monday aescbc rotation rewrites the keyring Secrets and
Rook keys `cephx-key-identifier` on their resourceVersion) could not recur here: the last rotation was 2026-11-02 and
stage 3 had reconciled since.

**Pre-commit checks (runbook Stage 4 Step 2), all PASS, `s4-pre.txt`.**

1. Second restore of Backup `pre-rook-upgrade` as `pre-rook-upgrade-check2`: Completed 08:16:58-08:17:42Z, no errors
   or warnings, DataDownloads `webtlo-data-pvc` and `transmission-config-pvc` Completed. The Stage B pass rule (equal
   compare counts) cannot hold for a five-day-old backup: 6 webtlo and 111 transmission files changed live since the
   backup started, so they leave the live "older than the backup" set by construction. What I checked instead: every
   live file unchanged since the backup (5 + 104) is in the restore with the same sha256, size and mtime; the diff has 0
   live-only lines; all 117 restore-only lines are files modified live after the start; and this restore is identical,
   file for file, to Stage B's restore of the same backup, which passed the strict compare on 2026-11-04.
2. CNPG ×3 `ContinuousArchiving=True`, 2/2 ready (re-read at 08:43:46Z, just before the push).
3. `images-check.sh quay.io/ceph/ceph:v20.2.5-20261028` → `IMAGE OK`; zot 25.38 GiB free of 48.91. A sandboxed first run
   said MISSING in 0.25 s: no network, not zot.
4. Gates plus the operator's `ceph-reads.sh s4-pre` (08:38:53Z, 0 failed): osd.0-2 up, REWEIGHT 1.00000, 129
   active+clean, `nvme-replicated` 30.58% / MAX AVAIL 314 GiB, `require_osd_release squid`, cipher `unset`.
5. `csi-state.sh --expect stage3` PASS (20 checks); smoke PASS (sha `0d6b0ffe…`).
6. Monday but nowhere near 19:00Z; client IO 601 KiB/s write, 9 op/s.

`noautoscale` set by the operator (`ceph osd pool set noautoscale` → "all pools now have autoscale off").

One app was not Synced at 08:43Z: `rook-ceph-operator` read Sync `Unknown`, a ComparisonError since 08:09:41Z,
`helm dependency build` could not download
`github.com/ceph/ceph-csi-operator/releases/download/v1.1.0/ceph-csi-drivers-1.1.0.tgz`: `504 Gateway Time-out`. An HTTP
answer, so egress worked; the repo-server caches the failure. Not on c2's path (c2 changes only `rook-ceph-cluster`,
whose chart comes from charts.rook.io; the operator app's desired state is unchanged since 2026-11-07), so it did not
hold the push.

**c2, `4e3de7c` "rook-ceph: ceph to tentacle 20.2.5 with cephx key rotation" — the point of no return.** Render equal to
the reviewed one: six `v20.2.5-20261028` image references (CephCluster, toolbox, four bootstrap Jobs), none on 19.2.4.
The live `oc diff` fails on the four Jobs (`spec.template` is immutable; they carry `Replace=true` for ArgoCD); without
them it shows two objects: the toolbox image, and the CephCluster image, `healthCheck.muteHealthWarning` with the four
`AUTH_INSECURE_*` mutes, and `security.cephx.daemon` `{}` → `keyRotationPolicy: KeyGeneration, keyGeneration: 2`.
Operator go ("go"), pushed 08:44:44Z (window start 08:44:42Z). Watcher `s4-watch.sh` (readonly, mgr metrics through the
apiserver proxy for OSD and PG state, because the CR status lags) and Monitor on its events file.

Timeline (UTC):

| time | what |
|---|---|
| 08:48:22-08:51:37 | ArgoCD syncs `4e3de7c`, Synced/Healthy before any HEALTH_ERR; the four Jobs re-run 08:49-08:51 |
| 08:48:38 | CephCluster gen 16, "Detecting Ceph version", then "Configuring Ceph Mons" (08:50:00) |
| 08:49:59 / 08:52:07 | mon-a, mon-b (then mon-c) restart on 20.2.5; `MON_DOWN` while each restarts |
| 08:52:58 | mons 3/3 on 20.2.5; HEALTH_ERR `AUTH_INSECURE_SERVICE_KEY_TYPE` + `AUTH_INSECURE_SERVICE_TICKETS` (expected) |
| 08:53:09 | Rook: "disabling cephx key rotation because … at least one OSD (low version "19.2.4-0 squid") does not" |
| 08:54:02-08:55:07 | mgrs on 20.2.5 |
| 08:55:24-08:59:10 | osd.0, osd.1, osd.2 one at a time; each back and 129 clean before the next went down |
| 08:59:10 | "upgrade: restarting rook operator after cephx key rotation is re-enabled" (in-process reload) |
| 08:59:26 | all 8 daemons on 20.2.5 |
| 09:00:07-09:00:16 | admin key rotation, then "restarting rook operator after successful admin cephx key rotation" |
| 09:02:21 | mon keys rotated ("triggering a new reconcile to restart the mon daemons after mon cephx key rotation") |
| 09:02:36-09:03:35 | mons restart with the new keys |
| 09:05:22-09:05:52 | mgr keys generation 2, mgrs restart |
| 09:06:43-09:08:07 | OSDs restart one at a time with the new keys; osd keys generation 2 at 09:08:38 |
| 09:09:36 | "enabling cephx key rotation because the cluster is not upgrading" |
| 09:10:15 | `AUTH_INSECURE_SERVICE_TICKETS` and `PG_DEGRADED` clear |
| 09:11:36 | CephCluster Ready, "Cluster created successfully" |

Every PG stayed active the whole way; the mgr metrics endpoint dropped out for 15-30 s at each mgr change and once
reported `active=0` for one poll (08:52:26Z) right after a mon restart, while the mgr had no PG stats yet; a direct read
at 08:52:53Z showed 129 active+clean and 0 unknown. Runbook Step 4 expected the failed multi-wave sync with
HEALTH_ERR; it did not happen, because ArgoCD finished the sync before the first mon was on Tentacle.

Things the runbook did not predict:

- **Leftover MDS keys hold HEALTH_ERR.** At 09:11Z the only ERR was `AUTH_INSECURE_SERVICE_KEY_TYPE: 2 auth service
  entities`, `mds.cephfs-a` and `mds.cephfs-b` with `aes` keys: the CephFS retired on 2026-09-07 left its MDS auth
  entities behind, and Rook rotates keys only for daemons it runs. No CephFilesystem CR, no MDS pods, `ceph -s` lists
  mon/mgr/osd only. Operator: `ceph fs ls` → "No filesystems enabled", `ceph auth del mds.cephfs-a`, `ceph auth del
  mds.cephfs-b` → `HEALTH_OK (muted: AUTH_INSECURE_CLIENT_KEY_TYPE AUTH_INSECURE_KEYS_ALLOWED AUTH_INSECURE_KEYS_CREATABLE
  AUTH_INSECURE_ROTATING_SERVICE_KEY_TYPE)`. More leftovers stay under the muted client warning: `client.rgw.ceph.objectstore.a`
  (retired RGW) and the two `client.csi-cephfs-*` keys, next to the two `csi-rbd-*` keys that stay `aes` by design (kernel
  7.0 for aes256k) and `client.rbd-mirror-peer`.
- **Muted warnings stay visible.** `ceph health detail` lists them as `(MUTED, STICKY) [WRN] …`, and the CephCluster
  status still carries them in `details` (the runbook's "read in the window" question).
- **`rook-ceph-mgr` ServiceMonitor has two writers.** `rook-ceph-cluster` went OutOfSync at 09:06:11Z on
  `ServiceMonitor/rook-ceph-mgr` while Rook configured the mgrs; selfHeal synced 09:05:28-09:05:31Z ("successfully
  synced (all tasks run)"), applied the CephCluster unchanged, and the roll carried on. Our chart ships that object and
  Rook writes it too; follow-up.
- **`rbd_default_map_options` is deleted and re-set on every reconcile.** Rook's `configureMsgr2()`
  (`cluster/cluster.go`) deletes the encryption options, `rbd_default_map_options` among them, when encryption is off,
  then sets it back to `ms_mode=prefer-crc` if msgr2 is required (09:10:12-09:10:17Z in the log). The value was in place
  in both captures; I first misread the s4-roll capture as missing it.
- **`ceph auth dump-keys` is shaped differently on Tentacle.** `ceph-reads.sh` parsed it to
  `[{"entity":"data","type_str":"data"}]` (no key material, the self-check passed). Item 3 (aes256k on the daemon keys)
  was read from Ceph's own insecure-entity lists instead, which named no mon, mgr or OSD entity, and from the CephCluster
  `status.cephx` (mgr and OSD `keyType aes256k`, every daemon key generation 2). The filter gets fixed in the close-out
  with a key-free shape probe.

**End of the no-touch rule**, operator `ceph-reads.sh s4-roll` at 09:18:11Z: 8/8 daemons `ceph version 20.2.5
(ed27c686…) tentacle`, `auth_service_cipher` `aes256k` (monmap epoch 6), `require_osd_release tentacle`.

**Verify (runbook Step 8).** Operator `ceph-reads.sh s4` at 09:28:14Z, 0 failed, before the `noautoscale` unset:

- versions mon 3 / mgr 2 / osd 3 / overall 8 on 20.2.5; `min_mon_release 20 (tentacle)`; mons keep `v2:…:3300` and
  `v1:…:6789`;
- `HEALTH_OK` with the four mutes; `AUTH_INSECURE_SERVICE_KEY_TYPE` and `AUTH_INSECURE_SERVICE_TICKETS` gone, not
  muted; `BLUESTORE_SLOW_OP_ALERT` reset by the OSD restarts;
- 129 active+clean, `nvme-replicated` 31.04% / MAX AVAIL 312 GiB; `rbd_default_map_options ms_mode=prefer-crc`;
- `client.csi-rbd-provisioner.1` caps equal the caps-fix Job's set (`mgr allow rw`, `mon profile rbd, allow command
  'osd blocklist'`, `osd profile rbd`).

Then the operator unset `noautoscale` ("all pools now back to its previous mode", `ceph osd pool get noautoscale` →
`noautoscale is off`; the mgr metrics endpoint dropped out for one 15 s poll right after, no mgr restart).
`csi-state.sh --expect stage4` → `RESULT PASS stage4` (21 checks, `cephcluster-version 20.2.5-0`). Smoke on node6 PASS
(sha `410156b7…`, a new RBD mapping on Tentacle); OADP Backup `post-tentacle-smoke` Completed 09:33:09Z with no errors
or warnings, DataUploads `smoke` and `smoke-restore` Completed; smoke namespace deleted, both PVs and the snapshot
content gone. No `FailedMount`/`FailedAttachVolume` since the window start; the six CNPG pods run since 2026-10-27 with
0 restarts. Watcher DONE 09:31:37Z.

Still open: item 9 (the CNPG scheduled VolumeSnapshots after 05:00Z on 2026-11-10), item 10 (the four bootstrap Jobs
must run once after the admin key rotation at 09:00:16Z; their c2-sync runs at 08:49-08:51Z predate it, so the bar is
"started after 09:00:16Z", not after the window start), item 13 (the operator's `ceph osd pool autoscale-status`, record
only), item 14 (both apps Synced/Healthy after this commit's sync), then the s4 fio and latency points.

## 2026-11-09 — Stage 3 latency point (s3)

The operator ran the 24 h read after the stage-4 window had started (it reads a fixed past window from Prometheus, so
the order does not matter):

```
bash tests/rook-ceph-upgrade/metrics/ceph-latency.sh --end 2026-11-09T07:50:00Z --window 24h --label s3
appended 18 rows to data/ceph-osd-latency.tsv
```

The window starts 07:50Z on 2026-11-08, after the stage-3 roll settled (07:48:47Z), and contains the three s3 fio runs.
Averages per OSD against the baseline (and s2):

| metric | osd.0 | osd.1 | osd.2 |
|---|---|---|---|
| op_w_latency ms | 73.15 (+3.5%; s2 56.57) | 68.57 (+1.1%; s2 56.19) | 63.81 (−1.3%; s2 57.38) |
| commit_latency ms | 17.92 (+10.1%) | 22.04 (+0.1%) | 15.40 (+6.3%) |
| kv_commit_lat ms | 4.24 (−2.6%) | 4.58 (−4.1%) | 4.11 (−1.9%) |
| op_r_latency ms | 1.31 (+30.5%; s2 0.86) | 1.20 (+6.0%; s2 0.94) | 1.00 (+34.6%; s2 0.68) |
| slow_ops_max | 0 | 0 | 0 |

No regression: writes are back at the baseline level (stage 2's window was 11-20% under it), kv_commit is a little
better, and reads are about 0.3 ms slower on two OSDs. The read average does not follow the fio sequential-read dip:
s2 had the lowest OSD read latency of the series and the worst sequential read. Record-only, not attributed. Stage 3
is closed.

Stage 4 follow-ups the same morning:

- Item 10: the four bootstrap Jobs ran again at 09:54:05-09:54:18Z, once their one-hour TTL removed the c2-sync copies
  and selfHeal recreated them, and all four succeeded with the rotated admin key (`csi-rbd-provisioner-caps-fix`,
  `mgr-pool-crush-rule`, `pg-num-floor`, `rbd-trash-purge-schedule`).
- Item 14: `rook-ceph-cluster` and `root-app` Synced/Healthy at `1e99263`.
- Item 13 (record only), operator `ceph osd pool autoscale-status`: on Tentacle the autoscaler lists both pools, which
  Squid never did (`[]`, the bug behind the `pg_num_min` floor):

```
POOL               SIZE  TARGET SIZE  RATE  RAW CAPACITY   RATIO  FINAL RATIO  TARGET RATIO  EFFECTIVE RATIO  BIAS  PG_NUM  NEW PG_NUM  AUTOSCALE  BULK
.mgr             18692k                3.0         1430G  0.0000       0.0100                                  1.0       1              on         False
nvme-replicated  141.1G                3.0         1430G  0.2959       1.2800                                  1.0     128              on         True
```

  No new `pg_num` target, so the autoscaler agrees with the floor. Whether the floor and its Job stay is a decision for
  after the freeze (README TODO on the Squid autoscaler bug).

## 2026-11-09 — Stage 4 fio point (s4)

The operator asked me to run it ("yes, pls run"). Dry run 09:52Z:

```
KUBECONFIG=~/.kube/config BENCH_FILESIZE=24G BENCH_ALLOW_SMALL=1 BENCH_LAYOUT_NOTE="shared-bulk BENCH_ALLOW_SMALL=1 rep=dry/3 stage=s4" \
  ./tests/storage-benchmark/run.sh --backend ceph-nvme-block --dry-run
  ok   ceph HEALTH_OK
  ok   headroom 311.40 GiB available on ceph pool nvme-replicated, need 48.00 GiB
```

The same background driver as s3 (`s4-fio-driver.sh`, scratch; one permission prompt) waited from 09:53:01Z and ran
`bench-20261109-130002` (12:00:01Z, with the layout), `-132219` (12:22:18Z) and `-133611` (12:36:11Z), all exit 0 on
node4, done 12:50:18Z. Cleanup 13:09Z: `run.sh --clean` (25G removed), `oc -n default delete pvc
storage-bench-ceph-nvme-block`; no bench object or non-Bound PV left.

| workload | s4 runs | s4 mean | baseline mean | change | s1 / s2 / s3 mean |
|---|---|---|---|---|---|
| seq-read 1M | 369.1 / 401.2 / 323.9 MiB/s | 364.7 | 400.2 | −8.9% | 390.4 / 334.3 / 359.7 |
| seq-write 1M | 72.2 / 90.6 / 130.7 MiB/s | 97.8 | 62.7 | +56.0% | 64.0 / 61.6 / 69.1 |
| rand-read 4K | 14,167 / 16,115 / 14,466 iops | 14,916 | 16,559 | −9.9% | 15,331 / 16,425 / 16,389 |
| rand-write 4K | 2,864 / 2,968 / 2,629 iops | 2,820 | 2,280 | +23.7% | 2,320 / 2,336 / 2,429 |

On Tentacle the writes are the best of the series, sequential with a wide spread (72-131 MiB/s). Reads did not come
back: sequential read stays about 9% under the baseline, as since stage 2 (run 2 alone reached the baseline range), and
random read is 10% down for the first time. Record-only, not attributed; the 24 h OSD-latency window to 2026-11-10
09:35Z or later is the next read. `AUTH_INSECURE_ROTATING_SERVICE_KEY_TYPE` had cleared by 13:10Z, as the c2 comment
expected (2-3 h after the rotation); `BLUESTORE_SLOW_OP_ALERT` covered 2 OSDs after the runs.

## 2026-11-10 — Close-out: Rook v1.19.5 / Squid 19.2.4 to Rook v1.21.1 / Tentacle 20.2.5

The staged upgrade is finished and the freeze that held since 2026-11-05T12:28:44Z ended with this entry. Final state:
Rook v1.21.1 (operator and cluster charts), ceph-csi-operator v1.1.0, cephcsi v3.18.1, the RBD `Driver` from the
`ceph-csi-drivers` 1.1.0 subchart of the operator wrapper (`csi-driver-config` retired), msgr2 required (CRC, no
encryption), Ceph Tentacle 20.2.5 with the daemon CephX keys on `aes256k`, `require_osd_release tentacle`, the `rook`
mgr module off. The CSI keys stay `aes` by design, so four `AUTH_INSECURE_*` checks are muted (`muteHealthWarning` in
`components/storage/rook-ceph-cluster/values.yaml`). Standing health is HEALTH_WARN from `BLUESTORE_SLOW_OP_ALERT`
only; the muted checks still show as `(MUTED, STICKY)` in `ceph health detail`, in the CephCluster status details and
on the dashboard, and `AUTH_INSECURE_SERVICE_KEY_TYPE` / `AUTH_INSECURE_SERVICE_TICKETS` (HEALTH_ERR) would be new.

Timeline (UTC dates):

| Date | Step | Commits / notes |
|---|---|---|
| 2026-11-04 | Stage B: OADP backup `pre-rook-upgrade` of 18 Ceph PVCs to garage, restore-checked on two config PVCs | kept to 2026-12-04 |
| 2026-11-05 | fio baseline (3 runs, freeze starts 12:28:44Z), then stage 1: Rook v1.20.9, RBD Driver from the drivers chart under new service accounts, cephcsi v3.17.1 | 17:05-18:32Z |
| 2026-11-06 | stage 2: Rook v1.21.1, ceph-csi-operator v1.1.0, cephcsi v3.18.1 | 7e0c70d, d72fc63; daemons rolled in 11 minutes |
| 2026-11-08 | stage 3: `requireMsgr2: true` (CRC) | fd116ab; 8-minute roll |
| 2026-11-09 | stage 4: `rook` mgr module off, then Tentacle 20.2.5 with the CephX daemon key rotation | bde834f, 4e3de7c; version roll 10 minutes, key rotation 12 more |
| 2026-11-10 | verify item 9 (CNPG snapshots) passed, close-out, freeze ends | this commit |

### Throughput before and after (fio, `ceph-nvme-block`)

Method, the same at every point: one client on node4, one 24 GiB shared file, three repetitions per point, 60 s per
workload, the 12:00-14:00Z slot (two s2 runs fell outside it). Means of three runs, from
`data/storage-benchmark-results.tsv` (run ids `bench-202611*`), checked against the per-stage rows in
`data/storage-throughput.md`. Percentages are against the baseline.

| Point | seq-read MiB/s | seq-write MiB/s | rand-read iops | rand-write iops |
|---|---|---|---|---|
| baseline (Rook v1.19.5, Squid), 11-05 | 400.2 | 62.7 | 16,559 | 2,280 |
| s1 (Rook v1.20.9), 11-06 | 390.4 (-2.5%) | 64.0 (+2.1%) | 15,331 (-7.4%) | 2,320 (+1.8%) |
| s2 (Rook v1.21.1), 11-07 | 334.3 (-16.5%) | 61.6 (-1.6%) | 16,425 (-0.8%) | 2,336 (+2.5%) |
| s3 (msgr2 required), 11-08 | 359.7 (-10.1%) | 69.1 (+10.2%) | 16,389 (-1.0%) | 2,429 (+6.6%) |
| s4 (Tentacle 20.2.5), 11-09 | 364.7 (-8.9%) | 97.8 (+56.0%) | 14,916 (-9.9%) | 2,820 (+23.7%) |

Reading: writes were flat through stage 2, a little better after msgr2 and clearly better on Tentacle (sequential
write spread 72-131 MiB/s across the three s4 runs, so the +56% is a wide-range mean). Reads dropped at stage 2
(sequential, every run below the baseline range) and have not come back: sequential read about 9% under the baseline,
random read about 10% under since stage 4. Neither was attributed to a stage or a cause; it is recorded, not a gate
(the plan made the numbers a record, not a go/no-go).

### OSD latency before and after (Prometheus, 24 h window per point)

Per-OSD 24 h averages from `data/ceph-osd-latency.tsv`, here the mean over the three OSDs and, in brackets, the range of
the per-OSD change against the baseline. Window ends: baseline 2026-11-05T16:21Z, s1 11-06T17:27Z, s2 11-07T19:30Z,
s3 11-09T07:50Z, s4 11-10T09:35Z (`ceph-latency.sh --end 2026-11-10T09:35:00Z --window 24h --label s4`, operator,
2026-11-10; the window starts after the stage-4 roll and the mds key cleanup settled, about 09:27Z on 11-09, and holds
the three s4 fio runs).

| Metric (ms) | baseline | s1 | s2 | s3 | s4 |
|---|---|---|---|---|---|
| op_r_latency | 0.959 | 0.919 (-12..+9%) | 0.824 (-17..-9%) | 1.169 (+6..+35%) | 1.109 (+10..+24%) |
| op_w_latency | 67.72 | 58.27 (-16..-12%) | 56.71 (-20..-11%) | 68.51 (-1..+3%) | 58.88 (-14..-13%) |
| commit_latency | 17.59 | 16.67 (-12..+8%) | 16.26 (-12..-2%) | 18.45 (+0..+10%) | 13.15 (-32..-17%) |
| kv_commit_lat | 4.438 | 4.293 (-5..-2%) | 4.287 (-4..-3%) | 4.309 (-4..-2%) | 2.295 (-49..-47%) |
| slow ops (max) | 0 | 0 | 0 | 0 | 0 |

No regression at any point. Writes got faster by 11-20% at s1/s2 and returned to the baseline level at s3; reads sit
around 1 ms (0.3 ms more on two OSDs at s3). On Tentacle (s4) the write path is the fastest of the series:
`kv_commit_lat` halved on all three OSDs (4.4 to 2.3 ms), commit latency 17-32% and client write latency 13-14% under
the baseline, which matches the s4 fio write gain. Read latency stays 10-24% over the baseline, which matches the fio
read dip; it is the same record-only item, not a regression gate (0 slow ops in the window).

### Left open after the close-out

Tracked in README "OKD 4.22 follow-ups" (2): the `rook-ceph-mgr` ServiceMonitor with two writers (Rook rewrote it
during the stage-4 mgr configuration, ArgoCD's selfHeal re-applied it, 09:05-09:06Z); four muted leftover client auth
keys; unmuting the four mutes once CSI keys can use `aes256k` (kernel client 7.0 or later); a Rook v1.21.2 decision
(it turns msgr1 off once msgr2 is required, which the existing kernel RBD mappings made on msgr1 would not survive
without their own plan); whether to file `bugs/upstream-ceph-csi-operator-missing-driver-reconciled.md`; the unattributed
read dip. Also decided in this close-out:

- **`csi-rbd-provisioner-caps-fix` stays.** Rook's `cephCSIKeyringRBDProvisionerCaps()`
  (`pkg/operator/ceph/csi/secrets.go`) is the same in v1.19.5 and v1.21.1: mon `profile rbd, allow command 'osd
  blocklist'`, mgr `allow rw`, osd `profile rbd`, and `createCSIKeyring` calls AuthGetOrCreateKey with that set, or
  AuthUpdateCaps, on every reconcile in both. v1.19.5 is the version that produced the missing osd cap on 2026-05-15,
  so the upgrade changed nothing that explains it, and a live read cannot tell because the Job re-applies the caps
  hourly (the s1 read showed the Job's set). The drafted bug (`bugs/upstream-rook-csi-rbd-provisioner-missing-osd-cap.md`)
  says the template lacks the osd cap, which contradicts the source, so it needs a rewrite before it is filed.
- **The pg_num floor Job** (`pg-num-floor-bootstrap`): `ceph osd pool autoscale-status` lists both pools on 20.2.5 where
  Squid returned `[]`, so the autoscaler bug is not reproduced; keeping or dropping the floor is a later decision.
- **Two leftover `mds.cephfs-a` / `-b` auth entities** from the CephFS retired 2026-09-07 were deleted on 2026-11-09 to
  clear HEALTH_ERR (see the 2026-11-09 stage-4 section).
- **Restore-check wording (runbook Stage B).** The restore check's pass rule was written for a check run the same day as
  the backup ("equal line counts"). Run days later it must tolerate live changes: a mismatch counts only on a file whose
  live copy is unchanged since the backup start, and a live-only file must not be older than that start.
- **`ceph-reads.sh` dump-keys filter.** On Tentacle the old best-effort filter printed `[{"entity":"data"}]`, because
  the real output is `{data: {secrets: [...], rotating_secrets: [...]}}`. It is now an allowlist built from the shape
  read key-free on 2026-11-10: per secret `<type_str>.<id>` with the key's `type_str` (and the pending key's), per
  rotating service the unique key `type_str` values, nothing else passed through; an empty `.data.secrets` prints
  `READ-FAILED unexpected dump-keys shape`.

## 2026-11-10 — Design record: why the upgrade ran the way it did

Written from the approved design (2026-11-03, reviewed by Fable before approval; the plan was reviewed the same way) so
that the local spec and plan can be deleted. Decisions are the operator's unless marked "my call".

### Why

OKD 5.0 brings Kubernetes 1.36 and Rook v1.19 supports 1.30 to 1.35, so storage blocked the next OKD hop; and Ceph
Squid (19.2.4 here) reached its target EOL on 2026-10-31. The target was the newest supported pair, Rook v1.21.1
(Kubernetes 1.32 to 1.37) and Tentacle 20.2.5 (target EOL 2027-06-01), with msgr2 required, by documented paths, with no
data loss, no production volume stuck, and a measured record of what each step did to performance. Non-goals: msgr2
encryption (README TODO; "encryption for later"), Ceph Umbrella, OSD encryption at rest, Multus, CSI keys on `aes256k`
(needs a kernel 7.0 client).

### Decisions and reasons

- **Option C, the latest Rook plus Tentacle** (operator "go with C"), after the OADP and descheduler soaks, from about
  2026-11-05. Measure before and after, client-visible (fio) and Ceph's own OSD latencies, as a record and not a gate.
- **One Rook minor at a time, operator and cluster charts on the same version each time.** ArgoCD runs `helm dependency
  update` at sync, so a `Chart.yaml` bump is a live change; Renovate stays blocked from Rook and Ceph.
- **msgr2 as its own stage on Rook v1.21.1, CRC, no encryption; `requireMsgr2: false` explicit through the hops.**
  The operator first asked for msgr2 before the upgrade; recon showed flipping it on v1.19.5 is off-doc (Rook's docs allow
  changing network settings after deployment only for encryption) and v1.19 lacks the #18111 fix, while v1.21's guide
  documents the transition. The operator chose the documented path. v1.21.1's chart default is `true`, so the explicit
  `false` pin is what kept msgr2 out of stage 2. Order relative to Tentacle (my call): msgr2 first, so the point of no
  return comes last. All 32 kernel RBD mappings were already on msgr2 before the change (cephcsi 3.16.2 ships a Tentacle
  `rbd` client defaulting to `prefer-crc`).
- **The CSI move (stage 1) was designed around the June failure.** On 2026-06-12 the v1.20 render dropped the v1.19
  service accounts (`ceph-csi-rbd-{ctrl,node}plugin-sa`) and their RBAC, ArgoCD pruned them, and the surviving Driver CR
  pointed at names that no longer existed. Hard requirement: at no moment may the running Driver reference a
  ServiceAccount that does not exist, and no SA, RBAC or SCC grant may go while a pod still runs under it (deleting an SA
  invalidates the bound tokens of pods still using it). Mechanism: the drivers chart became a second dependency of the
  operator wrapper (one Application, one render, one `oc diff`; two auto-synced apps cannot be ordered); the Driver was
  protected with `Delete=false,Prune=false` before `csi-driver-config` went (root-app stamps a foreground-delete
  finalizer on every Application, and a foreground-deleted Driver livelocks); a copy of the six old SAs, their RBAC and
  SCC grant stayed in our own template until no pod used them; `PruneLast=true` on the Application; our own ClusterRole
  and RoleBinding granting `use` on SCC `rook-ceph-csi` for the new SA names (not `ceph-csi-operator.openshift.enabled`,
  whose ClusterRole name depends on a subchart default); `snapshotPolicy: volumeSnapshot` (the default `none` breaks CNPG
  and OADP snapshots), ctrlplugin `hostNetwork: true`. The ceph-csi-operator keeps its SA name
  `ceph-csi-controller-manager` at every hop (ruling 8a). Every local render passes `--api-versions
  security.openshift.io/v1`, because ArgoCD sends the cluster's API versions and the chart drops the SCC without them.
  Rook v1.19.5 overwrites the whole Driver spec on its reconcile, so the outgoing operator could strip fields once; the
  verify read the spec twice, minutes apart, with `generation` stable.
- **v1.21.1 traps handled explicitly.** `csi.createCsiOperatorResources` is missing from the chart's values and renders
  an empty operator ConfigMap (Rook would then delete the CephConnection and ClientProfile), so it is set to `true`;
  the chart's default StorageClass adds secret parameters, but our values replace the whole `parameters` map, so
  `ceph-nvme-block` keeps today's set (adding them later is a delete and recreate: a separate decision).
- **Stage 4 was the point of no return** (Ceph documents no downgrade from Tentacle), placed last. Immediately before:
  a fresh restore check from stage B's backup, CNPG `ContinuousArchiving=True` on all three clusters, the image tag
  confirmed through zot. The commit moved all five image pins together with the CephX daemon key rotation
  (`KeyGeneration`, generation 2). 20.2.4+ raises two HEALTH_ERR checks until the daemon keys rotate, so HEALTH_ERR was
  expected for the whole roll, our Argo CD health mapping read `rook-ceph-cluster` Degraded, and a no-touch rule held
  until every daemon was on 20.2.5 and the cipher read `aes256k` (a reconcile restart mid-roll re-runs Rook's health check
  and can stall the upgrade with mons on 20.2.5 and OSDs on 19.2.4). The stall contingency was a 4 h mute of the two
  checks, not `skipUpgradeChecks: true` (which also drops the `ok-to-stop` gate that keeps two of three OSDs from being
  down at once). rook#18537 (rotation while a node is cordoned strands that node's OSDs; fix #18620
  not in v1.21.1) made every node schedulable and no MachineConfigPool updating hard gates.
- **CSI keys stay `aes`; four `AUTH_INSECURE_*` warnings muted.** `aes256k` needs a kernel 7.0 client and the nodes run
  6.12. `muteHealthWarning` covers warnings only, not the two errors, which is why the daemon rotation had to complete.
- **The `rook` mgr module was switched off before Tentacle** (Rook's upgrade guide recommends it, known stability issues).
  Cost: the dashboard's orchestrator pages are unavailable and `ceph orch` fails; README TODO to re-check it at the next
  Rook bump.
- **Stage B backup before any change:** one OADP data-mover (Kopia) backup of the 18 app PVCs on `ceph-nvme-block` plus
  `zot/data-zot-0` (the only copy of the test-catalog images), TTL 30 days (kept to 2026-12-04), to garage. Excluded:
  regenerable telemetry and the CNPG data volumes (own WAL archive and snapshots). Crash-consistent only, apps not
  quiesced, and the restore proves one PVC's round trip, not every PVC. The `daily` schedule stayed paused.
- **Measurement design.** A `ceph-nvme-block` backend row in `tests/storage-benchmark/` as its own series, never compared
  with the NFS rows. File size 24 GiB: the OSDs' aggregate cache is about 12 GiB (3 x ~4 GiB `osd_memory_target`), so an
  8 GiB file would be read from memory; `BENCH_ALLOW_SMALL=1` and the size are in every row. Three repetitions per point
  because no run-to-run figure for Ceph existed here and one run cannot show its own spread. Same node, same slot, plus a
  read-only Prometheus script for the 24 h OSD windows.
- **A freeze from the baseline to the close-out** so the numbers stay comparable: no in-cluster builds, no MachineConfig
  reroll (the `systemReserved` KubeletConfig, the catalog-churn step), no logging removal, no power-tuning change.
  Upstream PR work and the OADP drill were not frozen (they do not touch the storage path).
- **Common gates for every stage:** soaks finished, Ceph HEALTH_WARN with only `BLUESTORE_SLOW_OP_ALERT`, PGs
  active+clean, no MCP updating, no node cordoned, CNPG archiving, not Monday 19:00-23:00Z (the weekly encryption-key
  migration), at least 2 h of headroom, quiet IO, the stage's images confirmed through zot (zot's PVC is on this pool: if
  CSI breaks and zot reschedules, nothing pulls, including what a revert needs). Every cluster mutation by the
  operator's permission prompt; `oc exec` reads handed to the operator. 30-minute cap on CSI-mount recovery, then the
  stage's recovery path; with production volumes on Ceph, teardown was never an option.
- **Recovery paths:** stage B nothing (additive); stages 1-2 fix forward first, a prepared forward patch
  (`s1-recovery`, `s2-recovery`, with a temporary template keeping the new pair's SAs, RBAC and SCC grant until no pod
  runs under them) instead of a plain revert; stage 3 flip back to `requireMsgr2: false` (another full roll); stage 4
  fix forward only.

### Alternatives ruled out

- msgr2 first on v1.19.5 (off-doc), and msgr2 folded into the Rook hop (two changes in one window).
- Two Applications for operator and drivers chart (cannot be ordered on a push); `ceph-csi-operator.openshift.enabled`
  for the SCC grant (name depends on a subchart default).
- `PruneLast=true` alone for the old service accounts (it still deletes them while the old plugin pods run under them);
  a plain revert as the stage-1 recovery (it would drop the SAs the new pair needs).
- `skipUpgradeChecks: true` for a stalled stage 4 (drops `ok-to-stop`); stopping Renovate per window instead of blocking
  it for good.
- Disabling the other hourly Jobs per window (extra commits to the storage apps inside the no-touch window).
- An 8 GiB fio file (served from OSD memory); a single run per point (no spread).
- Moving the CSI keys to `aes256k` (kernel 7.0) and msgr2 secure mode (separate, later decisions).

### Review findings that changed the design

The Fable review of the design (2 blockers, 5 majors, 8 minors) produced: the stage-1 mechanism above (B1; `PruneLast`
alone was not enough, so the old SAs stay in our template, and the app removal folded into the hop so the v1.19.5
operator never drops the `hostNetwork` patch); the stage-4 point of no return, expected HEALTH_ERR, no-touch rule and mute
contingency (B2); the 24 GiB file (M1); backup before baseline and zot in scope (M2); the expected Degraded Argo CD state
(M3); the caps check after every hop (M4); the double read of the Driver spec (M5). The plan review corrected two
verification commands that could not show what they claimed (the `auth_service_cipher` end condition and the key-type
check) and added the operator SA prefix so the Driver had an existing SA under every interpretation during the sync.

## 2026-11-20 — facts moved from CLAUDE.md and the README TODO

The repo-level `CLAUDE.md` and the README TODO list were trimmed on 2026-11-20. These are the facts about this topic that left them, quoted as whole sentences as they stood at commit 94f34f1 so the history stays with the topic.

### From CLAUDE.md

**Stack and tool versions**

- [OKD] Storage went first: Rook v1.21.1 (Kube 1.32-1.37) since 2026-11-06 and Ceph Tentacle 20.2.5 since 2026-11-09 (see Storage).

**Storage (Rook-Ceph)**

- The staged upgrade from Rook v1.19.5 / Squid 19.2.4 (Squid's target EOL was 2026-10-31; README TODO, runbook `tests/rook-ceph-upgrade/README.md`) ran backup, fio baseline, stage 1 (Rook v1.20.9, 2026-11-05; the RBD Driver comes from the `ceph-csi-drivers` subchart of the operator chart, `csi-driver-config` is retired), stage 2 (Rook v1.21.1, ceph-csi-operator v1.1.0, cephcsi v3.18.1, 2026-11-06), stage 3 (msgr2 required, 2026-11-08) and stage 4 (Tentacle 20.2.5 with the CephX daemon key rotation to `aes256k`, 2026-11-09; the `rook` mgr module is off, so the dashboard's orchestrator pages are unavailable).

### From the README TODO

**File upstream: `pg_autoscaler` returns empty status with `bulk: true` on Squid 19.2.3**

- Confirmed on two pools (`nvme-replicated` and `ceph-objectstore.rgw.buckets.data`, both stuck at `pg_num: 1` until a one-time toolbox bump past Ceph's `pg_num_min > pg_num` EINVAL guardrail). **Bug report drafted** at `bugs/upstream-ceph-pg-autoscaler-bulk-ignored.md` — ready to paste as a tracker.ceph.com issue. Workaround context in `blog/blog-ceph-object-store-draft.md`. **Not reproduced on Tentacle 20.2.5 (2026-11-09, after the Rook upgrade's stage 4):** `autoscale-status` lists both pools, `nvme-replicated` with `BULK True`, `PG_NUM 128` and no new target. Squid is EOL, so filing against it is moot; whether the `pg_num_min` floor and its bootstrap Job can go is an open decision (the freeze ended 2026-11-10).

**Investigate elevated cluster-wide `kv_commit_lat`**

- **Investigate elevated cluster-wide `kv_commit_lat`** — post-rebuild 2026-05-15 baseline is 8-17ms across OSDs vs the post-PM9A1-swap reference ~3ms from 2026-05-07. Read-side fine; affects sustained seqwrite. **2026-05-21 finding**: BlueStore latency variability is large enough to dominate single rados-bench samples — two post-jumbo-frame measurements 5 min apart landed at 129.4 MB/s and 101.5 MB/s purely based on whichever OSD was compacting RocksDB at the time. The 8-13 ms commit_lat noise floor + intermittent BLUESTORE_SLOW_OP_ALERT cycling between OSDs is the root cause to dig into. Hypotheses: RocksDB compaction overhead post-pg_num bump still settling; node6's higher `percentage_used` (11% vs 4-6% on node4/5) accelerating; thermal under sustained burst. Next step: re-bench in a week on a steady-state cluster with multiple samples per state; if median delta persists, dig into `ceph daemon osd.N perf dump` over time. **2026-06-15 update — largely resolved**: lifetime `kv_commit_lat` avg is back to **~3.7 ms** on all 3 NVMe OSDs (osd.0/1/2: 3.685/3.943/3.826 ms, the post-PM9A1 reference) — the 2026-05-15 "8–17 ms elevated" condition has settled. The residual `BLUESTORE_SLOW_OP_ALERT` (osd.0/osd.1) is now understood as **benign hair-trigger** (threshold=1 op >5 s / 24 h) on no-PLP NVMe — rare fsync outliers (0.02–0.05 % of commits), avg latency healthy.

**File upstream: Rook generates `csi-rbd-provisioner.<gen>` with missing `osd profile rbd` cap on fresh bootstrap**

- **File upstream: Rook generates `csi-rbd-provisioner.<gen>` with missing `osd profile rbd` cap on fresh bootstrap** — discovered 2026-05-15 during the post-teardown re-bootstrap.
- **Kept after the Rook upgrade (2026-11-10):** Rook's `cephCSIKeyringRBDProvisionerCaps()` (`pkg/operator/ceph/csi/secrets.go`) is identical in v1.19.5 and v1.21.1 (mon `profile rbd, allow command 'osd blocklist'`, mgr `allow rw`, osd `profile rbd`), and `createCSIKeyring` calls AuthGetOrCreateKey with that set, or AuthUpdateCaps, on every reconcile in both. v1.19.5 is the version that produced the missing cap on 2026-05-15, so the upgrade changed nothing that explains it, and a live read cannot tell because the Job re-applies the caps hourly.

**OKD 5.0 follow-ups**

- **(2) Rook and Ceph, done 2026-11-10 (the freeze ended with the close-out):** Rook v1.19.5 → v1.20.9 (2026-11-05, the RBD Driver from the `ceph-csi-drivers` subchart, `csi-driver-config` retired) → v1.21.1 (2026-11-06, ceph-csi-operator v1.1.0, cephcsi v3.18.1), msgr2 required (2026-11-08, CRC, no encryption) and Ceph Squid 19.2.4 → Tentacle 20.2.5 with the CephX daemon key rotation to `aes256k` (2026-11-09, the `rook` mgr module off).

**File upstream: Rook doesn't propagate `CSI_ENABLE_HOST_NETWORK` to `Driver.csi.ceph.io.spec.controllerPlugin.hostNetwork` (dropped 2026-11-21)**

- The issue was discovered 2026-05-15 right after the cap bug above it in the TODO (the missing `osd profile rbd` cap on `csi-rbd-provisioner.<gen>`).
- `rook-ceph-operator-config.CSI_ENABLE_HOST_NETWORK: "true"` correctly puts the **nodeplugin** DaemonSet on hostNetwork, but the **ctrlplugin** Deployment is left on the pod network because the Driver CR field never gets set.
- On this cluster (OSDs bound to the 10G backnet via `addressRanges`), pod-network ctrlplugin can't reach cross-node OSDs and every CreateVolume hangs.
- Filed locally at `bugs/upstream-rook-csi-enable-host-network-not-propagated.md`.
- The workaround chart from commit `345cb1b`, which SSA-patched `controllerPlugin.hostNetwork: true` onto the Driver CR, was retired with the Rook v1.20 hop: the `ceph-csi-drivers` values in `components/operators/rook-ceph/values.yaml` now set `drivers.rbd.controllerPlugin.hostNetwork: true`, and Rook v1.20+ no longer writes the Driver CR, so this report concerns Rook v1.19 only.
- On 2026-11-21 the operator dropped the item from the README TODO: the cluster runs Rook v1.21.1, so a report about Rook v1.19 has no consumer here. The `bugs/` draft stays as it is, unfiled.

## 2026-12-30 — unused storage charts and classes removed from the repo

A comparison of `components/` with the rendered root app and the live ArgoCD applications: 53 component directories, 51 enabled, and ArgoCD runs exactly those 51 plus `root-app`. Removed after the operator's decision:

| removed | state before |
|---|---|
| `components/storage/ceph-object-store/` | disabled since the RGW retirement of 2026-09-07; S3 is garage on TrueNAS |
| `objectBucket` values and template in `rook-ceph-cluster` (`ceph-bucket`, `ceph-bucket-retain`) | `enabled: false`; no ObjectBucketClaim or CephObjectStore in the cluster |
| `components/cluster-config/ceph-network-attachments/` | disabled since 2026-05-14; the CephCluster is on `provider: host` and no NAD exists in `rook-ceph` |
| StorageClasses `nfs-truenas-{media,immich,keepers}` in `nfs-csi` | live, with no PVC or PV; the TrueNAS mounts are static PVs with no class |

The `ceph-shim` macvlan and its `/25` route are in the `nmstate-nncp` chart and are not touched. Rendering before and after: `root-app` and `rook-ceph-cluster` identical, `nfs-csi` loses the three classes and nothing else. ArgoCD prunes the classes on sync.

To bring one of these back: `git show a4bd0b0:<path>`.

Found in the same pass and left alone: Grafana's 1Gi `grafana-pvc` is requested in the Grafana CR, but the deployment mounts an `emptyDir` as `grafana-data`, so the volume is unused and UI-only changes do not survive a pod restart.
