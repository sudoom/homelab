# CloudNativePG on OKD: a shared Postgres layer for the homelab

A handful of apps queued for the homelab need Postgres — Immich is the obvious near-term one, with Forgejo, Wallabag, Mastodon-flavored things and so on likely to follow. The lazy path is "let each app's chart bundle its own Postgres." That's fine for one or two apps, but it fragments backups, upgrades, monitoring, and credential handling. CloudNativePG (CNPG) is the operator-driven alternative: one Postgres operator across the cluster, one `Cluster` CR per app, each with its own data, users, backups, and lifecycle.

## Why CNPG over the bundled-Postgres path

Three concrete things you stop fragmenting:

1. **Upgrades.** When a CVE drops or a minor version goes EOL, you don't have to bump every app chart and pray each app's bundled Postgres has been kept current by its maintainers. You bump the operator (or a `Cluster.spec.imageName`) and CNPG handles the rolling switchover.
2. **Backups.** Operator-driven WAL archiving + base backups to S3-compatible storage, with point-in-time recovery, all declared in the `Cluster` CR. No more per-app `pg_dump` cronjobs that you forget to monitor.
3. **Credentials.** CNPG generates per-cluster admin/app secrets automatically. Each app references the right Secret name; no manual secret creation, no cross-pollination.

The cost is one more operator running at idle. Worth it if you have ≥2 apps that need Postgres; arguably worth it for one if you expect more.

## The "use the bundled chart" pushback

Worth addressing because it's the path of least resistance:

- Immich's official Helm chart has a `postgres:` block that brings up a single Postgres pod. Quick to deploy, no operator. But: no automated backups, no PITR, no painless upgrade story, and when the second app shows up you're now running two flavors of "single Postgres pod with no operator."
- The "we don't have many apps yet" argument assumes app count stays low. In practice it doesn't.

CNPG is a small upfront investment that pays back the moment app #2 needs Postgres.

## Operator-only first

Shipped in this commit: the operator's OLM Subscription and nothing else. No `Cluster` CRs, no per-app Postgres pods. This is deliberate:

- The operator at idle is cheap (controller pod ~150Mi, watches CRDs, does nothing without a Cluster spec).
- CRDs become available immediately for apps to declare against.
- We don't end up with a half-finished test cluster nobody uses.

Chart layout matches the `cert-manager`, `nmstate`, `rook-ceph`, and `grafana` operator charts — `Namespace + OperatorGroup + Subscription` only:

```
components/operators/cnpg/
├── Chart.yaml
├── values.yaml
└── templates/
    └── operator.yaml
```

## Catalog and channel choice

CNPG is published as the package `cloudnative-pg`. Two things to get right in the Subscription, both of which I got wrong on the first commit:

### Channel: `stable-v1`, not `stable-v1.24`

Initial values had `channel: stable-v1.24` — a guess based on the upstream CNPG release line (1.24 is the current minor at time of writing). Wrong. The packagemanifest only exposes a single channel, `stable-v1`:

```
$ oc get packagemanifest -n openshift-marketplace cloudnative-pg \
    -o jsonpath='{.status.channels[*].name}{"\n"}{.status.defaultChannel}{"\n"}'
stable-v1
stable-v1
```

OLM doesn't subscribe to a minor version; it subscribes to the release stream. Within `stable-v1`, OLM resolves to whatever the catalog currently bundles (today, `cloudnative-pg.v1.29.0` — see "Rollout" below).

### CatalogSource: `operatorhubio-catalog`, not `community-operators`

This was the more interesting mistake. The first Subscription had:

```yaml
spec:
  source: community-operators
  sourceNamespace: openshift-marketplace
```

…because that's the catalog name I expected, by analogy with cert-manager (which lives in the `okderators` catalog). The Subscription resolved with this error:

```
no operators found in package cloudnative-pg in the catalog referenced
by subscription cloudnative-pg
```

The CSV never got created, the operator never installed, and the InstallPlan stayed empty. The fix is to ask the packagemanifest *which catalog* it actually came from:

```
$ oc get packagemanifest -n openshift-marketplace cloudnative-pg \
    -o jsonpath='{.status.catalogSource}{"\n"}'
operatorhubio-catalog
```

Two CatalogSources are wired into this cluster — `community-operators` and `operatorhubio-catalog`. Both are populated from upstream OperatorHub.io but they're different bundles maintained on slightly different schedules, and not every package shows up in both. CNPG is in `operatorhubio-catalog` but not `community-operators`.

Fixed in commit `9c0133b` by setting `source: operatorhubio-catalog`. After that, OLM resolved the InstallPlan within seconds.

Lesson, sharper than the channel one: the `oc get packagemanifest <pkg> -o jsonpath='{.status.catalogSource}'` query is the source of truth for which CatalogSource to point a Subscription at. Don't infer it from analogy with another operator. The OperatorHub UI in the OKD console hides this distinction; the YAML doesn't.

## OperatorGroup: cluster-scoped

`OperatorGroup` with empty `spec: {}`. That's the cluster-scoped install mode — the operator watches all namespaces, so any future app's `Cluster` CR works regardless of which namespace it's in. Same shape as the `cert-manager` install.

## Per-app pattern (deferred until first app)

When the first app onboards (Immich is queued, blocked on CephFS + the PNY swap), the pattern looks like this in the app's chart:

```yaml
apiVersion: postgresql.cnpg.io/v1
kind: Cluster
metadata:
  name: immich-pg
  namespace: immich
spec:
  instances: 1                      # see the HA discussion below
  storage:
    storageClass: ceph-nvme-block
    size: 20Gi
  monitoring:
    enablePodMonitor: true          # auto-creates PodMonitor for UWM Prometheus
  bootstrap:
    initdb:
      database: immich
      owner: immich
  # backup: ... (wire barmanObjectStore at first-cluster time — see below)
```

CNPG creates the StatefulSet, generates the user/admin Secrets, and exposes `<name>-rw` (primary) / `<name>-ro` (replicas) Services. The app references `<name>-app` for the application credentials.

## HA: why `instances: 1` for now

CNPG defaults to `instances: 3` for HA (primary + 2 replicas, automatic failover). For a 3-OSD homelab cluster this is overkill:

- Each replica = a full Postgres pod = ~256–512Mi resident memory at idle, more under load.
- 3 apps × 3 replicas × ~400Mi = ~3.6Gi just for Postgres replicas.
- The actual durability story is already good: Ceph 3-way replication of the underlying RBD volumes means a node loss doesn't lose data.

So: `instances: 1` per cluster, lean on Ceph for durability. The trade-off is RTO — when a Postgres pod dies, the app is down until a new pod attaches the PVC (typically 30–60s on Ceph RBD with `csi.storage.k8s.io/fstype: ext4`). Acceptable for homelab apps.

If a workload turns up where 30–60s of downtime per pod kill is too much, that specific Cluster gets `instances: 2` and CNPG will run a synchronous standby. Not a global decision.

## Backup story: barmanObjectStore against the in-cluster RGW

CNPG's killer feature is WAL archiving + base backup to S3-compatible storage with PITR. The `CephObjectStore` shipped 2026-05-01 (see `blog-ceph-object-store-draft.md`), so the first CNPG `Cluster` can wire `barmanObjectStore` directly — no `pg_dump`-to-PVC interim needed.

Pattern for the first cluster:

```yaml
spec:
  backup:
    barmanObjectStore:
      destinationPath: s3://backups/immich-pg
      endpointURL: https://s3.apps.okd.sudops.pl
      s3Credentials:
        accessKeyId: { name: cnpg-s3-creds, key: accessKey }
        secretAccessKey: { name: cnpg-s3-creds, key: secretKey }
      wal:
        compression: gzip
    retentionPolicy: "30d"
```

The S3 keys ride in a `CephObjectStoreUser` (one per cluster, scoped to its own bucket prefix), then a small ObjectBucketClaim → SealedSecret pipeline lands the access keys in the cluster's namespace. Same pattern Loki uses; reuse the existing secret-translator approach in `components/cluster-config/logging-stack/`.

## Grafana dashboard

Wired up the official CNPG dashboard (`grafanaCom.id: 20417`) into `grafana-config` so the operator's metrics view is ready the moment a Cluster comes up with `monitoring.enablePodMonitor: true`. Until then it paints empty — there's no Cluster pod to scrape, so no postgres-side metrics in Prometheus.

The operator-controller's own metrics (reconcile counts, errors) aren't auto-scraped by user-workload-monitoring today — would need either a `PodMonitor` matching the operator deployment in `cnpg-system` or a label flip on the namespace. Skipped for now; operator-level metrics are not the interesting thing — per-cluster Postgres metrics are.

## Validation

```bash
$ helm lint components/operators/cnpg/
1 chart(s) linted, 0 chart(s) failed

$ helm template cnpg-operator components/operators/cnpg/ -n cnpg-system \
    -f components/operators/cnpg/values.yaml | \
  kubeconform -strict -ignore-missing-schemas \
    -schema-location default \
    -schema-location 'https://raw.githubusercontent.com/datreeio/CRDs-catalog/main/{{.Group}}/{{.ResourceKind}}_{{.ResourceAPIVersion}}.json'
                              <- silent, all kinds OK
```

Post-deploy verification (after the catalog/channel fixes landed):

```
$ oc get subscription -n cnpg-system cloudnative-pg \
    -o jsonpath='{.status.state}{"  "}{.status.currentCSV}{"\n"}'
AtLatestKnown  cloudnative-pg.v1.29.0

$ oc get csv -n cnpg-system cloudnative-pg.v1.29.0 \
    -o jsonpath='{.status.phase}{"\n"}'
Succeeded

$ oc get deploy -n cnpg-system cnpg-controller-manager
NAME                      READY   UP-TO-DATE   AVAILABLE   AGE
cnpg-controller-manager   1/1     1            1           19m

$ oc get crds | grep cnpg.io
backups.postgresql.cnpg.io
clusterimagecatalogs.postgresql.cnpg.io
clusters.postgresql.cnpg.io
databases.postgresql.cnpg.io
failoverquorums.postgresql.cnpg.io
imagecatalogs.postgresql.cnpg.io
poolers.postgresql.cnpg.io
publications.postgresql.cnpg.io
scheduledbackups.postgresql.cnpg.io
subscriptions.postgresql.cnpg.io
```

All ten CRDs present, controller running, CSV `Succeeded`. The cluster is now ready for the first `Cluster` CR — Immich's, when CephFS lands and the PNY swap completes.

## Rollout interference: pi-hole DNS rate-limit

Worth noting because it cost about ten minutes of staring at "stuck" Argo apps before realizing the apps weren't stuck — Argo's repo-server couldn't resolve `github.com`. Pi-hole at `192.168.1.12` (still authoritative for `cluster.local` until technitium migration) periodically rate-limits DNS queries from cluster nodes and starts returning SERVFAIL to bursty clients. The repo-server was logging `lookup github.com on 172.30.0.10:53: server misbehaving`.

Not a CNPG problem; it's the recurring pi-hole rate-limit issue documented in `blog-pihole-draft.md`. Workaround: wait it out (rate-limit window resets after a couple minutes). Long-term fix is the technitium migration, which retires the 192.168.1.12 box. Cross-referenced here only because if a future me pulls up this draft after a similar rollout that "didn't sync," the pi-hole DNS path is the second thing to check after the catalog source.

## Open follow-ups

- **First app onboarding (Immich)**: queued behind CephFS + PNY swap. The CNPG operator is already a noun; Immich just declares against it.
- **Backup target**: `CephObjectStore` is live (shipped 2026-05-01). First `Cluster` ships with `barmanObjectStore` pointing at a per-cluster bucket on the existing RGW; no PVC-dump interim.
- **Operator metrics scraping**: not done. Low priority; revisit if reconcile latency or error rates ever need investigating.
- **Cluster sizing defaults**: keep `instances: 1` as the default for all apps; bump only the specific Cluster where 30–60s of downtime per pod kill matters.

## 2026-05-18 — `barmanObjectStore` for `media-postgres` (continuous WAL + daily base)

Wired CNPG's barman-based backup pipeline to the existing `ceph-objectstore` RGW. Pattern is per the "Backup target" open follow-up above — per-cluster bucket on the RGW, daily base + continuous WAL.

### Why now

Three .NET servarrs (Sonarr/Radarr/Prowlarr) are now using the shared `media-postgres` Cluster (Pattern A: one Cluster, one user, multiple DBs). Schemas are reproducible from the apps if needed, but the **app-level config** (indexers, profiles, history, queue) lives inside Postgres for the v4+ servarrs. Losing the cluster meant manual re-onboarding of every servarr. Cheap to wire; high return.

### Design pivot vs the Loki precedent

LokiStack consumes credentials from a bundled-shape Secret (`endpoint` + `bucketnames` + `access_key_id` + `access_key_secret` + `region` as five keys in one Secret). That's why `components/cluster-config/logging-stack/` ships a secret-translator Job — translate the OBC controller's auto-Secret (`AWS_ACCESS_KEY_ID` + `AWS_SECRET_ACCESS_KEY`) into the LokiStack-shaped Secret.

CNPG's `barmanObjectStore.s3Credentials` is different: it references **individual keys by name** in any Secret:

```yaml
s3Credentials:
  accessKeyId:
    name: <secret-name>
    key: AWS_ACCESS_KEY_ID
  secretAccessKey:
    name: <secret-name>
    key: AWS_SECRET_ACCESS_KEY
```

So the OBC's auto-Secret works directly — no translator needed. Saves a chart-internal Job + RBAC + 60 lines. The plumbing is just OBC → wait for binding → Cluster CR references the auto-Secret.

### Bucket-name pinning

barman wants the bucket name baked into `destinationPath` as a static string (`s3://<bucket>/`). The Loki OBC uses `generateBucketName: loki` and the bucket comes out as `loki-<random-suffix>` — fine because Loki reads the actual bucket name from the OBC's ConfigMap at runtime. CNPG can't do that — `destinationPath` is a literal in the spec.

Fix: OBC uses `bucketName: media-postgres-backups` (pinned, deterministic). lib-bucket-provisioner honors `bucketName` and creates that exact bucket. The Cluster CR then references `s3://media-postgres-backups/` directly. If a second CNPG cluster ships later, it gets its own OBC + its own bucket; `serverName` (set to the cluster name) keeps the in-bucket prefix distinct if we ever decide to share.

### `ceph-bucket-retain` StorageClass added

Spotted a footgun while wiring this: `ceph-bucket` SC has `reclaimPolicy: Delete`. If the OBC ever gets pruned (ArgoCD selfHeal on a removed manifest, accidental `oc delete`, etc.), **the bucket and every byte in it gets wiped**. For Loki logs that's fine — the data is regeneratable. For DB backups that's the difference between "I have backups" and "I had backups."

Added a sibling SC `ceph-bucket-retain` with `reclaimPolicy: Retain` in `components/storage/rook-ceph-cluster/templates/object-bucket-storageclass.yaml`, gated on `objectBucket.retainStorageClassName`. The CNPG OBC uses it. Trade-off: if the OBC needs to be recreated, the leftover `ObjectBucket` in Released state needs manual cleanup (force-clear finalizers; same pattern as the teardown procedure in CLAUDE.md). Acceptable cost for the safety.

Loki's OBC is untouched — still on `ceph-bucket` (Delete). The two SCs co-exist by design.

`reclaimPolicy` is immutable on StorageClass, so we couldn't have just flipped `ceph-bucket` to Retain in place — that'd require deleting and recreating the SC, which would re-roll Loki's OBC too. Two SCs is the clean shape anyway: different intent, different SC.

### Schedule

Daily base backup at 04:00 UTC (`schedule: "0 0 4 * * *"`, CNPG-style 6-field cron). Combined with continuous WAL archiving, that gives PITR back to the last 30 days (`retentionPolicy: "30d"`). Quiet hour for the media stack — ahead of any morning use.

### Sync ordering

- OBC: intra-chart sync-wave `4` (before the Cluster at the chart's outer sync-wave `5`).
- Cluster: outer wave 5 (existing).
- ScheduledBackup: intra-chart sync-wave `6` (after the Cluster is up + the OBC's auto-Secret has materialized).

CNPG's reconciler retries archive setup, so if the Cluster comes up before the OBC's Secret exists, it self-heals on next loop. The waves are guidance, not strict ordering.

### Validation plan (post-merge)

- `oc -n media get obc media-postgres-backups -o yaml` → `phase: Bound`
- `oc -n rook-ceph exec deploy/rook-ceph-tools -- radosgw-admin bucket list --rgw-realm=ceph-objectstore --rgw-zonegroup=ceph-objectstore --rgw-zone=ceph-objectstore` → bucket present
- `oc -n media get cluster media-postgres -o jsonpath='{.status.firstRecoverabilityPoint}'` → timestamp populated after first WAL archives
- `oc -n media exec media-postgres-1 -c postgres -- barman-cloud-backup-list --cloud-provider aws-s3 --endpoint-url http://rook-ceph-rgw-ceph-objectstore.rook-ceph.svc:80 s3://media-postgres-backups/ media-postgres` → at least one base backup after the first scheduled run

### Open

- **WAL archive interval default** — CNPG defaults to checkpoint-on-archive. Fine for the workload (low write rate). Revisit if the WAL bucket grows fast.
- **Restore drill** — never tested. The first real validation should be standing up a sister Cluster via `bootstrap.recovery.source` pointing at this same bucket. TODO once the first base backup completes.
- **OADP follows** — uses the same OBC + retain-SC pattern, different bucket. Next item.

## 2026-05-20 — restore drill against `media-postgres-backups`

### Setup

Wrote a single-file restore Cluster manifest at
`tests/cnpg-restore-drill.yaml`. Single instance, 10Gi storage, no
backup section (don't overwrite the source's backup path), and an
`externalClusters[0].barmanObjectStore` pointing at the same
`destinationPath` + `serverName` as the source. Reuses the OBC-managed
Secret `media-postgres-backups` for S3 creds — CNPG operator auto-grants
the new SA `get` on it.

```yaml
spec:
  bootstrap:
    recovery:
      source: media-postgres-source
  externalClusters:
    - name: media-postgres-source
      barmanObjectStore:
        destinationPath: s3://media-postgres-backups/
        endpointURL: http://rook-ceph-rgw-ceph-objectstore.rook-ceph.svc:80
        serverName: media-postgres
        s3Credentials:
          accessKeyId:    { name: media-postgres-backups, key: AWS_ACCESS_KEY_ID }
          secretAccessKey: { name: media-postgres-backups, key: AWS_SECRET_ACCESS_KEY }
```

### Timeline

| Step | Wall clock |
|------|------------|
| `oc apply` → Cluster created, phase `Setting up primary` | t=0 |
| `media-postgres-restore-drill-1-full-recovery-<hash>` Job running (pulls base backup + replays WAL) | t=0…75s |
| Recovery Job → `Completed`; instance pod transitions `Init → Running` | t=80s |
| `phase: Cluster in healthy state`, `readyInstances: 1` | t=90s |

Source DB has ~140 tables across 7 user databases plus seeded
config rows; total restore wall-clock was ~90 seconds. Most of that
was barman-cloud-restore pulling the base backup from RGW; WAL replay
on a 13h-old backup was sub-second.

### Validation

| Check | Source | Restored | |
|-------|--------|----------|---|
| User databases | 7 | 7 | match (+`app` default DB CNPG creates on init — expected) |
| `sonarr-main` public tables | 38 | 38 | match |
| `radarr-main` public tables | 41 | 41 | match |
| `prowlarr-main` public tables | 20 | 20 | match |
| `sonarr-main.Config` rows | 12 | 12 | match |
| `sonarr-main.RootFolders` rows | 3 | 3 | match |
| `radarr-main.Indexers` rows | 2 | 2 | match |
| `prowlarr-main.Indexers` rows | 2 | 2 | match |

All counts byte-identical. Restore pipeline validated end-to-end.

### Teardown

```bash
oc -n media delete -f tests/cnpg-restore-drill.yaml
```

The CNPG operator cascade-deletes the StatefulSet → pods → PVCs (via
ownerReference). Took ~12 seconds end-to-end. Ceph went from 27.06% →
26.78% used as the restore-drill PVC was trashed and the RBD image
purged.

### Worth keeping

The manifest stays in `tests/` so future drills are a single
`oc apply` away. The blast radius is trivially small (separate cluster
name + namespace state isolation) and the validation is mechanical.
Recommend re-running quarterly, or after any chart change that touches
the backup path.

### Aside: deprecation warning

```
Native support for Barman Cloud backups and recovery is deprecated and
will be completely removed in CloudNativePG 1.30.0.
Found usage in: spec.externalClusters.0.barmanObjectStore.
Please migrate existing clusters to the new Barman Cloud Plugin.
```

CNPG is moving the barman integration from in-tree to an external
plugin (`barman-cloud-plugin`). Not urgent — current 1.x line is at
1.27 today — but it's an explicit deprecation, not a soft hint. Adds
to the chart-migration backlog: bump CNPG operator past whichever
release introduces the plugin contract, install the plugin, then move
both `spec.backup.barmanObjectStore` and the restore-drill
`externalClusters[].barmanObjectStore` to plugin-shaped configs.

## 2026-05-20 — migrate `media-postgres` off barman to CSI volume snapshots

### Why the plugin path was rejected

CNPG 1.30 hard-removes native `barmanObjectStore`. Cluster is on 1.29.0
today — literally one minor from the cliff. The official replacement is
the upstream `plugin-barman-cloud` operator. Pulled the v0.12.0 release
manifest and found the deal-breaker: both the operator and the per-pod
sidecar reference `:main` tags from `-testing` repos
(`plugin-barman-cloud-testing:main`,
`plugin-barman-cloud-sidecar-testing:main`).

A mutable tag on a backup path is the kind of thing that turns into a
2 AM page. Not willing to put production backups behind that until
upstream ships stable `:vX.Y.Z` tags from a non-`-testing` repo.

### Why CSI volume snapshots fit our workload

Looked at what's actually in `media-postgres`: servarr config DBs
(sonarr/radarr/prowlarr — both `-main` + `-log`) plus the `media`
default DB. These are write-light config stores; losing the last 24h
means re-running a Trakt sync and re-importing some naming edits.
**PITR is overkill for this workload.**

Trade-offs CSI snapshots vs barman:

| Aspect | CSI snapshot | barman |
|---|---|---|
| Granularity | Snapshot time (daily here) | PITR — any second within retention |
| Speed | Instant (CoW RBD snap) | Minutes (S3 push) |
| External deps | None | RGW bucket + OBC + plugin |
| Storage location | Same RBD pool as live data | Separate object store |
| DR if Ceph dies | Snapshots die with it | Off-cluster RGW survives |
| CNPG 1.30 ready | Yes | Needs plugin migration |

DR-if-Ceph-dies isn't a real homelab concern — if Ceph is gone, the
servarr config DBs aren't the only thing being rebuilt.

### What shipped

**`components/storage/rook-ceph-cluster/templates/volume-snapshot-class.yaml`**
— new `VolumeSnapshotClass/ceph-rbd-snapshot` tied to
`rook-ceph.rbd.csi.ceph.com`. deletionPolicy `Delete` so CNPG retention
sweeps actually free underlying RBD snapshots. Snapshotter secret refs
taken from the live `ceph-nvme-block` StorageClass.

**`components/apps/cnpg-clusters/`** — chart migration:
- `templates/clusters.yaml`: `spec.backup.barmanObjectStore` →
  `spec.backup.volumeSnapshot`; `ScheduledBackup.spec.method:
  volumeSnapshot`
- `values.yaml`: `media-postgres.backup` — removed bucketName /
  endpointURL / obcName; added `volumeSnapshotClassName`; retention
  30d → 7d (snapshots compound on live pool, shorter window matches
  the trade-off)
- `templates/obc.yaml`: deleted — no bucket needed

**`tests/cnpg-restore-drill.yaml`** — rewritten for volume-snapshot
recovery. `bootstrap.recovery.backup.name` with `BACKUP_NAME_HERE`
placeholder; user fills in the latest Backup name before applying.

### SSA cleanup gotcha that didn't bite

CLAUDE.md warns about the empty-managedFields gotcha. `oc diff` against
the new chart showed only the `volumeSnapshot` block being added — no
`barmanObjectStore` removal. Worried it was the gotcha.

It wasn't. ArgoCD's `argocd-controller` field manager had clean
ownership of the barman block (originally created via SSA), so dropping
it from the chart caused SSA to remove it cleanly on apply. Post-apply
`oc get cluster -o jsonpath='{.spec.backup.barmanObjectStore}'` was
empty. The diff output was just showing context lines, not preserved
fields.

(Lesson: read `oc diff` more carefully before pre-emptively planning
the cleanup `oc patch`.)

### Validation

On-demand `Backup` CR with `spec.method: volumeSnapshot` to validate
the path without waiting until 04:00 UTC tomorrow.

| Step | Wall clock |
|------|------------|
| apply to `Backup.phase: completed` | <3s |
| `VolumeSnapshot READYTOUSE: true` | same |
| Restore-drill Cluster `Setting up primary` to `Cluster in healthy state` | ~30s total |

(vs barman: ~90s end-to-end. RBD snapshot clone + in-snapshot pg_control
replay, no S3 round-trip.)

Source ↔ restored row-count comparisons across `sonarr-main.Config`
(12), `sonarr-main.RootFolders` (3), `radarr-main.Indexers` (2),
`prowlarr-main.Indexers` (2), `prowlarr-main.Tags` (0) — all match.

### Cleanup of barman artifacts

- Drop the test snapshot (`snapshotOwnerReference: cluster` means
  Backup delete doesn't cascade)
- Old barman-era `Backup` CRs (immutable archive references — once the
  bucket is gone they're useless pointers)
- RGW bucket survived the ArgoCD-OBC delete via `reclaimPolicy: Retain`
  on the `ceph-bucket-retain` StorageClass — manual purge via
  `radosgw-admin bucket rm --purge-objects`. ~100 MiB freed (the 119
  GiB figure from earlier was the cluster-full state, not the bucket
  data itself).

### Snapshot-ownership note

Used `snapshotOwnerReference: cluster` — snapshots survive Backup
deletion and are managed via CNPG retention sweeps on the 7d window.
If we ever want Backup-scoped lifetime (snapshot purged when its Backup
CR is deleted), switch to `snapshotOwnerReference: backup`.

### Follow-ups

- Tomorrow 04:00 UTC: verify the first ScheduledBackup-triggered
  volumeSnapshot lands.
- Watch the RBD pool over the next week — 7 days × ~10 GiB per
  snapshot × 3 replication = ~210 GiB raw ceiling. Reality should be
  much less since servarr writes are tiny.
- No need to install the plugin yet. Re-evaluate when upstream publishes
  a stable `:vX.Y.Z` tag from a non-`-testing` repo, OR when a future
  workload actually needs PITR.

## 2026-06-27 — barman-cloud plugin + offsite backups to Cloudflare R2

The "re-evaluate when upstream ships a stable tag" condition came true, and the
operator wanted a true-offsite DB copy. Stood up the **barman-cloud plugin** and
wired **both** `media-postgres` and `immich-postgres` → **Cloudflare R2**.
Design was grounded by a verified workflow (CNPG/secret/R2 inventory + a 3-lens
design panel + adversarial synthesis); the load-bearing facts and decisions:

### Why the plugin, not in-tree barmanObjectStore

- Running operator is **CNPG 1.29.1**. In-tree `spec.backup.barmanObjectStore`
  still works on 1.29 but is **deprecated @1.26, removed @1.30**.
- The CNPG OLM subscription is **`installPlanApproval: Automatic`** on
  `stable-v1` (already auto-advanced 1.29.0→1.29.1). So a 1.30 auto-upgrade would
  **silently delete in-tree barman** and break backups with no warning. In-tree
  is a dead end here. (Spotted follow-up: CNPG on Automatic approval is itself a
  latent migration risk — worth switching to Manual, like the Rook/Ceph gate.)
- The plugin (`barmancloud.cnpg.io/v1` `ObjectStore` CRD + `Cluster.spec.plugins`)
  is the forward CNPG-I contract and the **only shape with a clean home for the
  R2 checksum env** (`ObjectStore.spec.instanceSidecarConfiguration.env`).
- The 2026-05-20 blocker (plugin only shipped `:testing:main` images) is gone:
  **plugin v0.13.0 (2026-06-10) is a stable GA tag**, built against CNPG 1.29.1.

Vendored the upstream `manifest.yaml` verbatim into
`components/operators/cnpg-barman-plugin/templates/plugin.yaml` (1110 lines: the
ObjectStore CRD + controller Deployment + RBAC + a self-signed cert-manager
Issuer/Certificates for its gRPC mTLS; no `{{ }}` literals, so Helm renders it
unchanged). Targets the existing OLM `cnpg-system` ns. Root-app wave **3** (after
cert-manager + CNPG operator @1, before the consumer clusters @5/@7). Renovate
**disabled** for `ghcr.io/cloudnative-pg/plugin-barman-cloud` — a tag bump alone
would desync the vendored manifest (same trap as sealed-secrets/rook).

### The #1 R2 failure mode — boto3 checksums (baked into the ObjectStore)

R2 rejects the default integrity checksums that **boto3 ≥1.36** (Dec 2024) sends
on every `PutObject` → `XAmzContentSHA256Mismatch` (and the same on retention
deletes). Documented real break: `postgresql:17.4`→`17.5` rode boto3
`1.35.99`→`1.38.27`. The fix is two SDK env vars (lowercase `when_required`),
placed in `ObjectStore.spec.instanceSidecarConfiguration.env` (verified the field
path against the vendored CRD schema, line 414):

```
AWS_REQUEST_CHECKSUM_CALCULATION=when_required
AWS_RESPONSE_CHECKSUM_VALIDATION=when_required
```

Plus `AWS_REGION=auto`. **Re-verify after every plugin-barman-cloud bump** (boto3
rides the sidecar image, not the operand image, under the plugin shape).

### Encryption — at-rest only (corrected an earlier wrong claim)

barman-cloud is **server-side-only**; it has **no client-side/zero-knowledge**
path (the `barman backup` daemon got GPG client-side in 3.14, but `barman-cloud-*`
— what CNPG drives — did not). R2 **always encrypts at rest** (AES-256-GCM,
Cloudflare-managed keys), automatically. So: **omit the `encryption:` field** —
R2 has no SSE-KMS and rejects/ignores the per-object SSE header barman would send.
This **corrected the README's earlier "encrypt client-side before upload"
constraint, which was unsatisfiable via barman.** media-postgres is servarr
config (the README's own "lower-stakes, largely re-creatable"); at-rest +
bucket-scoped token is proportionate. True zero-knowledge stays for where it
matters (the sealed-secrets master key — a future OADP+kopia phase 2).

### Wiring (both clusters, coexisting with the local snapshot)

Per cluster: an `ObjectStore` CR (R2 endpoint/bucket/creds/checksum-env, 30d
retention), a `plugins: [barman-cloud, isWALArchiver:true]` entry on the Cluster
(continuous WAL→R2 = the PITR engine), and a second `ScheduledBackup`
(`method: plugin`, offset from the 04:00 volumeSnapshot). The existing 7d RBD
`volumeSnapshot` stays as the fast local-restore copy. **Decoupling:** when the
plugin is the WAL archiver, the local snapshot is set `online.waitForArchive:
false` — an R2 outage must not stall the *local* snapshot too (else both backups
fail together). The immich Cluster's wave -1 health gate keys on Postgres being
up, **not** on WAL-archive success, so adding R2 does NOT couple Immich's app
startup to R2. Different path prefixes share one bucket
(`s3://<bucket>/media-postgres/`, `…/immich-postgres/`).

All R2 rendering is gated behind `backup.objectStore.enabled` (default **false**)
+ placeholder `bucket`/`endpointURL`, so the commit is inert until the operator
fills the endpoint and seals the creds. Validated: `helm lint`, render
disabled→0 R2 resources / enabled→correct ObjectStore+plugin+ScheduledBackup,
`kubeconform` clean, root-app shows the operator App @ wave 3.

### Enablement (operator, per namespace — creds never in repo plaintext)

Two strict SealedSecrets (namespace-bound), same R2 creds sealed twice:

```bash
# media-postgres (namespace media):
oc -n media create secret generic media-postgres-r2-creds \
  --from-literal=ACCESS_KEY_ID='<R2_ACCESS_KEY_ID>' \
  --from-literal=ACCESS_SECRET_KEY='<R2_SECRET_ACCESS_KEY>' \
  --dry-run=client -o yaml | kubeseal --controller-namespace sealed-secrets --format yaml \
  > components/apps/cnpg-clusters/templates/sealed-media-postgres-r2-creds.yaml
# immich-postgres (namespace immich): same, -n immich, name immich-postgres-r2-creds,
#   output -> components/apps/immich/templates/sealed-immich-postgres-r2-creds.yaml
```

Then fill `bucket` + `endpointURL` in each chart's values, flip
`objectStore.enabled: true`, commit. Restore drill (recover into a scratch
cluster from R2; immich's restore needs the vchord operand image) tracked as the
proof step.

## 2026-06-27 (cont.) — flipping R2 backups live: CRD-validation gotchas + a false-positive verification

Picking up from the scaffolding above: the operator filled the R2 endpoints, sealed the
creds, and we flipped `backup.objectStore.enabled: true` on **both** `media-postgres`
and `immich-postgres`. What looked like a one-line flip turned into a chain of
ObjectStore-CRD validation rejections (each surfaced as an ArgoCD `SyncFailed`), and
then a verification lesson worth recording honestly because I got it wrong first.

### Sealed-secrets cert-expiry detour (blocked kubeseal mid-rollout)

Before I could even seal the R2 creds, `kubeseal` failed with **`expired certificate`**.
Root cause: the sealed-secrets controller was running with `--key-renew-period=0`, i.e.
**auto-rotation disabled**. The single sealing key's cert was minted ~30d earlier and
**expired 2026-05-28** with no replacement queued — so all *new* sealing was blocked
cluster-wide. Important nuance: **expiry only breaks sealing, not decrypting** — every
existing SealedSecret kept decrypting fine, so nothing was visibly broken until I tried
to seal something new.

Fix: set the renew period to `720h`. The controller then minted a **fresh sealing key
with a 10-year cert** (and retained the old key for decryption of everything already
sealed). Committed the new public cert to
`components/operators/sealed-secrets/sealed-secrets-pub.pem` so offline sealing works
via `kubeseal --cert` without reaching the controller.

### The ObjectStore CRD-validation chain (fixed in order, all pre-commit)

Each of these is an `ObjectStore` (`barmancloud.cnpg.io/v1`) schema constraint that the
vendored CRD enforces; ArgoCD reported them as `SyncFailed`:

1. **`compression: zstd` is REJECTED.** The ObjectStore CRD's compression enum is only
   `bzip2 | gzip | lz4 | snappy` — no zstd. Changed both `wal` and `data` compression
   to **gzip**.
2. **`spec.configuration.serverName` is FORBIDDEN on the ObjectStore.** The CRD rejects
   it with the hint to *"use the serverName plugin parameter in the Cluster resource"* —
   the design intent being that one ObjectStore can be shared by multiple clusters.
   Moved `serverName` to **`Cluster.spec.plugins[].parameters.serverName`**, and set the
   ObjectStore **`destinationPath` to the bucket ROOT** (`s3://psql-backup/`). The plugin
   appends the serverName, so the final per-cluster path resolves to
   **`s3://psql-backup/<cluster>/`** (`…/media-postgres/`, `…/immich-postgres/`).
3. **Caught both of the above BEFORE committing** by validating the rendered manifests
   with `oc apply --dry-run=server` against the live CRD — server-side dry-run is
   non-mutating but runs the full CRD schema validation, which is exactly what the
   offline `kubeconform` pass missed (it validates structure, not the CRD's enum/forbidden
   rules as installed).
4. **6-vs-8-space YAML indent bug** in the operator's values edit for the
   bucket/endpoint block: the under-indented keys would have rendered
   `destinationPath: s3:///` (empty bucket segment). Fixed the indent before commit.

### Verification — a false positive, and what actually proves it

This is the part to be honest about. I first reported **"both ContinuousArchivingSuccess"**
by trusting a CNPG status **condition** on the Cluster. That was a **false positive**: the
condition read healthy while the ObjectStores were still invalid/Missing. The CNPG
`firstRecoverabilityPoint` / `lastSuccessfulBackup` status fields are **stale / snapshot-era**
state — they do **not** reflect live plugin WAL archiving. Do not trust them.

Two things made this hard to verify the obvious way:

- The barman sidecar is a **native sidecar** — an `initContainer` with
  `restartPolicy: Always`, named **`plugin-barman-cloud`**, image
  `plugin-barman-cloud-sidecar:v0.13.0`. Because native sidecars live in
  `.spec.initContainers`, **not** `.spec.containers`, the sidecar is **invisible** to
  `oc get pod`'s container list — easy to assume it isn't there.
- A **manual `barman-cloud-*` exec into the pod fails** and looks like a real breakage:
  `barman-cloud-wal-list` isn't even shipped in the image, and the commands that are
  present fail with **`Unable to locate credentials`**. That's expected, not a bug: the
  plugin injects the S3/R2 credentials **per-command** at invocation, it does **not** bake
  them into the sidecar's base environment. So a hand-run barman command has no creds.

The **real proof** of live archiving is twofold:

- **(a) the plugin-sidecar logs** — `Executing barman-cloud-wal-archive` followed by
  `Archived WAL file <name>` per segment; and
- **(b) the R2 bucket itself** — gzip WAL objects landing under
  `psql-backup/media-postgres/wals/` and `psql-backup/immich-postgres/wals/`, arriving
  continuously (roughly every ~5 min), confirmed directly in the Cloudflare console.

Lesson for next time: for plugin-driven barman, **check the bucket and the sidecar logs**,
not the Cluster condition or the `*RecoverabilityPoint` fields.

### State + outstanding

- **WAL archiving is LIVE and verified** to R2 for both clusters (bucket-confirmed).
- **First BASE backup has NOT run yet.** The `ScheduledBackup`s fire at **03:00 UTC
  (immich)** and **03:30 UTC (media)**. WAL alone is **not restorable** — PITR needs a
  base backup **plus** the WAL stream. So we are archiving but not yet recoverable from R2.
- **Restore drill = next session** (recover into a scratch cluster from R2; immich's
  restore needs the vchord operand image). That's the proof step before this counts as a
  real offsite backup.
- **Both CNPG Cluster CRs now show perpetual ArgoCD `OutOfSync` (Healthy)** — the
  operator normalizes/owns spec fields after the plugin block was added (classic
  ArgoCD↔CNPG drift; last sync `Succeeded`, Clusters healthy, archiving works). Fix is an
  `ignoreDifferences` for the operator-managed Cluster fields — deferred to next session.

## 2026-07-02 — node4 outage → OVN egress cascade → CNPG WAL-fill deadlock (media-postgres)

The single worst CNPG event so far, and it started with hardware, not Postgres. **node4 went
unreachable 2026-06-30T07:40Z (last heartbeat 06:10Z) — a power problem — and stayed down ~2
days.** It surfaced on 2026-07-02 during a *deep* status sweep; a shallow `oc get nodes` earlier
in the same session had returned a **stale `Ready`** (a real lesson: the quick readonly sweep can
lie; the multi-probe deep sweep is what caught node4 `Ready=Unknown`, taint
`node.kubernetes.io/unreachable`, Ceph capacity dropped 13.5→9.03 TB = 4 OSDs, and both CNPG
clusters archiving-failed).

**The cascade (one root cause, three downstream failures):**
1. **node4 unreachable** → Ceph lost a full failure zone: `mon-a` + `osd-0` (NVMe) + `osd-3` (HDD)
   `Pending`, quorum 2/3, `min_size=2` so I/O still served but **zero redundancy**.
2. The node-down event **re-tripped the OVN pod-egress break** on the surviving nodes (the same
   silent `ovnkube-node` regression documented in the network runbook — pods can't reach remote/
   external IPs even though the pod reads `8/8 Running`). So the barman-cloud sidecars on node5/
   node6 could reach **neither R2 (external) nor the in-cluster API VIP `172.30.0.1`**. Evidence in
   the sidecar logs: `barman-cloud-wal-archive … Could not connect to the endpoint URL: …
   r2.cloudflarestorage.com` (exit 4), and `dial tcp 172.30.0.1:443: i/o timeout`.
   **→ R2 WAL archiving FAILED on BOTH clusters from ~06-30.** `ContinuousArchiving=False`.
3. Postgres retains WAL until it's archived. Over ~2 days of un-archivable WAL, **media-postgres's
   10Gi PVC filled** (media has constant *arr/transmission write load; immich, lighter, survived).
   CNPG's `ensure_sufficient_disk_space` handler put Postgres into **`Not enough disk space`
   safe-mode** — instances crashlooping (`Detected low-disk space condition`), 0/3 ready.

**Why it was a deadlock, not a self-heal:** CNPG's normal *online* PVC auto-expansion is
short-circuited by the very failure it would fix. Its reconcile tries to read each instance's
`/pg/status` (`:8000`) first; Postgres is down → `connection refused` → the reconcile bails at the
disk-space check every loop and logs `PostgreSQL cannot proceed until the PVC group is enlarged`
**without ever patching the PVCs**. Growing `Cluster.spec.storage.size` alone did NOT propagate:
after ArgoCD applied 20Gi to the CR, the PVCs stayed `requested=10Gi`. CNPG waits for an external
enlargement in this state.

**Recovery, in order (2026-07-02):**
1. **node4 powered back** (operator, hardware) → rejoined 11:42Z. Ceph **auto re-peered** with no
   intervention: all 6 OSDs + 3 mons back, PG backfill (`~870k objects degraded`) drained to
   `active+clean`, capacity back to 13.5 TB. *No storage daemon was touched during the degraded
   window* — the no-drain rule held.
2. **OVN egress fix** — the node reboot did NOT clear the egress break (confirmed: sidecar still
   logged `Could not connect` at 11:45Z, after node4 was `Ready` at 11:42Z). Restarted all three
   `ovnkube-node` pods one at a time (break-glass, operator-authorized), gated on Ready:
   ```
   for n in node6 node5 node4; do
     oc -n openshift-ovn-kubernetes delete pod -l app=ovnkube-node --field-selector spec.nodeName=$n.okd.sudops.pl
     oc -n openshift-ovn-kubernetes wait --for=condition=Ready pod -l app=ovnkube-node --field-selector spec.nodeName=$n.okd.sudops.pl --timeout=200s
   done
   ```
   immich-postgres started logging `Archived WAL file` within seconds (11:53Z) — egress restored,
   backlog flushing. Safe for Ceph: mon/OSD msgr2 is on host-network/backnet, not the OVN overlay.
3. **media-postgres deadlock break.** Grew the PVC via GitOps first (`components/apps/cnpg-clusters/
   values.yaml` `media-postgres.storage.size` 10Gi→20Gi, commit `91bbe10`; `ceph-nvme-block`
   `allowVolumeExpansion=true`; `nvme-replicated` had 162 GiB MAX AVAIL headroom; RBD is thin, so
   ~0 immediate consumption). ArgoCD applied 20Gi to the CR but CNPG wouldn't propagate (the
   deadlock above), so **manually patched the 3 PVCs** (break-glass, operator-approved — matches the
   already-committed CR, so no drift):
   ```
   for p in media-postgres-1 media-postgres-2 media-postgres-3; do
     oc -n media patch pvc $p --type=merge -p '{"spec":{"resources":{"requests":{"storage":"20Gi"}}}}'
   done
   ```
   RBD resize was two-phase and clean: `ExternalExpanding`→`Resizing` (ControllerExpandVolume grows
   the image) → `FileSystemResizeSuccessful` live on the mounted pods (NodeExpandVolume; -1 on node6,
   -3 on node5). media-postgres-2 (no pod — was on node4) stayed `FileSystemResizePending` until
   CNPG recreated it. Then **deleted the two crashlooping pods** (`oc -n media delete pod
   media-postgres-1 media-postgres-3`) to clear the kubelet backoff (r35/r31, up to 5-min) so they
   remounted the 20Gi filesystem fresh. Fresh pods (`restarts=0`) came up, Postgres started with
   space, flushed the WAL backlog to R2 (~63 segments/3min), and the cluster reached **`Cluster in
   healthy state`, 3/3 ready, `ContinuousArchiving=True` at 14:02Z.**

**Final state:** both clusters healthy + archiving; media base backup `…20260702033000` running;
immich's 07-02 base had *failed* during the outage (retries on tonight's 03:00 schedule; WAL covers
PITR from the 06-30 base meanwhile — an on-demand immich base is the clean-close option). Post-recovery
housekeeping: a **`RECENT_MGR_MODULE_CRASH`** HEALTH_WARN latched (mgr.a `rook` module crashed
2026-07-01T08:22Z on node5, `dispatch_remote available`, during the failover off the dead node4) —
confirmed benign via `ceph crash info` (mgr healthy, cluster re-peered) and cleared with `ceph crash
archive-all`; live health back to the benign `BLUESTORE_SLOW_OP_ALERT` only.

**Gaps this exposed (→ README follow-ups):**
- A **node outage silently kills offsite WAL archiving** (via the OVN egress cascade) with no alert
  — it ran broken for ~2 days unnoticed. Need an alert on `ContinuousArchiving` failing.
- A **long-enough archiving outage fills the CNPG WAL PVC** into a hard deadlock. Need WAL-disk
  `%used` alerting, and the 10Gi floor was too tight — **grown to 20Gi permanently.**
- **CNPG will not auto-expand a PVC once in `Not enough disk space` safe-mode** (reconcile bails on
  the unreachable instance before the resize step). Recovery = patch the PVC directly + bounce the
  pods. Worth remembering: bumping `storage.size` on a *healthy* cluster resizes online fine, but
  from the disk-full state it's manual.
- The **stale-readonly-sweep false-green** — start-of-session shallow `oc get nodes` reported all
  Ready while node4 had been down 2 days. The deep multi-probe sweep is the reliable check.

## 2026-07-05 — immich R2 base backups failing: R2 `InvalidPart` on gzip multipart (not egress)

immich-postgres R2 **base** backups failed every night 07-01→07-05 (`exit status 1`); WAL archiving
stayed healthy. Two parallel investigations gave **conflicting** root causes — one said "OVN egress
break" (it found real `Could not connect to the endpoint URL` lines from the never-restarted
single-instance immich-postgres-1), the other said "R2 `InvalidPart` on gzip multipart." The 03:00
failure logs had rotated out, so neither was conclusive from logs alone.

**Resolved empirically, not by picking a synthesis:** triggered an on-demand `method: plugin` base
backup *with gzip still on*. It failed in ~30 s with **`InvalidPart` ×3 in the sidecar, zero connect
errors** — egress was fine, gzip multipart is the blocker. Decisive.

**Root cause:** `barman-cloud-backup` streams the **gzip-compressed** base tarball to R2 as an S3
multipart upload, flushing a part each time its buffer crosses `--min-chunk-size` (default 5 MB).
gzip emits variable-length blocks → the per-part overshoot differs → **non-trailing parts have
unequal lengths.** Plain S3 tolerates that; **R2's `CompleteMultipartUpload` rejects it**
(`InvalidPart: all non-trailing parts must have the same length`, EnterpriseDB/barman#954). This is
why base backups **succeeded 06-28→30** (immich DB small → single-part PUT, constraint vacuous) then
**failed 07-01+** — the bulk library import grew the DB past the ~5 MB single-part threshold, so the
base went multipart. WAL is always single-part → never affected (matches `ContinuousArchiving=True`).
The 07-02 node4 OVN egress break was a **separate, overlapping** issue on the never-restarted
single-instance immich-postgres-1 (self-recovered via a liveness restart ~18:00 07-05) — it muddied
the logs but wasn't the base-backup blocker.

**Fix (Option A — durable):** drop `data.compression` from the R2 ObjectStore so base parts are
uniform (uncompressed); keep `wal.compression: gzip` (single-part). Applied to **both**
`components/apps/immich/templates/cnpg-cluster.yaml` and `components/apps/cnpg-clusters/templates/clusters.yaml`
(media has identical latent exposure on the same `psql-backup` bucket — its base still fits
single-part today but would hit the same wall as it grows). Rejected Option B (`--min-chunk-size=5GB`
to force a single part) — a silent time-bomb the moment the compressed base exceeds R2's 5 GiB
single-part ceiling. No compressor helps (CRD only accepts gzip/bzip2/snappy, all stream
variable-length parts). Commit `a22cdfd`.

**Verified end-to-end:** after ArgoCD dropped `data.compression` from the live ObjectStore, an
on-demand base backup reached **`phase=completed` in ~30 s, no InvalidPart** — the 5-day offsite gap
is closed. (Trade-off accepted: larger uncompressed base objects on R2 — cheap + egress-free.)

**Secondary lesson (single-instance CNPG + node outage):** immich-postgres is `instances: 1`, so
when the node4 outage broke its pod egress it had no standby to fail over to and couldn't self-heal
like media (which restarted 07-02) — it silently failed backups for days. Node-outage recovery should
restart long-running CNPG *instance* pods that predate the outage, not just the app pods.

## 2026-07-06 — R2 restore drill: immich-postgres restored end-to-end from Cloudflare R2 (Gate #1 closed)

First-ever restore *exercise* of the barman-cloud plugin path on this cluster — until today every
"backup is green" claim rested on the write side (`Backup` CR `completed` + bucket objects). The
immich v3 migration is forward-only (restore-from-backup is the only rollback), so before cutting
over I rehearsed the worst-case path: a full restore from the R2 base backup + WAL archive into a
throwaway CNPG cluster, with the live cluster untouched and still archiving.

**Manifest:** `tests/immich-postgres-restore-drill.yaml` (committed `baa443d`). Shape verified
against `plugin-barman-cloud` v0.13.0 sources before applying — three findings worth keeping:

- `bootstrap.recovery.source` → `externalClusters[].plugin` (**singular**) with
  `parameters.barmanObjectName` + `parameters.serverName`. **`serverName` is mandatory for a
  drill**: if omitted it defaults to the *recovering* cluster's own `metadata.name`
  (`internal/cnpgi/operator/config/config.go`, `NewFromCluster`) — NOT the externalCluster name —
  so `immich-postgres-drill` would have looked in the wrong bucket folder and found nothing.
- The ObjectStore CR is resolved in the recovering Cluster's namespace only (no cross-ns field) →
  drill lives in ns `immich`, reusing `immich-postgres-r2` + `immich-postgres-r2-creds` as-is
  (the boto3≥1.36 checksum env rides along via `instanceSidecarConfiguration`).
- **No `spec.plugins` on the drill = provably zero writes to R2.** The plugin only touches the
  write path when a `plugins:` archiver exists; docs state the restored cluster doesn't archive.
  Empirically confirmed in the drill logs: CNPG set `archive_command = false`, and the
  timeline-2 `.history` file failed to archive *locally* — it never left the pod. Safety net:
  even a misconfigured archiver at the same serverName would fail the non-empty-archive
  pre-check rather than clobber the live archive.

Also required in the drill spec: same `imageName` (`cloudnative-vectorchord:18-1.1.1`) **and**
`postgresql.shared_preload_libraries: [vchord.so]` — recovery restores data files only; CNPG
regenerates postgresql.conf from the *new* spec, so without the preload the drill would "pass"
while vchord indexes were unusable at query time.

**Run (break-glass, user-authorized; ~2.5 min apply→healthy):**

```
oc apply -f tests/immich-postgres-restore-drill.yaml
# full-recovery job: barman-cloud-restore pulls base 20260706T030001 (today's 03:00,
# post-InvalidPart-fix UNCOMPRESSED base), barman-cloud-wal-restore replays WAL,
# recovery_target_action=promote → timeline 2
# 10:09:27Z "database system is ready to accept connections"
oc -n immich get cluster immich-postgres-drill
#  Cluster in healthy state ready=1 tl=2
```

**Verification — exact parity + vchord functional:**

```
# psql peer-auth gotcha under OpenShift restricted SCC: the container runs as a random
# UID (1000980000) and psql defaults the PG role to the OS user → "Peer authentication
# failed". CNPG's pg_ident maps that UID to postgres — use `psql -U postgres`.
oc -n immich exec immich-postgres-drill-1 -c postgres -- psql -U postgres -d immich -Atc \
  "select (select count(*) from asset), (select count(*) from \"user\"),
          pg_size_pretty(pg_database_size('immich')),
          (select extversion from pg_extension where extname='vchord'),
          current_setting('shared_preload_libraries')"
# DRILL: 1987|2|147 MB|1.1.1|vchord.so
# LIVE : 1987|2|147 MB|1.1.1|vchord.so     ← identical

# vchord index actually queryable (not just "extension present"):
#   set vchordrq.probes=1; set enable_seqscan=off;
#   select "assetId" from smart_search order by embedding <=> (…) limit 1;
# → returned a real asset UUID via the vchordrq index. (First attempt without the GUC
#   errored "need 1 probes, but 0 probes provided" — which itself proves the vchord AM
#   is engaged; Immich sets this GUC per-session at query time.)
```

**Teardown:** `oc -n immich delete cluster.postgresql.cnpg.io immich-postgres-drill` —
PVC + CNPG-generated secrets cascade-deleted, zero residue; live cluster
`Cluster in healthy state`, `ContinuousArchiving=True` throughout the whole drill.

**Outcome:** the offsite R2 layer is now *restore-verified*, not just write-verified — the
uncompressed base backups introduced by the 07-05 InvalidPart fix restore cleanly, WAL replay +
promote works, and vchord survives recovery with full index functionality. Immich v3 Gate #1
(restore rehearsal) is CLOSED.

## 2026-07-08 — WAL-archiving-failure alert shipped (the 07-02 outage follow-up)

The 07-02 node4 outage silently killed R2 WAL archiving on both clusters for 2 days
and filled media-postgres's PVC before anyone noticed. Shipped the alert that would
have caught it in 15 minutes.

**Metric surface investigation (why it landed where it did):**
- CNPG exposes `cnpg_pg_stat_archiver_*` via the `pg_stat_archiver` query in the
  `cnpg-default-monitoring` configmap (present in `media` + `immich` namespaces).
  Columns → metrics: `failed_count`, `archived_count`, `last_archived_time`,
  `last_failed_time`, etc.
- **These metrics are user-workload-monitoring ONLY.** Confirmed empirically: a
  `promtool query` on platform `prometheus-k8s-0` for `cnpg_pg_stat_archiver_.+`
  returned **empty** — the CNPG PodMonitors are in user namespaces (media/immich),
  scraped by `prometheus-user-workload`, not platform.
- Repo PrometheusRules (rook-ceph, nmstate, smartctl-exporter, and today's nvme rule)
  all live in user namespaces → evaluated by UWM. So a CNPG alert rule belongs in the
  cluster's own namespace, and **UWM enforces namespace-isolation** on user rules —
  a rule in `media` can only see `media` metrics. Hence one rule per namespace
  (media via cnpg-clusters chart, immich via its chart), not one shared rule.
- The originally-planned **PVC-%used backstop** (`kubelet_volume_stats_used_bytes`)
  is a PLATFORM metric — NOT visible to UWM, and this cluster ships no
  `KubePersistentVolumeFillingUp` default. So it can't be a user rule. `KubeNodeNotReady`
  IS a platform default (so node4-down-2-days going unnoticed was the delivery gap, not
  a missing rule). Net: the archiver-failing alert is the one genuinely-missing,
  UWM-buildable piece — and it's the UPSTREAM signal (media took ~2 days of failed
  archiving to fill 10Gi, so it fires with days of lead before the PVC-fill deadlock).

**Shipped** (`prometheusrule-wal-archive.yaml` in both charts, gated on `objectStore.enabled`):
```
- alert: CNPGWALArchiveFailing          (warning, for: 15m)
  expr: increase(cnpg_pg_stat_archiver_failed_count[15m]) > 0
- alert: CNPGWALArchiveFailingCritical  (critical, for: 1h)
  expr: increase(cnpg_pg_stat_archiver_failed_count[15m]) > 0
```
Why `increase() > 0` and not the last-archived-time age: `failed_count` only moves on
a real failed archive attempt, so **no idle-DB false positive** (an idle Postgres that
generates no WAL leaves `last_archived_time` stale → the age form would false-fire).
Postgres routes `archive_command` through the CNPG instance manager → barman-cloud
plugin; an R2 push failure (egress break/creds/endpoint) returns non-zero → failed_count
increments. `increase()` handles counter resets on pod failover. Annotations carry the
ovnkube-node-restart + PVC-grow-before-deadlock runbook.

**Validation:** helm lint both, kubeconform 2/2 valid, rendered `namespace: media` +
`immich` correct, Prometheus `$labels` templating preserved through Helm's `{{`` `}}``
escaping. **PromQL-verified on UWM** — see below.

**UWM verification (break-glass `promtool query` on `prometheus-user-workload-0`, operator-run via `!`):**
```
cnpg_pg_stat_archiver_failed_count
  {namespace="immich", pod="immich-postgres-1"} => 0
  {namespace="media",  pod="media-postgres-2"}  => 3     <- historical (07-02 era)
increase(cnpg_pg_stat_archiver_failed_count[15m])          <- THE ALERT EXPR
  {immich-postgres-1} => 0    {media-postgres-2} => 0     <- both healthy, not firing
time() - cnpg_pg_stat_archiver_last_archived_time
  {immich-postgres-1} => 363s   {media-postgres-2} => 279s  <- archiving every ~5 min, live
```
Metric binds in UWM with the `namespace`/`pod` labels the annotations use; the expr
evaluates to 0 on both clusters (healthy). The clincher: **media's `failed_count=3`
(stale, from an earlier failure) with `increase[15m]=0`** — a bare `failed_count > 0`
threshold would false-fire on that historical count indefinitely; `increase() > 0`
reads 0 correctly. The design rationale, proven on live data. Also confirms the DBs
archive every ~5 min (never idle), so the idle-DB false-positive concern is moot here.

## 2026-07-24 — node6 reboot → immich WAL archiving broke silently for 21h (egress cascade; alert worked, delivery didn't)

A node6 reboot on 2026-07-23 ~17:23Z re-tripped the OVN `ovnkube-node` egress cascade
on node6. `immich-postgres` is a single instance pinned to node6, so its WAL→R2 archiving
broke; `media-postgres` (primary on node4) was unaffected. Discovered ~21h later on a
routine status check — `immich-postgres` `ContinuousArchiving=FALSE`.

**The alert did its job; delivery didn't.** The `CNPGWALArchiveFailingCritical` rule shipped
2026-07-08 was (by every indication) firing the whole 21h — but with no external Alertmanager
route it only reached the in-console alert list, which nobody was watching. This is the exact
real-world cost the "external alert delivery" README TODO predicted: **detection works, delivery
is the gap.** Bumped that item's urgency with this concrete 21h-silent-gap datapoint.

**Diagnosis care (a red herring caught):** node6's `ovnkube-node` pod showed
`creationTimestamp: 2026-07-02` (22 days) with `restartCount: 1`, which looked like "node6
never rebooted." It's the opposite: a DaemonSet **pod object persists** across a node reboot
(never deleted from the API), and the reboot shows up as the **container** `restartCount: 1`.
The other node6 pods (immich-postgres-1, mon-b, osd-2, osd-5) all have `startTime`
2026-07-23T17:23Z — the actual reboot. Confirmed the cause was egress (not creds/InvalidPart)
by reading the barman sidecar log directly (readonly `oc logs`, no exec needed):
```
barman-cloud-wal-archive … ERROR: Could not connect to the endpoint URL:
  "https://<acct>.eu.r2.cloudflarestorage.com/psql-backup/immich-postgres/wals/…"  → exit status 4
```
"Could not connect to the endpoint" = pod→external egress down, full stop.

**Fix** (break-glass; `oc delete pod` is permitted under break-glass, unlike `oc adm cordon`/`oc exec`):
```
oc -n openshift-ovn-kubernetes delete pod ovnkube-node-<node6-pod>   # force full ovnkube-node recreation
```
The reboot's container-restart alone did NOT re-establish egress flows — an explicit pod
delete/recreate was required (the documented behavior). Recovery was immediate: the barman
sidecar flipped from "Could not connect" to a burst of `Archived WAL file` successes (segments
…15/16/17 in seconds, draining the 21h backlog), and `ContinuousArchiving` → `True`
("Continuous archiving is working") within ~30s of the new pod going Ready.

**Scoping — do NOT reflexively "restart all 3".** The 2026-06-11 "restart all 3 ovnkube-node"
lesson applies when MULTIPLE nodes were disrupted. Here **only node6 rebooted** — node5/node4's
`ovnkube-node` pods were the untouched originals (`creationTimestamp` 2026-07-02, `restartCount: 0`),
so their egress was never broken (node4 additionally proven live by media-postgres archiving
throughout). Restarting them would have been a needless network blip on healthy nodes. Restart
the ovnkube-node(s) of the node(s) that actually rebooted/were-disrupted, not the whole fleet.

**No deadlock this time:** immich-postgres stayed Ready through the 21h (its 10Gi PVC absorbed
21h of low-rate WAL without filling), so unlike the 2026-07-02 media incident there was no
`Not enough disk space` safe-mode deadlock — the gap simply closed once egress returned.

---

## 2026-09-08 — `retentionPolicy: 7d` has never deleted a single volume snapshot

Found while checking capacity before pushing test images to the internal registry. It is not a
CNPG failure so much as a wrong assumption baked into our chart, and it has been quietly eating
the NVMe pool since May.

`nvme-replicated` had moved from 80.35% / 89 GiB MAX AVAIL earlier the same day to:

```
$ oc -n rook-ceph exec deploy/rook-ceph-tools -- ceph df
--- POOLS ---
POOL             ID  PGS   STORED  OBJECTS     USED  %USED  MAX AVAIL
nvme-replicated   1  128  396 GiB  125.34k  1.1 TiB  84.53     70 GiB
```

84.53% against a **85% nearfull** threshold. RBD trash was clean (`rbd trash ls -p
nvme-replicated` → 0 entries), so the trash-purge schedule is doing its job and was not the
cause. The snapshots were:

```
$ oc get volumesnapshot -A --no-headers | awk '{print $1}' | sort | uniq -c
 101 media
  81 immich

$ oc get volumesnapshot -A --sort-by=.metadata.creationTimestamp --no-headers | head -1
media   media-postgres-daily-20260521040000   ...   110d
```

**110 days of daily snapshots, under a policy that says 7 days.** The RBD side agrees — snapshot
images outnumber real volumes six to one:

```
$ oc -n rook-ceph exec deploy/rook-ceph-tools -- \
    rbd ls -p nvme-replicated | sed 's/-[0-9a-f-]\{36\}$//' | sort | uniq -c
 173 csi-snap
  29 csi-vol
```

And the CNPG `Backup` objects confirm which path is leaking:

```
$ oc get backup -A -o jsonpath='{range .items[*]}{.spec.method}{"\n"}{end}' | sort | uniq -c
  70 plugin
 183 volumeSnapshot
```

### The actual mistake

`components/apps/cnpg-clusters/values.yaml` sets `backup.retentionPolicy: "7d"` next to the
`volumeSnapshot` config, and the comment above it reads as though the two are connected:

```yaml
      volumeSnapshotClassName: ceph-rbd-snapshot
      # 7d retention vs the previous 30d barman target — snapshots are
      retentionPolicy: "7d"
```

**`spec.backup.retentionPolicy` only governs the barman object-store path.** For
`method: volumeSnapshot` CNPG creates the `VolumeSnapshot` and the `Backup` CR and then leaves
both alone — there is no snapshot GC. So the field is not being ignored due to a bug; it simply
does not apply to the backend we pointed it at, and nothing warns you. The `plugin` (barman →
R2) backups are fine: retention there is enforced on the object store, which is why the R2 side
has not grown the same way.

### How much is it holding

`rbd du` attributes shared blocks to the parent image, so the snapshot images themselves
report zero:

```
csi-snap        0.0 GiB
csi-vol       277.7 GiB
<TOTAL>        3.1 TiB provisioned / 278 GiB used
```

The pool reports **396 GiB stored** while live volume contents account for **278 GiB**. That
~118 GiB delta is blocks that are only still allocated because a snapshot pins them — roughly
30% of the pool, on a pool with 70 GiB of headroom left.

### Not fixed in this session

Deleting 183 backups is a destructive, hard-to-reverse action on the thing that *is* the backup,
so it is the operator's call, not something to fire off unattended. Written up, added to the
README TODO, and left for an explicit decision. Options, in the order I would rank them:

1. **Prune by hand once**, oldest-first, keeping the last ~7 per cluster, and re-measure. This is
   the immediate reclaim and it is reversible in the sense that R2 still holds 30d of PITR.
2. **Then automate it**, because CNPG will not. Either a small CronJob that deletes
   `Backup`/`VolumeSnapshot` objects older than N days per cluster, or move local backups onto
   the barman path where `retentionPolicy` actually works and keep snapshots for ad-hoc use only.
3. **Fix the misleading comment + field** in `cnpg-clusters/values.yaml` either way, so the next
   reader does not re-derive the same false assumption.

Worth noting for the capacity story: this is the answer to the open question in CLAUDE.md, which
already guessed correctly — *"the CNPG `ceph-rbd-snapshot` volume snapshots on 7d retention …
snapshots are the likeliest gap."* They were. The guess just needed the 110-day-old snapshot to
prove it.

### The prune, same evening

167 snapshots deleted (94 media, 73 immich), keeping the newest 7 per cluster. Batched 20 at a
time with a Ceph health check between batches, aborting on `HEALTH_ERR`. Zero failures.

The reclaim tracked the deletions almost linearly — worth recording, because it means the space
really was snapshot-pinned rather than something else that happened to correlate:

```
before        84.57% used,  70 GiB MAX AVAIL, 396 GiB stored
[120/167]     76.91% used, 104 GiB MAX AVAIL, 358 GiB stored
[140/167]     76.25% used, 107 GiB MAX AVAIL, 355 GiB stored
[160/167]     75.93% used, 109 GiB MAX AVAIL, 353 GiB stored
after +60s    74.94% used, 113 GiB MAX AVAIL, 348 GiB stored
settled       74.66% used, 114 GiB MAX AVAIL, 346 GiB stored
```

RAW went 80.30% -> 70.99%. **+44 GiB of pool headroom, and the 85% nearfull cliff went from
0.5pp away to 10pp away.**

**And then it kept going, by a lot.** Re-measured a few hours later, with no further action and
after the in-cluster builds had *added* ~1.3 GB of images to zot:

```
--- POOLS ---
POOL             ID  PGS   STORED  OBJECTS     USED  %USED  MAX AVAIL
nvme-replicated   1  128  269 GiB   75.11k  805 GiB  59.39    183 GiB
```

**59.39% / 183 GiB MAX AVAIL.** Snapshot and volume counts were unchanged (15 `csi-snap`, 29
`csi-vol`) and RBD trash was empty, so this is not more deletion -- it is Ceph trimming the
already-deleted snapshot data in the background, long after the API objects were gone.

So the real numbers for this reclaim are **stored 396 -> 269 GiB, MAX AVAIL 70 -> 183 GiB: ~127
GiB, not the 48 GiB visible when the script exited.** The immediate measurement understated it by
more than 2.5x. "Re-measure a little later" turns out to mean hours, not minutes -- and if you
size a decision on the number the tool prints as it finishes, you will badly underestimate what a
snapshot prune buys you.

The RBD side is the cleanest confirmation that only snapshots went:

```
$ rbd ls -p nvme-replicated | sed 's/-[0-9a-f-]\{36\}$//' | sort | uniq -c
  15 csi-snap        # was 173
  29 csi-vol         # unchanged
```

29 volumes before, 29 after. Both clusters stayed `Ready` with `ContinuousArchiving=True` and
their `lastSuccessfulBackup` timestamps intact, and all ArgoCD apps stayed Synced+Healthy.

The 15 remaining `csi-snap` are the 14 kept dailies plus `immich-postgres-prev3-20260706`, the
July restore-drill snapshot, deliberately left out of a batch labelled "daily retention".

**This fixed the symptom, not the cause.** CNPG will create another snapshot tonight and will
not collect it either. Without the automation follow-up this recurs at roughly 0.5 GiB/day per
cluster, which is how 110 days became 118 GiB.

### 2026-09-09 — automating it, and what the dry run found

The manual prune bought headroom; it did not stop the leak. Two more uncollected snapshots landed
overnight (15 → 17), which is the expected ~1/day/cluster. Shipped
`components/cluster-config/cnpg-snapshot-retention/` to close it.

The design question that mattered was not "age or count" but **what happens when backups stop**.
An age-only rule implementing `retentionPolicy: 7d` literally has a bad failure mode: if the
ScheduledBackup breaks for eight days, everything ages out and the next prune deletes every local
restore point, exactly when you are least able to afford it. So: delete older than
`maxAgeDays`, but **always keep a floor of the newest N regardless of age**. If backups stop,
pruning stops on its own.

Two findings shaped the implementation, both from looking at real labels rather than assuming:

**The pruner has to iterate `Backup` CRs, not `VolumeSnapshot`s.** The label that distinguishes a
scheduled backup from a manual one — `cnpg.io/scheduled-backup` — lives on the Backup CR. The
VolumeSnapshot does not carry it:

```
$ oc -n immich get volumesnapshot immich-postgres-prev3-20260706 -o jsonpath='{.metadata.labels}'
{"app.kubernetes.io/managed-by":"cloudnative-pg","cnpg.io/backupName":"immich-postgres-prev3-20260706",
 "cnpg.io/cluster":"immich-postgres", ...}          # no cnpg.io/scheduled-backup
```

That snapshot is the July restore drill, 65 days old. Selecting on the snapshot's labels, it is
indistinguishable from a scheduled backup and an age rule deletes it. Selecting on the Backup CR's
`cnpg.io/scheduled-backup`, drill and manual artefacts are simply invisible to the pruner. That is a
better property than remembering to exclude them by name, which is what I did by hand last night.

**Dry-run against live data found an orphan the manual prune missed.** The script was run in the real
image (`quay.io/openshift/origin-cli:4.22`, `--platform linux/amd64` — there is no arm64 build) with the
read-only kubeconfig and `DRY_RUN=true`:

```
cutoff=2026-09-02T15:30:05Z floor=7 dryRun=true
  would delete media/media-postgres-daily-20260530040000 (2026-06-08T13:28:33Z)
  would delete media/media-postgres-daily-20260902040000 (2026-09-02T04:00:00Z)
media/media-postgres: 9 backups, 2 beyond floor, 2 pruned
  would delete immich/immich-postgres-daily-20260902043000 (2026-09-02T04:30:00Z)
immich/immich-postgres: 8 backups, 1 beyond floor, 1 pruned
```

`media-postgres-daily-20260530040000` is a **Backup CR with no VolumeSnapshot** — named for 05-30,
created 06-08. It explains the 102-vs-101 count discrepancy noted yesterday and never chased: last
night's manual prune walked the *snapshot* list and deleted the matching Backup for each, so a Backup
whose snapshot was already gone was never in the list. Iterating Backups finds it. Both clusters land
on exactly 7 afterwards, which is the floor doing its job.

Shipped with `dryRun: true`. Deleting backups automatically, unattended, forever is not a change to
enable sight-unseen — read one run's log first, then flip it.

## 2026-09-15 — `immich-postgres` to 2 instances, so a master-pool drain switches over instead of stalling

The 1-instance cluster had stalled two master-pool drains in a week: the 4.21 hop on 09-08 (node6, ~20 min
until the pod was deleted by hand) and the unplanned MCO reroll on 09-14 (node4, 5+ hours, MCD Degraded after
the first hour, five control-plane replicas plus mon-a and osd.0 Pending throughout). Same mechanism both
times: CNPG's primary PDB is `minAvailable: 1` over the one primary pod, so with a single instance the budget
can never be satisfied and the eviction retries forever.

Before touching it I wanted the 2-instance case pinned down rather than inferred from `media-postgres` (3
instances), because the replica PDB could plausibly block the *replica's* node instead. It cannot. CNPG 1.30
`pkg/specs/poddisruptionbudget.go`:

```go
// We should ensure that in a cluster of n instances,
// with n-1 replicas, at least n-2 are always available
if cluster == nil || cluster.Spec.Instances < 3 {
    return nil
}
minAvailableReplicas := int32(cluster.Spec.Instances - 2)
```

So at 2 instances there is no replica PDB at all, and the live `media-postgres` PDB confirms the formula
(3 instances → `media-postgres` minAvailable 1, allowed 1). The drain side is documented in
`docs/src/kubernetes_upgrade.md` for the same release: "If a node is to be drained and contains a cluster's
primary instance, a switchover happens ahead of the drain. Once the instance in the node is downgraded to
replica, the draining can resume. For single-instance clusters, a switchover is not possible, so CloudNativePG
will prevent draining the node."

The change is one value, `postgres.instances: 1 → 2` in `components/apps/immich/values.yaml` (`e460c61`).
Validation: `helm lint` clean, kubeconform 19 valid / 1 skipped (the CNPG CRD has no schema in the catalog),
and the read-only diff against the live object was exactly the one line:

```
-  instances: 1
+  instances: 2
```

**What CNPG did with it, which was not what I predicted.** I expected a `pg_basebackup` clone from the
primary. It seeded the new volume from this morning's volume snapshot instead — `immich-postgres-2` has
`dataSource=VolumeSnapshot/immich-postgres-daily-20260915043000` — via a short `immich-postgres-2-snapshot-recovery`
job, then replayed the WAL gap from the primary. The operator prefers the snapshot when one exists, which is
cheaper for a large database and made no difference at 0.74 GiB. Timeline from the poll:

```
16:09:07 phase=Creating a new replica            immich-postgres-2-snapshot-recovery-t829f@node4 Pending
16:09:23 phase=Waiting for the instances to become active   immich-postgres-2@node4 Pending
16:09:39 ready=2                                 immich-postgres-2@node4 replica Running
```

Settled state, ~35 s after ArgoCD picked the commit up:

```
instances=2 ready=2 phase=Cluster in healthy state primary=immich-postgres-1 healthy=[immich-postgres-1 immich-postgres-2] archiving=True/ContinuousArchivingSuccess
immich-postgres-1   node6   primary   Running
immich-postgres-2   node4   replica   Running
pdb: immich-postgres-primary  min=1  role=primary  allowed=0      <- the only PDB, and it no longer blocks a drain
pvc: immich-postgres-1 10Gi Bound, immich-postgres-2 10Gi Bound
```

The replica's own Postgres log, in order:

```
entering standby mode
redo starts at F/A7000060
consistent recovery state reached at F/A7000130
database system is ready to accept read-only connections
started streaming WAL from primary at F/B4000000 on timeline 1
```

Two follow-ons to remember. The daily 04:30 snapshot will now be taken on the standby by default
(`backup.target: prefer-standby`), so the `VolumeSnapshot` source PVC changes to whichever instance is the
replica at the time; the retention job keys on the `cnpg.io/scheduled-backup` label and does not care. And the
`PodDisruptionBudgetAtLimit` alert on `immich-postgres-primary` stays firing — it is structural on every CNPG
cluster here and was never the signal that a drain would stall.

## 2026-09-15 (later) — pinned to the Postgres minor, media down to 2 instances, and the primary was restarted in place

The CNPG Grafana dashboard put a number on something the manifests could not: `immich-postgres-1` on 18.3,
`immich-postgres-2` on 18.6. Same `imageName`, `cloudnative-vectorchord:18-1.1.1`, but that tag floats —
upstream tags every build `<cnpg-minor>-<vectorchord>` *and* `<major>-<vectorchord>` (`.github/workflows/docker.yml`,
`versions.yaml` currently `cnpg: 18.6`) — and `imagePullPolicy: IfNotPresent` meant node4 pulled today's build
for the new replica while node6 kept the one it cached in June. pgvector differed too, 0.8.6 vs 0.8.2, with the
database catalog at 0.8.2. Media was on the floating `postgresql:18` and, by luck, all 18.4 across two digests.

Fix (`872a5ca`): `postgresql:18` → `postgresql:18.6`, `cloudnative-vectorchord:18-1.1.1` → `18.6-1.1.1`, and
`media-postgres` from 3 to 2 instances in the same commit — at 2 the drain story is identical (switchover ahead
of the drain, no replica PDB), and the third copy bought only "still a standby after losing a node" for a 20Gi
image and ~250MiB. Lint clean, kubeconform 6+4 valid, live diff exactly the three lines.

Timeline, one poll every 20 s (times UTC):

```
16:24:16  immich  2/1  Waiting for the instances to become active        immich-postgres-2 Pending   <- replica first
16:24:41  immich  2/1  Primary instance is being restarted without a switchover
16:25:02  media   2/1  Waiting for the instances to become active        media-postgres-2 gone, -1 Pending (scale-down + image)
16:26:08  media   2/2  -1 replica Running on 18.6, -3 primary still 18.4
16:26:30  media   2/1  Primary instance is being restarted without a switchover
16:28:40  immich  2/2  healthy   1=18.6 2=18.6
16:30:09  media   2/2  healthy   1=18.6 3=18.6
```

**The part I had wrong: "a few seconds of reconnect".** Both clusters have `primaryUpdateStrategy: unsupervised`
and the default `primaryUpdateMethod: restart`, so CNPG restarted each primary *in place* on the new image
rather than promoting the freshly-rolled replica. Postgres was unavailable for roughly four minutes per cluster
(16:24:41 → 16:28:40 immich, 16:26:30 → 16:30:09 media). No consumer pod restarted — immich-server and the
servarrs reconnected on their own — but a `switchover` would have been seconds, and with two instances there is
now always a replica to switch to. `primaryUpdateMethod: switchover` is the follow-up (README TODO); it is a
spec field, no restart to apply it.

Settled state:

```
media-postgres   instances=2 ready=2 healthy primary=media-postgres-3 image=postgresql:18.6 archiving=True
  media-postgres-1  node6  replica      media-postgres-3  node4  primary      (media-postgres-2 and its PVC removed by the scale-down)
immich-postgres  instances=2 ready=2 healthy primary=immich-postgres-1 image=cloudnative-vectorchord:18.6-1.1.1 archiving=True
  immich-postgres-1 node6  primary      immich-postgres-2 node4  replica
pdb: only <cluster>-primary on each, allowed=0 (structural)
```

Still pending, user-run because it needs the postgres superuser: `ALTER EXTENSION vector UPDATE` on the immich
primary — `pg_extension` still says `vector=0.8.2` while the image's `vector.control` is `default_version = '0.8.6'`.
Harmless as is; it only matters when something wants a 0.8.6 feature or the next vchord bump runs its
`ALTER EXTENSION vchord UPDATE` + reindex against a mismatched catalog. Run the same evening (`ALTER EXTENSION`),
`pg_extension` now reads `vector=0.8.6 vchord=1.1.1`.

## 2026-10-24 — R2 base backups weekly

Operator ask: every backup to R2 weekly instead of daily. R2 holds exactly one kind of backup here, the barman-cloud
plugin's, for the three CNPG clusters (`grep -rl cloudflarestorage components` → `cnpg-clusters`, `immich`,
`homebox` values). Each has two parts, and only one of them has a cadence to change:

- **Base backups** (plugin `ScheduledBackup`, `method: plugin`): daily → weekly, all on Sunday and still staggered —
  homebox `0 30 2 * * 0`, immich `0 0 3 * * 0`, media `0 30 3 * * 0` (6-field cron, seconds first, `0` = Sunday).
- **WAL archiving**: continuous by nature, it is what makes point-in-time recovery possible. Unchanged. With weekly
  bases and `retentionPolicy: "30d"` the recovery window stays 30 days (**superseded the same day: 23d, see next section**); what changes is restore time, which now
  replays up to 7 days of WAL on top of the newest base. For these database sizes that is minutes.

The daily volumeSnapshot `ScheduledBackup`s stay daily: they are local Ceph snapshots, not R2. No alert depends on
base-backup age (`grep` for `last_available_backup`, `lastSuccessfulBackup`, backup-age rules in `components/`
found none), so nothing starts firing between Sundays.

## 2026-10-24 — retention 30d → 23d to fit the R2 lifecycle rule

The `psql-backup` bucket carries two R2 Object Lifecycle Rules, set in the Cloudflare dashboard (not in git; seen in
a screenshot of the bucket settings): "Default Multipart Abort Rule" (abort uploads after 7 days) and
"Delete more then 31 days" (prefix none → every object, delete after 31 days).

With daily base backups that rule and `retentionPolicy: "30d"` agreed. With weekly ones they do not: a restore to time
T needs the newest base taken before T plus the WAL since, and that base can be up to 7 days older than T. Restoring to
29 days ago needs a base up to 36 days old, which R2 has deleted at 31. The real window would have been ~24 days while
barman's catalog claimed 30.

Two fixes: raise the R2 rule to ~40 days (30 + 7 + margin), or keep 31 and shrink barman's window. Operator chose the
second: `retentionPolicy: "23d"` on `media-postgres-r2`, `immich-postgres-r2` and `homebox-postgres-r2`. A 23-day
recovery window needs a base at most 23 + 7 = 30 days old and WAL from then on, all under the 31-day rule. The R2
rule stays as the backstop if barman's own retention ever stops running.

## 2026-11-19 — operator 1.30.1 → 1.30.2, then switchover and minor-only Renovate

The operator approved InstallPlan `install-f8d7z` (`cloudnative-pg.v1.30.2`, waiting since 11-18 10:54Z; the
Subscription is Manual since 11-10). Release notes checked first: PG 14 dropped (we run 18.6), a 1.32 removal warning
for in-tree `barmanObjectStore` (all three clusters use the `barman-cloud` plugin), `leases` `delete` RBAC (OLM-managed),
fixes for snapshot-created replicas ignoring `backup_label`, switchover status retries and a frozen postmaster.

Watch (15 s poll, readonly SA; NEW = pod created after the upgrade):

```
12:47:08  new cnpg-controller-manager pod
12:47:20  all 3  Waiting for the instances to become active   replicas -1 recreated ("Creating new Pod to reattach a PVC")
12:48:07  all 3  Primary instance is being restarted without a switchover   replicas ready
12:48:22  homebox-2, media-3 primaries not ready; immich-2 from 12:48:37
12:51:11  media    healthy 2/2   primary media-postgres-3
12:51:27  homebox  healthy 2/2   primary homebox-postgres-2
12:51:42  immich   healthy 2/2   primary immich-postgres-2
```

Each primary was down about three minutes (`primaryUpdateMethod: restart`, the default), the same shape as the 18.6 roll
on 2026-09-15. ContinuousArchiving=True on all three afterwards. grafana-operator 5.25.0 → 5.26.0 was approved in the
same minute and reached Succeeded.

Two changes followed (operator: "rule + switchover"):

- **`primaryUpdateMethod: switchover`** (with `primaryUpdateStrategy: unsupervised`, already the default) in the three
  Cluster templates (`cnpg-clusters`, `immich`, `homebox`). A roll now promotes the already-updated replica instead of
  restarting the primary in place, so the outage is a switchover, and the primary changes node on every roll. Lint,
  render and kubeconform pass; `oc diff` needs patch rights the readonly SA lacks, so the live diff is the operator's.
- **Renovate proposes Postgres minors.** The rule that disabled `cloudnative-pg/postgresql`,
  `cloudnative-vectorchord` and `plugin-barman-cloud` is split in three: the two operand images get minor/patch PRs as
  one group "postgres minor", never automerged, with a PR note for `ALTER EXTENSION vector UPDATE` on immich; majors
  stay disabled; the plugin stays disabled (vendored manifest). Docker versioning keeps the `-1.1.1` vectorchord suffix
  fixed, so a vectorchord version change stays manual. The first PR should be 18.6 → 18.7 (1.30.2's new default
  image, CVE fixes).

The switchover change closed README TODO "CNPG: `primaryUpdateMethod: switchover`" (open since 2026-09-15; it said
"spec field, no restart to apply", and that held: after the push all three Clusters read `switchover` and no instance
pod was recreated). The TODO is removed in the follow-up docs commit.

## 2026-11-20 — facts moved from CLAUDE.md and the README TODO

The repo-level `CLAUDE.md` and the README TODO list were trimmed on 2026-11-20. These are the facts about this topic that left them, quoted as whole sentences as they stood at commit 94f34f1 so the history stays with the topic.

### From CLAUDE.md

**Node drain and unplanned rerolls**

- **Never run a 1-instance CNPG cluster on the master pool** — its primary PDB blocks every drain. media-postgres and immich-postgres run 2 instances since 2026-09-15; homebox-postgres (added 2026-10-24) started with 2.

**Session hygiene**

- The 2026-06-08 incident: I proposed shipping CNPG `barmanObjectStore` as a follow-up — when CNPG-native backup had already been shipped 2026-05-18 with a passing 2026-05-20 restore drill, fully documented in `blog/blog-cnpg-draft.md`.

### From the README TODO

**Add CNPG `ContinuousArchiving` + per-node egress to the standard health sweep (HIGH; surfaced 2026-07-30)**

- **Add CNPG `ContinuousArchiving` + per-node egress to the standard health sweep (HIGH; surfaced 2026-07-30)** — **CNPG half SHIPPED:** the `ContinuousArchiving` assertion is in CLAUDE.md's start/end-of-session sweep and runs every session.
- Every check is cluster-scoped, and a per-node egress break is invisible to all of them: the node is `Ready`, the ovnkube-node pod is `8/8 Ready`, Postgres is `Running` (it serves fine — only *archiving* breaks), Ceph is benign-`HEALTH_WARN`, ArgoCD is `Healthy`.
- **Cheap fix, do this first:** add to the sweep (and to CLAUDE.md's start/end-of-session procedure) a one-liner per CNPG cluster asserting `ContinuousArchiving=True`, plus a per-node pod→external reachability check.

**CNPG WAL-archiving alerting**

- **CNPG WAL-archiving alerting — PRIMARY alert SHIPPED 2026-07-08; PVC-fill backstop is a platform-metric gap** (surfaced by the 2026-07-02 node4 outage).
- **Shipped**: `CNPGWALArchiveFailing` (warning, 15m) + `CNPGWALArchiveFailingCritical` (critical, 1h) per archiving cluster, on `increase(cnpg_pg_stat_archiver_failed_count[15m]) > 0` — the direct "R2 push is failing" signal, no idle-DB false positive. Rules in `components/apps/cnpg-clusters/templates/prometheusrule-wal-archive.yaml` (media) + `components/apps/immich/templates/prometheusrule-wal-archive.yaml` (immich) — **one per namespace because UWM enforces namespace-isolation on user rules**; both evaluate in user-workload Prometheus (where CNPG metrics live). This fires with **days of lead** before the PVC fills, so it supersedes the originally-planned PVC-%used alert for this failure mode.
- **Narrowed 2026-08-06:** the platform Prometheus PVCs are now structurally mitigated rather than alerted — `retentionSize` (38GiB platform / 7GiB UWM) in `components/cluster-config/monitoring-config/values.yaml` bounds those TSDBs by disk, so they can't fill regardless of series growth.
- The 2026-08-06 `KubePersistentVolumeFillingUp` on `prometheus-k8s-db-prometheus-k8s-1` (85% at rest, ~90% at compaction peaks, on a 15d-steady-state TSDB) was the second concrete instance of this class after the media-postgres WAL fill; (3) **node `NotReady`** is already covered by the platform `KubeNodeNotReady` default.
- **PromQL-verified on UWM 2026-07-08**: `failed_count` binds for both clusters (labels `namespace`/`pod`), `increase[15m]=0` both (healthy, not firing), last-archive 4–6 min ago. Notably media's `failed_count=3` (historical) with `increase=0` — live proof the `increase()>0` form avoids the false-fire a bare `>0` threshold would latch on.
- **Residuals (NOT buildable as a UWM rule):** (2) a true **PVC `%used`** alert needs platform `kubelet_volume_stats_*` (not visible to UWM, and no platform default exists) — belongs to platform monitoring.
- Residual (2) now scopes to the *other* PVCs (alertmanager 1Gi, app PVCs).
- **Re-raised 2026-10-20, operator agreed to track it: the uncovered PVC with the widest blast radius is zot's `data-zot-0`** (48.9 GiB, 18.6 GiB free on 2026-10-20).

## 2026-11-24 — the jobs' `oc` moves to origin-cli 5.0

Renovate #144 wanted `quay.io/openshift/origin-cli:4.22` → `:5.1`. `5.1` was built the same day for a release this cluster does not run, so the jobs got `5.0@sha256:9a76702b…` instead: built 2026-11-13 from `openshift/oc` `release-5.0`, kubectl 1.36.5, CentOS Stream 10 base. A `renovate.json` rule (`allowedVersions: "<5.1"`) holds the tag at the cluster's minor until the next OKD minor upgrade.

The image has `oc`, `bash`, `awk`, `date`, `seq`, `sleep`, `base64`, `curl` and `python3`, but no `openssl` (so `synology-cert-sync`'s `ose-cli` stays a separate TODO). The digest pin means the pull goes past zot's cache.

In `cnpg-snapshot-retention` the script now names `backups.postgresql.cnpg.io`. The bare `backup` would be ambiguous with OADP's `backups.velero.io`, and because the `get` sends stderr to `/dev/null`, a wrong resolution would print "nothing prunable" and complete green. The verify step requires each cluster's line to show a total of ≥ 7.

In `logging-stack` the image change moves the `sudops.pl/storage-secret-inputs` hash, so the `loki-secret-translator` Sync hook re-runs; the Secret write is a no-op `oc apply` when the data is the same.

## 2026-11-25 — origin-cli 5.0 verified, homebox added to snapshot retention

The first `cnpg-snapshot-retention` run on `quay.io/openshift/origin-cli:5.0@sha256:9a76702b…` (05:30Z, Job `cnpg-snapshot-retention-29926410`) pruned for real, with the resource now qualified as `backups.postgresql.cnpg.io`:

```
cutoff=2026-11-18T05:30:01Z floor=7 dryRun=false
media/media-postgres: 8 backups, 1 beyond floor, 1 pruned
immich/immich-postgres: 8 backups, 1 beyond floor, 1 pruned
done: 2 pruned, dryRun=false
```

Both totals clear the floor of 7, which is the check the origin-cli plan asked for (a wrong `backup` resolution would have printed 0 and still completed).

Reading that log showed a gap that predates it: `homebox-postgres` has a daily `volumeSnapshot` ScheduledBackup (05:00) but was never in `values.clusters`, so nothing pruned it. It held 33 scheduled snapshot backups, the oldest from 2026-10-24, 26 of them past the 7-day cutoff. Added `homebox/homebox-postgres` to `values.clusters` (one more Role + RoleBinding, in `homebox` only). The first run after the sync prunes about 26 RBD snapshots of a small volume in one go, then 1 a day like the others. The 05:00 backup finishes well before the 05:30 run.

## 2026-12-15 — CNPG and grafana-operator Subscriptions back to Automatic

Operator decision: `installPlanApproval: Automatic` for `cnpg-system/cloudnative-pg` (`operatorhubio-catalog`, `stable-v1`) and `grafana/grafana-operator` (`community-operators`, `v5`), after a month on Manual (since 2026-11-10, when every Subscription went Manual). The okderators and test-catalog Subscriptions stay Manual. Trade-off accepted: a new CNPG operator version installs unsupervised and rolls the instance manager in every Postgres cluster (media, immich, homebox; 2 instances each, so a switchover per cluster), at whatever hour the catalog poll (24 h) picks it up. At the switch, CNPG had InstallPlan `install-dqxxh` pending for `cloudnative-pg.v1.30.3` (from v1.30.2); grafana-operator was at its head, v5.26.0.

### 2026-12-15 09:20–09:32Z — first rolls on Automatic: 1.30.3, then 1.31.0, by switchover

The pending `install-dqxxh` (`cloudnative-pg.v1.30.3`) was not approved by the Manual → Automatic switch itself: the Subscription read `Automatic` from 09:20:42Z and the InstallPlan stayed `approved=false`. The operator approved it at ~09:22:50Z. Then OLM, now on Automatic, found `cloudnative-pg.v1.31.0` in `stable-v1` and installed it unprompted (`install-vfbdn`; new operator pod 09:30:24Z, CSV `InstallSucceeded`). **Automatic on `stable-v1` follows minor releases, not just patches.** 1.31.0 lists Kubernetes 1.35–1.37 (cluster: 1.36), `minKubeVersion` 1.31.0. Notable in its notes: `automountServiceAccountToken: false` on instance Pods, the status port TLS-only, ECDSA P-384 default certificates for new clusters, a switchover now waits for the candidate to reach the LSN the old primary published.

Both rolls used `primaryUpdateMethod: switchover` (set 2026-11-19), the first operator upgrades since. Per cluster, read every 15 s (`currentPrimary`, pod start times) and from events:

| | 1.30.3 | 1.31.0 |
|---|---|---|
| media | replica `-1` restarted 09:26:28 → switchover to `-1` by 09:27:24 → old primary `-3` upgraded | `-3` (replica) recreated 09:30:28 → switchover back to `-3` ~09:31:20 → `-1` recreated 09:31:43 |
| immich | `-1` 09:26:27 → switchover to `-1` by 09:27:24 | `-2` 09:30:26 → switchover back to `-2` ~09:31:20 → `-1` 09:31:35 |
| homebox | `-1` 09:26:28 → switchover to `-1` by 09:27:40 | `-2` 09:30:27 → switchover back to `-2` 09:30:57 → `-1` 09:31:25 |

Operator log at 09:30:57Z: `The primary needs to be restarted, we'll trigger a switchover to do that`. Events: `Switchover … Initiating switchover to homebox-postgres-2 to upgrade homebox-postgres-1`. Four primary handovers per cluster in about five minutes, against one ~3-minute in-place primary restart per cluster on 2026-11-19. The primaries ended on the same pods as before (`media-postgres-3`, `immich-postgres-2`, `homebox-postgres-2`), which made a start/end comparison look like "no switchover"; the 15 s watch shows both. All three `Cluster in healthy state` by 09:32:15Z, 2/2 ready, `ContinuousArchiving=True` on all three afterwards; 55/55 apps Synced/Healthy, no pod outside Running.

## 2026-12-21 — R2 restore broken since CNPG 1.31: the plugin's restore sidecar is not injected

Found by the restore drill that gates the Immich v4 upgrade (`docs/superpowers/plans/2026-12-21-immich-v4.md`, Task 1). The drill manifest is the 2026-07-06 one, with only the operand image moved to the live `18.6-1.1.1`:

```bash
oc apply -f tests/immich-postgres-restore-drill.yaml          # 16:06Z, operator
oc -n immich get cluster immich-postgres-drill -o jsonpath='{.status.phase}'
# Cluster is unrecoverable and needs manual intervention       (from 16:07:05Z)
oc -n immich logs immich-postgres-drill-1 -c bootstrap-instance --previous
# "msg":"restore error","error":"while restoring cluster: no plugin supports the restore job hooks capability"
```

The pod `immich-postgres-drill-1` sat in `Init:CrashLoopBackOff` on its `bootstrap-instance` init container. It had no `plugin-barman-cloud` sidecar; the live primary has one.

**Cause.** CNPG 1.31.0, installed unsupervised on 2026-12-15 (section above), bootstraps new instances, recovery included, in an init container of the instance Pod instead of a separate Job (cloudnative-pg/cloudnative-pg#11319, release notes "Instances are bootstrapped by an init container, not a Job"). plugin-barman-cloud v0.13.0, which runs here (`components/operators/cnpg-barman-plugin/`, vendored manifest, bumped by hand), injects its restore sidecar only into recovery Jobs, so nothing in the new flow advertises the restore capability. The plugin fixed this in plugin-barman-cloud#1025 ("Serve restore hooks from the instance sidecar", merged 2026-08-27), first released in v0.15.0 (2026-09-03); v0.15.1 (2026-09-30) and v0.16.0 (2026-11-09) also carry it. The same symptom was reported for another CNPG plugin, cloudnative-pg/klio#197.

**Effect.** Every plugin-based restore from R2 fails on this cluster since 2026-12-15, for media, immich and homebox alike. WAL archiving and base backups are unaffected (`ContinuousArchiving=True` on all three). Local volume-snapshot restores do not go through the plugin, but an online snapshot's recovery needs the WAL archive (1.31 release notes), so only a cold snapshot restores without it. The Immich v4 upgrade stops at its restore gate until this is fixed.

## 2026-12-21 — plugin v0.16.0: rollout and restore drill

Plan `docs/superpowers/plans/2026-12-21-barman-plugin-0.16.0.md` (local, gitignored). v0.16.0 rather than v0.15.1 (the smallest release with plugin-barman-cloud#1025) because v0.16.0 also carries #993: `wal-restore` uses timeline-aware end-of-WAL markers, so after a timeline change it no longer risks missing child-timeline WAL. Every switchover here starts a new timeline.

**Re-vendor.** Upstream `manifest.yaml` v0.16.0 over `components/operators/cnpg-barman-plugin/templates/plugin.yaml`, then the OpenShift patch (delete the controller container's `runAsUser: 10001` and `runAsGroup: 10001`). `diff` against the download: exactly those two lines. Upstream v0.13.0 → v0.16.0 is 61 lines: the ObjectStore CRD gains optional `s3AddressingStyle`, `s3Credentials.sseCustomerKey` and `zstd`, plus three CEL validations that only apply when those are set (none of the three ObjectStores sets them; read before the push), controller-gen v0.21.0 → v0.23.0; the config Secret is renamed (`plugin-barman-cloud-5kkd8f288d`, `SIDECAR_IMAGE` = `ghcr.io/cloudnative-pg/plugin-barman-cloud-sidecar:v0.16.0`); controller image `:v0.16.0`. `helm lint` clean, kubeconform 16 valid (CRD skipped), operator `oc diff` showed only the CRD, the Deployment image and secretKeyRef, and the new Secret. Commit `745760d`.

**Rollout, untouched.** CNPG reads the plugin's sidecar image through its Evaluate hook as pod-spec drift and rolled all three clusters at once, by switchover (watched every 15 s):

| | new replica started | switchover | old primary recreated | healthy |
|---|---|---|---|---|
| homebox | 16:32:14 | → `-1` by 16:33:40 | 16:33:49 | 16:34:12 |
| immich | 16:32:14 | → `-1` by 16:33:40 | 16:34:00 | 16:34:27 |
| media | 16:32:14 | → `-1` by 16:33:56 | 16:34:10 | 16:34:59 |

Controller pod `barman-cloud-5b8b95f46-qmmkd` on v0.16.0 from 16:31:44Z, 0 restarts, no `Forbidden` events; ArgoCD pruned the old Secret. immich's `ContinuousArchiving` read False at 16:33:40 and True at 16:33:56, around its promotion. Each new primary's v0.16.0 sidecar logged `Archived WAL file` for the promotion `.partial` segment (homebox 16:33:32, immich 16:33:44, media 16:33:56), no errors.

**Restore drill, again.** `oc apply -f tests/immich-postgres-restore-drill.yaml` at 16:38Z. The drill pod got the v0.16.0 sidecar (recovery-only clusters are injected since #1025), recovered from the R2 base + WAL, then CNPG restarted it without a switchover at 16:43:10 to drop the sidecar, healthy at 16:43:26Z (about 5 minutes; 2.5 in July on 147 MB). Parity, drill vs live primary `immich-postgres-1`:

```
immich-postgres-drill-1: 29914|3|672 MB|29666|42585
immich-postgres-1:       29914|3|672 MB|29666|42585
```

(assets | users | database size | smart_search rows | face_search rows). R2 restore works again on CNPG 1.31.
