# Synology DS418 → TrueNAS SCALE — build, migration, cutover

Working notes for standing up the DIY TrueNAS box and moving three volumes off the
Synology (and one off CephFS) onto it. Chronological, appended as the work happens.

Upstream planning that this draft executes against:

- vault `_memory/chats/homelab/2026-06-22-syno-truenas-migration-plan.md` — the migration plan
- vault `Runbooks/TrueNAS SCALE — NAS setup and best practices.md` — the setup runbook
  (**`status: DRAFT`, `last_tested: null`** — this build is its first execution, so every
  prescribed command is simultaneously the plan and the thing being validated)
- vault `Infrastructure/Homelab/NAS build.md` — the hardware BOM
- vault `Runbooks/Ceph-safe shutdown — power event.md` — the NUT-triggered shutdown path

## 2026-08-25 — read-in, and the decisions that are one-way doors

The replacement **Supermicro X11SCH-F** landed. Context: the original X11SCA-F was confirmed
dead 2026-07-30 (CPU-core VRM / platform power sequencing — three separate Coffee Lake CPUs
all no-POST with 12.2 V present at the EPS), refunded in full by eBay. The Xeon E-2146G was
exonerated by that same three-CPU test. TrueNAS **25.10.6 Goldeye Community** is installed and running on the new board
(dashboard confirmed 2026-08-25: hostname `truenas`, Xeon E-2146G @ 3.50 GHz / 12 threads,
all 12 cores ~35-38 °C at idle, **31.3 GiB total available reported as ECC**).

### Parts status as of today

| Part | Status |
|---|---|
| Supermicro X11SCH-F (C246, mATX) | on hand, running |
| Xeon E-2146G (6C/12T, 80 W) | on hand, bench-verified genuine |
| Samsung 2× 16 GB DDR4-2666 ECC UDIMM (M391A2K43BB1) | **installed** — dashboard reports 31.3 GiB "(ECC)" |
| Mellanox ConnectX-4 MRT0D 2×25G + 3 m Extralink SFP+ DAC | **on hand** |
| Lanberg SC01-5204-12B 4U chassis + 6× HGST 4 TB | **on hand** |
| Intel DC S3510 480 GB (boot) | on hand |
| be quiet! Pure Power 13 M 550 W | on hand |
| CyberPower CP1600EPFCLCD UPS | **NOT on hand** — gates the migration, see below |

### Decisions taken today

**Vdev drives: 6× HGST 4 TB.** The notes contradicted each other — the 2026-06-22 migration
plan called for mixing in 3 ex-Ceph pulls "so it isn't a pure age-cohort", while the NAS-build
and rack notes said plainly "6× HGST + cold spares". The mix branch is not a drive-selection
preference: those 3 drives are **`osd.3–5` and are in service right now**, backing
`cephfs-bulk-hdd` (media `/data`, 4 Ti) *and* the RGW-on-HDD data pool (Loki chunks). CLAUDE.md's
own note says the HDD tier *keeps* earning via RGW after the media move — it is not being
decommissioned. Taking those drives would gate pool creation behind a full Ceph HDD teardown:
CRUSH rule change, RGW data pool move, CephFS recreate needing the manual
`ceph fs new … --force`. Weeks, not days. **Resolved: 6× HGST; the Ceph HDD tier is untouched.**

**Encryption: none.** One-way door at dataset creation. Rejected because it interacts badly
with the recorded NUT unattended-shutdown design — an encrypted pool needing a key at import
does not come back cleanly after a power event unless key escrow is solved in the same breath.
Media is re-downloadable; the genuinely valuable ~2 TB gets its confidentiality from the
offsite borg/restic repo instead.

**Pool topology (carried from the plan, unchanged):** one pool, single 6-wide RAIDZ2 vdev,
~14.5 TiB usable, 2 bays left deliberately free as `zfs send | recv` runway (a RAIDZ vdev's
drive count can never shrink, so fewer-bigger is rebuild-only). `ashift=12` confirmed at
creation (immutable), LZ4 always on, `atime` off, dedup off. No SLOG, no L2ARC, no LACP.

### The UPS is not optional, and it moves a gate

The setup runbook's own phase order puts **NUT (Phase 7) before migration (Phase 9)**, and the
whole recorded power design has TrueNAS as **NUT master for the rack**. Steps 19–20 of the
migration make TrueNAS a hard dependency for live-serving Immich and Jellyfin, in a
**non-hot-swap, no-backplane chassis** where any drive swap is a full power-down.

So the gate is not "NUT waits for the UPS" — it is **the irreversible cutovers wait for the
UPS**. Split accordingly:

- **Proceed now, UPS-independent:** everything through pool → datasets → shares → snapshots /
  scrub / SMART → hardening, plus the non-disruptive bulk pre-stage from the Synology (source
  stays read-only and intact).
- **Hold for the UPS:** the Immich library cutover and the media `/data` reflip.

`keepers` (50 Gi) is the cheap rehearsal and can go early — it proves the whole
StorageClass + PVC-delete + data-placement pattern on a volume nobody misses.

### Gaps found in the existing plan

Surfaced by an adversarial completeness pass over the vault notes + repo. Recording them here
because each is a real hole, not a style note:

1. **The Synology's daily 03:00 USB Copy job for Immich loses its source.** It is explicitly the
   local "oops/deletion" leg of 3-2-1 — incremental, delete-source OFF, so files deleted on the
   source are *retained* on the exFAT USB SSD. The moment the library moves, that job has
   nothing to copy, and nothing in the notes designs a TrueNAS replacement. ZFS snapshots on
   `<pool>/immich` are **not** a substitute — same pool, and Golden Rule 2 says snapshots are
   not backups.
2. **No DS418 audit exists.** No `/etc/exports` inventory, no `synopkg list` / Package Center
   audit, no SMB/AFP/iSCSI/Time Machine share list, no user/permission dump, and — most
   practically — **no used-vs-free capacity figure**. The plan reaches "wipe the Synology's
   drives" with no inventory gate upstream. A Phase-A0 audit is required before any bulk copy.
3. **From pool creation until the offsite leg exists, the pool is copy #1 with no configured
   copy #2**, spanning the irreversible cutovers. The runbook's Phase 6 "Replication / off-box
   — *the actual backup*" row was dropped. The cheap fix the notes already name: point
   replication at the Synology while it is still in service.
4. **The Ceph-safe-shutdown script's CONFIG block is wrong for this cluster.** It names
   `node1-3` at `192.168.1.4–.6` and `CEPH_NS=openshift-storage`; the real cluster is
   node4/5/6 at `192.168.1.7–.9`, Ceph in `rook-ceph`, toolbox `deploy/rook-ceph-tools`. As
   written it would cordon nothing, find no toolbox, skip `noout`, and power the nodes off
   ungracefully — the exact outcome it exists to prevent. **Fix before the UPS lands.**
5. **No `VolumeSnapshotClass` for `nfs.csi.k8s.io`**, so OADP/Velero CSI snapshots of NFS-backed
   PVCs fail (`PartiallyFailed`). Moving media `/data` onto NFS adds a *third* PVC to that blind
   spot. Options recorded: ship a VolumeSnapshotClass, or set `snapshotVolumes: false` for those
   PVCs.
6. **`<pool>/apps` is never created** in either dataset layout, yet the NUT tooling is specified
   to live at `/mnt/<pool>/apps/nut/` (deliberately on the pool, because `/root` and `/etc` do
   not survive TrueNAS updates).
7. **`tank/backups` vs `tank/backup` is a name collision, not a complement.** The runbook's
   `backups` = "targets for other machines' backups", no offsite policy; the migration plan's
   `backup` = 128k/zstd/frequent snapshots/**offsite YES**. One keystroke apart, different
   purposes. A machine-backup tree accidentally inheriting the offsite policy is a 2 TB borg
   repo that quietly is not 2 TB any more.
8. **`csi-driver-nfs` version drift.** `Chart.yaml` requests 4.13.4, the untracked `Chart.lock`
   pins 4.11.0, the vendored tarball is 4.11.0. Local `helm template` therefore renders
   something different from what ArgoCD pulls fresh at sync — resolve and commit the lock
   *before* editing this chart during a migration.

### Certificate / DNS path — already built, needs porting not designing

> **Superseded in part, 2026-09-09.** The *shape* below still holds and the
> wildcard still covers the name. The **delivery mechanism does not** — the
> "open" transport question at the end of this section was answered later by
> unrelated work, against this plan. See "certificates for TrueNAS and its
> apps" at the end of this draft before acting on anything here.


Verified live rather than assumed:

```
$ oc get certificate -A -o jsonpath=…
cert-manager/homelab-wildcard  dns=["*.homelab.sudops.pl","homelab.sudops.pl"]  secret=homelab-wildcard-tls

$ oc -n cert-manager get secret homelab-wildcard-tls -o jsonpath='{.data.tls\.crt}' | base64 -d | openssl x509 -noout -subject -ext subjectAltName -enddate
subject=CN=*.homelab.sudops.pl
X509v3 Subject Alternative Name:
    DNS:*.homelab.sudops.pl, DNS:homelab.sudops.pl
notAfter=Oct 21 11:24:57 2026 GMT
```

So `truenas.homelab.sudops.pl` is covered with **zero new cert-manager work**. The delivery
mechanism is a port of the shipped `components/cluster-config/synology-cert-sync/` chart — daily
CronJob, cross-namespace RBAC on the Secret, fingerprint-gated so it no-ops until LE renews,
replaces the cert *by id* so service bindings survive. Swap the DSM API calls for TrueNAS
middleware calls. **Open:** which API generation 25.10 Goldeye exposes — SCALE has been moving
from REST v2.0 to a JSON-RPC websocket API, so `certificate.create` +
`system.general.update{ui_certificate}` is the right *shape* but not yet the right transport.

DNS is `ansible/technitium/group_vars/all.yml` → `homelab_records`, code-only via the role
(never the Technitium or TrueNAS web UI).

### OADP as the CephFS→NFS move mechanism — considered, rejected for the bulk move

Raised as an option. Velero's `velero.io/change-storage-class` ConfigMap genuinely is the
sanctioned way to change a PVC's backend, since `storageClassName` is immutable. Rejected for
the media move on capacity grounds:

- The `daily` Schedule has been **`paused: true` since 2026-06-08** (the Loki-WAL-fills-Ceph
  incident), with an open TODO to ship `excludedNamespaces` before un-pausing.
- Velero's data mover targets **RGW, which lives on the same 3 HDD OSDs as the CephFS EC pool**.
  Live figures today: 13.54 TB raw total, 6.27 TB used, **7.27 TB available**. Staging ~1.5 TiB
  of media through RGW means ×3 replication ≈ 4.5 TiB raw, landing on the same spindles as the
  source. That is structurally the same failure shape as the incident that paused the schedule.

A copy Job mounting both PVCs (both RWX) and rsync'ing directly is less machinery and stages
nothing. **Where OADP does earn its place: un-pause it *after* the migration, once TrueNAS
exists as a proper off-cluster BSL** — which retires the "backing up to the same disks" problem
that made the pause necessary in the first place.

### Still blocked on operator input

- NFS VLAN concrete numbers: VLAN ID, subnet, TrueNAS address, per-node addresses on
  `enp1s0f1np1`, CRS317 port, access-vs-trunk. **Nothing in any note assigns any of these** —
  the Homelab IP plan has no TrueNAS row and the Port Access Plan still lists the Synology on
  the CCR2004's `ether1-2`.
- TrueNAS management address on VLAN 5, and whether it inherits `192.168.1.2` when the Synology
  is sold or takes a fresh address permanently. This is what `synology-cert-sync`'s replacement,
  the Technitium `nas` record, and Gatus all key off.
- Pool name. Both runbooks say `tank`; the Ceph-safe-shutdown script hardcodes `/mnt/pool/…` in
  its body while writing `/mnt/<pool>/` in its prose. **Not cosmetic** — it is baked into the
  NUT shutdown command stored in the TrueNAS config DB, into every dataset path, and into the
  `nfs-csi` StorageClass `share` parameter, **which is immutable**.
- The DS418 audit numbers (gap 2 above), specifically used-vs-free, which decides whether the
  ~7 TiB Synology bulk and the ~1.5 TiB CephFS `/data` are distinct or overlapping bodies of
  data. Distinct puts ~10.3 TiB against an ~11.6 TiB working ceiling (80 % of 14.5 TiB) before
  any growth or snapshot reserve.

## 2026-08-25 (later) — pre-pool hardware verification

Ran the runbook's pre-pool checks against the live box. All four open unknowns from the
read-in closed, and one unexpected finding.

### ECC is genuinely active, not merely present

The distinction matters and is worth stating once: the TrueNAS dashboard's "(ECC)" label and
`dmidecode`'s `Error Correction Type: Single-bit ECC` both only prove **ECC-type DIMMs are
installed**. Neither proves the memory controller is *running* in ECC mode and reporting
corrections. The proof is EDAC registering a memory controller:

```
root@truenas[~]# ls /sys/devices/system/edac/mc/
mc0  power  subsystem  uevent
root@truenas[~]# grep . /sys/devices/system/edac/mc/mc0/{ce_count,ue_count}
/sys/devices/system/edac/mc/mc0/ce_count:0
/sys/devices/system/edac/mc/mc0/ue_count:0
```

`mc0` present = ECC active. Zero correctable and zero uncorrectable errors. Both
`M391A2K43BB1-CTD` sticks seen, 2 of 4 slots populated. **The runbook's hard gate is cleared.**

### Boot device resolved — it is the S3510

An open unknown in the notes was whether the running install sat on the intended Intel DC
S3510 or on the test NVMe:

```
root@truenas[~]# zpool status boot-pool
  pool: boot-pool
 state: ONLINE
        NAME        STATE     READ WRITE CKSUM
        boot-pool   ONLINE       0     0     0
          sdg3      ONLINE       0     0     0
```

`sdg` = `INTEL SSDSC2BB480G6`, 447.1 G, `ROTA=0`, WWN `0x55cd2e414d882542`. `SSDSC2BB…G6` is
the DC S3510 480 GB. It is on the intended device — no reinstall needed.

### All 8 SATA ports enumerate; 7 populated, 1 free

```
[    1.581618] ata1: SATA link up 6.0 Gbps
[    1.581638] ata7: SATA link down
[    1.581658] ata4: SATA link up 6.0 Gbps
[    1.581702] ata5: SATA link up 6.0 Gbps
[    1.581722] ata3: SATA link up 6.0 Gbps
[    1.581739] ata2: SATA link up 6.0 Gbps
[    1.581758] ata6: SATA link up 6.0 Gbps
[    1.581774] ata8: SATA link up 6.0 Gbps
```

Seven links up = 6 HDD + 1 boot SSD; one free port. Confirms the no-HBA decision empirically
rather than by datasheet.

### Unexpected: the 6 HGST drives are already two cohorts

| Serial | WWN | Cohort |
|---|---|---|
| K7GE89HL | `0x5000cca269c60801` | A |
| K7GEX0MR | `0x5000cca269c65202` | A |
| K7GE897L | `0x5000cca269c607f9` | A |
| K7GEWZLR | `0x5000cca269c651e2` | A |
| K4KSH3VL | `0x5000cca25df4f3d2` | **B** |
| K4KTDL9L | `0x5000cca25df55eae` | **B** |

HGST allocates WWNs sequentially, so `269c6…` and `25df…` are different production runs —
a 4 + 2 split. This matters because the *entire* motivation for the 2026-06-22 plan's
"mix in 3 ex-Ceph pulls" idea was avoiding a pure age-cohort. **The 6× HGST set is already
not one.** Suggestive rather than proven — `Power_On_Hours` from the SMART baseline is what
settles it — but it removes the last argument for touching `osd.3–5`.

### DDF superblocks: check before writing anything

`HUS726040ALA610` is the same model family CLAUDE.md documents as carrying **DDF
firmware-RAID superblocks** on used datacenter pulls. On the cluster those auto-assembled an
md raid0 on insertion, and a broken array hung kernel disk-stats long enough to wedge
kubelet's cAdvisor → ~31 false alerts including **critical** `etcdMembersDown` and
`ClusterVersionOperatorDown`. Different box, identical superblocks.

Read-only check first (`-n` is a dry run — reports signatures, touches nothing):

```bash
cat /proc/mdstat
mdadm --examine --scan
for d in sda sdb sdc sdd sde sdf; do echo "== $d"; wipefs -n /dev/$d; done
```

If DDF appears: `mdadm --stop /dev/md*`, then `wipefs -a` on the affected drives, **then**
burn-in. Wiping after a burn-in that ran against an auto-assembled array proves nothing.

### Burn-in

`badblocks` needs **`-b 4096` on >2 TB drives** or it aborts with "Value too large for defined
data type". Run all six in parallel under tmux so an SSH drop does not kill it.

```bash
tmux new -s burnin

# baseline FIRST — this is the comparison point, and it is unrecoverable afterwards
for d in sda sdb sdc sdd sde sdf; do smartctl -a /dev/$d > /root/smart-baseline-$d.txt; done
grep -HE "Power_On_Hours|Reallocated_Sector|Current_Pending|Offline_Uncorrect|Reported_Uncorrect" \
  /root/smart-baseline-*.txt

# destructive write test — single random pattern ~15 h; drop -t random for the
# full 4-pattern sweep (~60 h) if the stronger test is wanted on used pulls
for d in sda sdb sdc sdd sde sdf; do
  badblocks -wsv -b 4096 -c 32768 -t random -o /root/bb-$d.log /dev/$d &
done
```

Then SMART long tests and a delta against the baseline. **Any growth in
`Reallocated_Sector_Ct`, `Current_Pending_Sector` or `Offline_Uncorrectable` means the bin,
not the pool** — with used pulls that is the entire point.

The UPS shipping window is the right time to spend on this: it is the one multi-day job on
the critical path that costs nothing but wall-clock.

## 2026-08-25 (evening) — network decision reversed, and a chart drift caught on the way

### NFS goes on the Ceph backnet, not a dedicated VLAN

The 2026-06-22 plan said NFS traffic would go on a **new dedicated VLAN** on the nodes' spare
10G port `enp1s0f1np1`, "explicitly NOT the Ceph backnet (VLAN 10), to preserve the backnet's
'no other hosts' invariant". **Reversed today, deliberately.**

I had drafted a VLAN 15 / `192.168.15.0/24` proposal (VLAN 20 was unavailable — it is IoT in
the vault's VLAN plan). The operator pushed back: use the backnet for the 10G SFP+ and
frontnet for management. That is the better call, for a reason I had under-weighted:

- **It eliminates the most dangerous step in the migration.** A dedicated VLAN needs
  `enp1s0f1np1` brought up on all three nodes — an nmstate enactment, which is precisely the
  `br-ex.forwarding` cascade trigger documented in CLAUDE.md's network pre-flight. On the
  backnet the nodes **already** hold `192.168.10.2/3/4` on `enp1s0f0np0`, so the mount is
  on-link. **No NNCP change at all.**
- **The bandwidth objection does not survive contact with the numbers.** The bulk migration
  reads from the Synology, which is **1G-attached** — capped ~118 MB/s, under 10 % of a 10G
  backnet. Ceph replication and, more importantly, OSD heartbeats keep ample headroom. The
  "no other hosts" invariant was guarding against congestion the source link makes impossible.

Settled addressing:

| | |
|---|---|
| TrueNAS NFS | `192.168.10.5` — clear of nodes (`.2-.4`), `ceph-shim` (`.16-.18`), and **outside the `192.168.10.128/25` Multus pod range** |
| TrueNAS mgmt | `192.168.1.25` on onboard 1G, VLAN 5 — pinned by a **MikroTik DHCP reservation**, not a TrueNAS static (see the 19:30 section) |
| MTU | **9000**, and raise that CRS317 port's L2MTU to 9214 to match the three node-storage ports. TCP MSS negotiation would hide a 1500/9000 mismatch — it would "work" while silently losing jumbo on the one link that most benefits |
| Pool | `tank` |

**Accepted costs, recorded so they are not rediscovered as surprises:**

1. **Ceph and the NAS now share a failure domain.** A backnet incident takes out both at once.
   Two in the last two months: node6's NIC came back `DOWN` after a reboot (2026-07-25), and
   the 10G switch firmware upgrade flapped every node's link (2026-08-07). During those, the
   NAS stops being an independent fallback.
2. **TrueNAS holds an interface on frontnet *and* backnet**, bridging two otherwise-isolated
   segments. It does not route by default — do not enable `ip_forward` on it.
3. The spare `enp1s0f1np1` on each node stays unused. That is fine; it remains runway.

### Shipped: additive TrueNAS StorageClasses, gated off

`components/storage/nfs-csi/` now renders `nfs-truenas-media` and `nfs-truenas-immich`
alongside the existing `nfs-csi`, behind `truenas.enabled` (default `false`) — the same
inert-until-enabled gating precedent as the CNPG R2 work.

**Additive, not a mutation of `nfs-csi`.** StorageClass `parameters` and `reclaimPolicy` are
immutable, and a PVC's `storageClassName` is immutable too — so a backend migration is a
delete+recreate of both, never an edit. Keeping both classes live for the whole overlap means
rollback is "point the PVC back", not "re-edit a class". `reclaimPolicy: Retain` matches
`nfs-csi` and `cephfs-hdd`: deleting a PVC must never destroy data.

### Caught on the way in: csi-driver-nfs version drift

CLAUDE.md warns about exactly this shape and it was live here:

```
Chart.yaml   → csi-driver-nfs 4.13.4
Chart.lock   → 4.11.0        (gitignored, so not reviewable)
charts/*.tgz → 4.11.0        (stale vendored tarball)
```

So a local `helm template` rendered **4.11.0** while ArgoCD, which runs `helm dependency
update` fresh at sync time, deployed **4.13.4**. Confirmed against the cluster:

```
$ oc -n nfs-csi get pods -o jsonpath='…{.image}…' | sort -u
registry.k8s.io/sig-storage/nfsplugin:v4.13.4
```

Harmless in itself — 4.13.4 is what `Chart.yaml` asked for and it is Synced + Healthy. But it
means **every local diff review of this chart was reviewing fiction**, which is not acceptable
now that media and Immich are about to depend on it. That is the same mechanism as the
2026-06-12 Rook v1.20 CSI outage: an unreviewed subchart version reaching the cluster because
the local render disagreed with the deployed one.

Fixed the same way Rook was: `helm dependency update` (pulls the real 4.13.4 tarball,
regenerates the lock), then un-gitignore `components/storage/nfs-csi/Chart.lock` so the
deployed subchart version is pinned and reviewable. Local render now matches live.

```
$ helm template nfs-csi components/storage/nfs-csi/ --set truenas.enabled=true | grep nfsplugin
          image: "registry.k8s.io/sig-storage/nfsplugin:v4.13.4"
$ … | kubeconform -strict -ignore-missing-schemas …   # exit 0
```

Net cluster change: **zero**. ArgoCD was already running 4.13.4; the repo now says so.

### Burn-in: tmux does not work in the TrueNAS web shell

`tmux new -s burnin` exited instantly and leaked terminal capability responses into zsh
(`1;2c`, `0;276;0c`, `10;rgb:ffff/ffff/ffff` → `zsh: command not found: 1`). Those are DA1 and
OSC-11 *replies* — the signature of tmux querying a terminal that cannot answer, i.e. the
web-UI shell rather than a real SSH pty.

TrueNAS SCALE is systemd-based, so transient units are the better tool anyway — no TTY
needed, survives disconnect, real exit status afterwards:

```bash
for d in sda sdb sdc sdd sde sdf; do
  systemd-run --unit=burnin-$d \
    badblocks -wsv -b 4096 -c 32768 -t random -o /root/bb-$d.log /dev/$d
done
systemctl list-units 'burnin-*'
journalctl -u burnin-sda -f
```

`--collect` deliberately omitted so failed units persist for inspection.

> **Correction (2026-08-27):** `-t random` did **not** survive into the running
> process — see the 08-27 entry below. What actually ran is the block above
> minus `-t random`, i.e. the 4-pattern default. The ~61 h ETA computed on
> 08-26 is correct *because of* that; had `-t random` applied, it would have
> been one pattern and ~15 h.

## 2026-08-25 (late) — config-as-code: why `midclt`, not REST, not Terraform

Burn-in is running (all six drives, full 4-pattern `badblocks`, ~70 h), so the
useful work is the configuration layer. The question was simply "Ansible or
Terraform?" and the answer turned on one fact neither option advertises.

### The finding that decided it

TrueNAS has two management APIs, and the older one is on a clock:

| API | Status on 25.10 | Reachable from `ansible.builtin.uri`? |
|---|---|---|
| REST `/api/v2.0/` | **Deprecated in 25.04, REMOVED in TrueNAS 26** | Yes |
| JSON-RPC 2.0 over WebSocket | Current | **No** — `uri` is HTTP-only |

Verified empirically on the box before designing anything:

```
$ curl -sk -o /dev/null -w 'v2.0  -> %{http_code}\n' https://localhost/api/v2.0/system/info
v2.0  -> 401
$ curl -sk -o /dev/null -w 'current -> %{http_code}\n' https://localhost/api/current/system/info
current -> 404
```

`401` means present-but-unauthenticated; `404` means the path shape is not used.
So REST **works today**. But iX's own docs say *"The TrueNAS REST API was
deprecated in TrueNAS 25.04. Full removal of the REST API is planned for
TrueNAS 26"*, TrueNAS 26 is already at **BETA.3**, and from 25.10.1 the box
raises a **daily alert** every time REST is used. Its 25.10 coverage is also
already incomplete — the OpenAPI spec has no ZFS snapshot endpoints at all.

That kills the obvious approach. Copying `roles/technitium-config` verbatim —
`ansible.builtin.uri` against a documented REST surface — would have been a
half-hour job, and would have been a scheduled rewrite at the next major
upgrade, on a box that is about to become a hard dependency for live Immich and
Jellyfin.

### What was chosen: `midclt` over SSH

`midclt` is the middleware's local CLI, talking to the same method surface over
a UNIX socket — it is what the web UI drives. Properties that matter here:

- **Indifferent to the HTTP→WebSocket transition.** Code written now still works
  after the 26 upgrade.
- **Stays inside the all-builtin invariant.** Verified: the entire topic uses
  only `ansible.builtin.{command,assert,set_fact,debug}`.
- **No API key at all.** It authenticates as root on the box, so **SSH access is
  the credential**. The vault shrinks to SMTP settings only.
- **Honest change reporting**, which the technitium precedent does not have:
  `ansible.builtin.uri` hardcodes `changed = False` unless `dest:` is used, so
  every API task in `technitium-config` reports `ok` forever whether or not it
  mutated anything. `command` + explicit conditionals gives a real play recap,
  which is what makes drift visible under a code-only culture.

Rejected, with reasons:

- **`ansible.builtin.uri` + REST** — the tempting copy-paste. Expiry date.
- **Terraform** — the field is eight single-maintainer providers with no iX
  involvement. The most capable (`PjSalty/truenas`, the only one covering
  NUT) is a 4-month-old repo modelling pool creation as an opaque
  `topology_json` blob that names disks as raw `sda`/`sdb` — on a box whose boot
  device is also SATA, against a repo rule of never `/dev/sdX`, always by-id.
  The most-downloaded (`dariusbakunas`, 44k) is archived and REST-only. And it
  would add a state file to a repo with no Terraform, i.e. a second place for
  drift to live next to a NAS whose live state `midclt` can just read.
- **`arensb.truenas` collection** — fails the all-builtin invariant first, but
  fails on merit too: no pool module, no replication module, and open 25.10
  breakage. Mechanically it is a wrapper around `midclt` on the target — so this
  approach is the same transport minus the broken wrappers.
- **`config.save` as the source of truth** — that is DR, not IaC. A SQLite DB in
  a tar: not diffable, not reviewable, not partially applicable, and restoring
  reboots the box. With `secretseed: true` it decrypts every stored credential
  and can never live in this repo; without it, every password silently resets.
  It also does not carry the pool. Scheduled off-box artifact, not source of truth.

### Shipped: `ansible/truenas/`

Mirrors `ansible/technitium/` in shape — same three-playbook split, same
per-topic `.gitignore` + `vars/vault.yml.example`, same README structure.

```
ansible/truenas/
├── inventory.yml            # host truenas @ 192.168.1.25, truenas_admin, NO become
├── group_vars/all.yml       # ALL declarative inputs
├── vars/vault.yml.example   # SMTP only — no api key exists in this topic
├── playbook.yml             # full convergence (needs vault)
├── check.yml                # read-only state report (NO vault)
└── roles/
    ├── truenas-storage/     # assert pool, converge datasets
    ├── truenas-system/      # timezone, NTP, alert email
    ├── truenas-shares/      # NFS exports + service
    └── truenas-tasks/       # scrub, SMART, periodic snapshots
```

The middleware is a **CRUD API, not a declarative one**, which dictated the
task shapes. Two namespace shapes exist: *singletons* (`<ns>.config` +
`<ns>.update`) that genuinely no-op on re-assert, and *collections*
(`<ns>.query` + `.create`/`.update`/`.delete`) whose identity is an integer id
with no natural key — so a blind re-run would happily stack duplicate NFS
exports. Every collection task therefore queries first and matches on a natural
key we choose (dataset path, export path, pool id).

**The pool is asserted, never created.** `pool.create` is the most dangerous
method on the box: re-run against an existing name it errors, and re-run against
wiped disks it would silently build a new empty pool where the old one was. The
storage role fails loudly if `tank` is absent and tells the operator to create
it by hand. Deliberately not automated even behind a guard — the research could
not confirm that `pool.create`'s name-collision validator fires *before*
`format_disks`, and "probably validates first" is not a bet worth taking with
six drives of data behind it.

`ashift` appears nowhere in the role: it is a per-vdev, create-time-only ZFS
value that cannot be changed afterwards under any circumstance. Representing it
as desired state would be a lie. It is recorded in the README as a property of
the creation event instead.

### Gaps recorded rather than papered over

- **NFS exports ship without `maproot`/`mapall`.** The two current consumers
  write with different UID shapes — Immich under OpenShift's injected random
  namespace UID, the servarr apps as PUID/PGID 0 — and both work against DSM
  today. Reproducing both needs deliberate mapping plus dataset ACLs, which
  depends on users/groups converging first (the middleware resolves `maproot`
  via `user.get_user_obj` at validation time). Users are out of scope for now,
  so **each write shape must be tested before a cutover window, not inside one.**
- **`keepers` was initially missed** from the dataset list despite being a live
  50 Gi NFS consumer (`keepers/keepers-data-pvc`). Added.
- **`tank/backups` vs `tank/backup`** resolved by having no `backups` at all —
  the two source notes used names one keystroke apart for different purposes
  (machine-backup targets vs the offsite-replicated tree), and a machine-backup
  tree inheriting the offsite policy is a borg repo that quietly is not the size
  you think.
- **`tank/apps` added** — the NUT tooling has to live on the pool because
  `/root` and `/etc` do not survive TrueNAS updates. Neither source dataset
  layout had it.
- **Network config is out of scope.** Automating the network of a box you reach
  *over* that network is how you lock yourself out, and TrueNAS's
  commit-then-confirm rollback does not survive an Ansible run whose connection
  has already dropped.
- **SSH hardening is out of scope.** `ssh.update` restarts sshd — the transport
  the run depends on. 25.10 also has no `rootlogin` parameter (stale blog posts
  still cite one); root login is per-user via `user.update`. `check.yml` reports
  the state instead of enforcing it.

Validation:

```
$ ansible-playbook -i inventory.yml playbook.yml --syntax-check   # clean
$ ansible-playbook -i inventory.yml check.yml    --syntax-check   # clean
$ grep -rhoE "[a-z_]+\.[a-z_]+\.[a-z_]+:" ansible/truenas/ | grep -v '^ansible\.builtin\.'
(empty — all-builtin invariant holds)
```

Nothing has been run against the box yet: the pool does not exist until burn-in
finishes, and `truenas-storage` will correctly refuse to proceed until it does.

## 2026-08-25 (19:30) — why the 10G interface would not take an IP

Symptom: setting an IPv4 address on `enp2s0f0np0` "does not apply properly" — the
UI accepts it, `midclt call interface.update` returns the updated record, and the
address never appears in `ip -br a`.

### It was not the MTU

That was my first hypothesis and it was wrong. `interface.query` shows the live
kernel MTU already at 9000 while the desired value is unset:

```
enp2s0f0np0    dhcp=True  desired=-  live=-  mtu=None->9000
```

Jumbo had applied and survived. Only the address failed.

### The actual cause: TrueNAS's interface DB is authoritative AND exclusive

`/var/log/middlewared.log`, one commit cycle:

```
18:13:24 InterfaceService.configure()  Configuring interface 'enp2s0f0np0'
18:13:24 InterfaceService.configure()  enp2s0f0np0: adding 192.168.10.10/255.255.255.0
18:13:24 InterfaceService.sync()       Interfaces in database: enp2s0f0np0
18:13:24 InterfaceService.unconfigure() Unconfiguring interface 'eno1'
18:13:24 InterfaceService.unconfigure() Unconfiguring interface 'eno2'
18:13:24 InterfaceService.unconfigure() Unconfiguring interface 'enp2s0f1np1'
18:14:24 InterfaceService.sync()       Interfaces in database: NONE
18:14:24 InterfaceService.unconfigure() Unconfiguring interface 'enp2s0f0np0'
18:14:25 RouteService.sync()  ERROR  Failed adding 192.168.1.1 as default gateway:
                                     NetlinkError(101, 'Network is unreachable')
```

Read the third line: **`Interfaces in database: enp2s0f0np0`** — exactly one. Any
interface NOT in TrueNAS's config database is **unconfigured on every apply**.
`eno1` came up via DHCP at install time and was never committed, so it exists
only as a `dhclient` lease. So the sequence is:

1. `commit` applies the 10G address **and tears down `eno1`**,
2. the default gateway (`192.168.1.1`, reachable only via `eno1`) becomes
   unreachable — hence the `NetlinkError(101)`,
3. connectivity validation fails, and at **exactly +60 s** the rollback timer
   fires and wipes everything back to `Interfaces in database: NONE`.

`interface.checkin` returned `null` (success) but could not save it: by the time
it ran, the network it was meant to validate had already been dismantled. The
same mechanism explains the earlier UI attempts.

Confirmed by querying the box directly — after the rollbacks, **nothing** is
managed and the working default route belongs to dhclient, not TrueNAS:

```
eno1           dhcp=True  desired=-  live=['192.168.1.25']  mtu=None->1500
eno2           dhcp=True  desired=-  live=-                 mtu=None->1500
enp2s0f0np0    dhcp=True  desired=-  live=-                 mtu=None->9000
enp2s0f1np1    dhcp=True  desired=-  live=-                 mtu=None->1500
gw4 = (unset)   ns1 = (unset)   domain = local
```

### The fix, and the trap inside the fix

`eno1` must be **in the database** before any commit touches the 10G port.

The obvious move — give `eno1` a static address — contains its own trap: changing
the management IP in the same commit drops the SSH session mid-apply, so
`interface.checkin` never runs and the whole thing rolls back at +60 s. The
failure looks identical to the original bug.

Chosen instead (2026-08-25): **a MikroTik DHCP reservation pinning `eno1` to
`192.168.1.25`**, and telling TrueNAS to manage the interface *as DHCP*. That
puts `eno1` in the database (so it stops being torn down) without ever changing
the address, so the session survives the apply and the check-in lands. The
address is pinned at the router, which is where reservations belong anyway.

Also worth recording: the management address had already drifted `.67 → .25`
between two screenshots during this session. An unpinned mgmt IP would have
broken the cert-sync CronJob and the Technitium `nas` record later.

## 2026-08-25 (20:00) — the ansible role, validated against the real box

Three corrections that only surfaced by running it rather than reasoning about it.

**1. `become` was unnecessary, and would have hung the playbook.** I had written
`ansible_become: true` on the assumption that `midclt` needs root. It does not:

```
$ sudo -n true
sudo: a password is required          <-- would have hung every run

$ id
uid=950(truenas_admin) gid=950(truenas_admin) groups=950(truenas_admin),544(builtin_administrators)

$ for m in interface.query pool.query pool.dataset.query sharing.nfs.query \
           system.general.config service.query; do
    printf "%-26s " "$m"; midclt call $m >/dev/null 2>&1 && echo OK || echo DENIED
  done
interface.query            OK
pool.query                 OK
pool.dataset.query         OK
sharing.nfs.query          OK
system.general.config      OK
service.query              OK
```

Membership in **`builtin_administrators` (gid 544)** is what authorises the
middleware socket. So the whole topic runs **unprivileged** — no `become`, no
become-password in the vault, no sudo prompt. Recorded in `inventory.yml` with a
warning not to "fix" a future permission error by adding `become`: if a method is
refused, the account's ROLE is the thing to look at.

**2. The SSH key is `id_rsa`, not `vadz_key`.** The Technitium topic uses
`vadz_key`; the TrueNAS admin account was set up with a different key. Copying the
inventory verbatim produced `Permission denied (publickey)`.

**3. Two Jinja bugs in `check.yml`, both caught only by execution.**

```
'>' not supported between instances of 'int' and 'str'
```
`|` binds tighter than `>`, so `x | length > 0 | ternary('PRESENT','ABSENT')`
parses as `length > ('PRESENT')`. Needs explicit parens.

```
object of type 'dict' has no attribute 'healthy'
```
`ternary` evaluates **both** branches eagerly, so `_pool.healthy` was evaluated
even when the pool was absent and `_pool` was `{}`. Jinja's inline `if/else` is
lazy; `ternary` is not. Both `--syntax-check` and `helm lint`-style static checks
pass straight over these — only running it finds them.

Result, against the live box:

```
$ ansible-playbook -i inventory.yml check.yml
TASK [Report]
ok: [truenas] => {
    "msg": [
        "version   : TrueNAS-25.10.6",
        "pool      : ABSENT - create it by hand first, see README",
        "datasets  : (none)",
        "nfs       : (none)"
    ]
}
PLAY RECAP
truenas : ok=5  changed=0  unreachable=0  failed=0
```

`changed=0`, and the pool guard correctly refuses with the right instruction.
The transport, the unprivileged `midclt` path and the JSON parsing are all
validated — before the pool exists, which is the right time to find out.

Burn-in still running: all six units `active running`.

## 2026-08-25 (20:15) — storage network live, and the last failure was the switch

After the interface-database fix landed, the address stuck past the rollback
window but `ping 192.168.10.2` still failed:

```
From 192.168.10.10 icmp_seq=1 Destination Host Unreachable
```

That wording matters. On a **directly-attached** subnet, "Destination Host
Unreachable" sourced from *your own address* is not a routing failure — it is
the local kernel reporting that **ARP got no reply**. Confirmed:

```
$ ip neigh show dev enp2s0f0np0
192.168.10.2 FAILED

$ ip -s link show enp2s0f0np0
RX:  bytes packets errors dropped  missed   mcast
    220472    1016      0       0       0    1016     <-- ALL RX is multicast
TX:  bytes packets errors dropped carrier collsns
    111158     442      0       0       0       0

$ ethtool enp2s0f0np0 | grep -iE "speed|link detected"
Speed: 10000Mb/s
Link detected: yes
```

**Zero unicast received, 1016 of 1016 RX packets multicast.** A healthy 10G link
hearing broadcast chatter from *some* VLAN while being invisible to the nodes —
the signature of a port sitting in the wrong VLAN (broadcast noise from frontnet
rather than silence from a dead link). Nothing left to fix on TrueNAS; it was the
CRS317 port's VLAN membership plus its `l2mtu`, neither of which had been set for
this new port. The three node-storage ports had been done back on 2026-05-21.

Useful trick for finding which physical port a DAC landed in, without tracing
cables: look the MAC up in the switch's bridge host table.

```
/interface/bridge/host/print where mac-address=E8:EB:D3:10:76:CE
```

After the switch-side fix — VLAN 10 untagged + `pvid=10` + `l2mtu=9214`, matching
the node ports:

```
$ for n in 2 3 4; do ping -c2 -W2 -q 192.168.10.$n; ping -c2 -W2 -q -M do -s 8972 192.168.10.$n; done
node@192.168.10.2   std=0% packet loss   jumbo9000=0% packet loss
node@192.168.10.3   std=0% packet loss   jumbo9000=0% packet loss
node@192.168.10.4   std=0% packet loss   jumbo9000=0% packet loss

$ ip neigh show dev enp2s0f0np0
192.168.10.2 lladdr ec:0d:9a:75:a5:d8 REACHABLE
192.168.10.3 lladdr ec:0d:9a:75:a6:88 REACHABLE
192.168.10.4 lladdr ec:0d:9a:75:a6:e0 REACHABLE
```

`-M do -s 8972` is the test that matters and it is worth insisting on: 8972 bytes
of payload plus 28 of header is exactly a 9000-byte frame, and `-M do` sets DF so
no hop is allowed to fragment it. Without it, standard pings pass on a 1500-byte
path and the jumbo misconfiguration only surfaces later as NFS silently
black-holing large writes — mid-migration, on 7 TiB.

**The storage network path is done.** TrueNAS `192.168.10.10/24` on the Ceph
backnet, MTU 9000, all three nodes reachable at both frame sizes. Repo updated:
`components/storage/nfs-csi/values.yaml` now points at `.10` (the earlier `.5`
was a plan, `.10` is what exists).

### Running total of what this evening actually cost

Three separate faults stacked on one symptom ("the IP won't apply"), and only the
last one was where anyone would have looked first:

1. **`eno1` not in the interface database** → every commit tore down management
   and the default gateway → connectivity validation failed → +60 s rollback.
   Fixed by making `eno1` a managed DHCP record (no address change, so the SSH
   session survived to run `checkin`) plus a MikroTik reservation pinning `.25`.
2. **MTU was never the problem** — it had applied and persisted at the kernel
   level the whole time. I suspected it first and was wrong.
3. **The CRS317 port was in the wrong VLAN with a default `l2mtu`.**

The lesson worth keeping: `interface.update` returning the updated record proves
only that the *desired config* was stored. The `state` sub-object is the live
kernel, and when the two disagree the middleware log is the only place the reason
appears — none of it surfaces as an error from `commit` or `checkin`, both of
which returned `null` (success) throughout.

### Address allocation — and a collision I proposed and did not catch

`192.168.1.13` is **allocated to `dns-slave`**, confirmed by the operator
2026-08-25. It has been earmarked there since the Technitium migration:
`ansible/technitium/inventory.yml` carries a commented `dns-slave` stub with
`ansible_host: 192.168.1.13`, and `blog-technitium-dns-migration-draft.md`
references it in three places.

I proposed `.13` for the TrueNAS management address earlier the same day, having
already read that inventory file in the same session. The collision never
happened only because DHCP moved the box's lease `.67 -> .25` and we pinned `.25`
at the router instead — luck, not diligence. Recording it because the fix is
mechanical: **check `ansible/*/inventory.yml` before proposing any LAN address**,
since that is where reservations actually live; the vault's IP-plan table stops
at `.12` and calls everything above it "Reserved DHCP", which is no longer true.

Frontnet allocations as they actually stand:

| IP | Host |
|---|---|
| .1 | Gateway (MikroTik CCR2004) |
| .2 | Synology DS418 (until sold) |
| .3 | Mac mini |
| .4–.6 | old node1-3 |
| .7–.9 | node4/5/6 |
| .10–.11 | reserved, future node7-8 |
| .12 | dns-master (Technitium primary) |
| **.13** | **dns-slave** — RPi 3B+, not yet built |
| **.25** | **truenas** — MikroTik DHCP reservation |

Two doc-drift items fixed in `blog-technitium-dns-migration-draft.md` while
confirming this: the secondary's IP was still recorded as *"TBD (likely
192.168.1.13)"*, and the hardware was still described as an **RPi Zero 2W** in
three places — superseded 2026-08-19 in favour of an RPi 3B+ (the Zero 2W has no
Ethernet at all, 512 MB, and a ~2026-12-04 ship date on what is currently a
single point of failure).

Naming note: the operator called it `dns-slave`; the repo consistently uses
`dns-slave`, which is both the modern DNS term and what Technitium's own UI
calls the zone type. Keeping `dns-slave` in code unless told otherwise.

## 2026-08-26 — burn-in at ~19 h: the ZCAV curve says the drives are fine

TrueNAS's per-disk I/O graph for `sda` (HUS726040ALA610, serial K7GE89HL) over
the first 19 hours:

| Pass | Window | Duration |
|---|---|---|
| Pattern 1 write | 17:45 → 01:30 | ~7.75 h |
| Pattern 1 read | 01:30 → 09:00 | ~7.5 h |
| Pattern 2 write | 09:00 → in progress | — |

Each pass starts at **191 MiB/s** and declines smoothly to **~100 MiB/s**. That
is the **ZCAV** curve — zoned constant angular velocity. Outer tracks hold more
sectors per revolution than inner ones, so sequential throughput falls roughly
by half as the head walks inward. It is the expected shape for a healthy
spinning disk, and 191 MiB/s is at spec for a 4 TB 7200 rpm SATA drive.

**What matters is what is NOT in the trace.** On a drive with latent defects you
see sawtooth dips where reads are retried, sudden cliffs, or plateaus where the
drive stalls. There are none. The write and read passes trace the *same* curve,
so there is no asymmetric weakness either — a drive that writes fine and reads
badly (or vice versa) shows two different shapes.

For a 5-year-old datacenter pull at 43,361 power-on hours, that is about as good
as the mechanics can look.

### Revised ETA, measured rather than estimated

One full pattern (write + read) ≈ **15.25 h**. `badblocks -w` runs four patterns
(`0xaa`, `0x55`, `0xff`, `0x00`), so 8 half-passes ≈ **61 h** total — close to
the ~70 h originally guessed, now measured from the machine instead. Started
2026-08-25 17:45, so it completes **early Friday 28 Aug**. At the time of the
graph it was ~19 h in, on half-pass 3 of 8: **~31 % done**.

All six units confirmed `active`:

```
$ systemctl list-units 'burnin-*'
sda active | sdb active | sdc active | sdd active | sde active | sdf active
```

Note the progress percentages badblocks writes to stderr land in journald, which
`truenas_admin` cannot read without sudo — so the TrueNAS disk graph is actually
the better instrument here, and it shows pass boundaries the text output would
not make obvious at a glance.

**Still to do when it finishes:** SMART long test on all six, then diff against
the baselines captured before the run (`/root/smart-baseline-*.txt`). Any growth
in `Reallocated_Sector_Ct`, `Current_Pending_Sector` or `Offline_Uncorrectable`
against the zeros recorded on 2026-08-25 means that drive does not go in the
pool. Only then is `truenas-storage`'s pool assert satisfiable.

## 2026-08-27 — measuring badblocks progress without root, and a dropped flag

At ~40 h in, the `sda` disk graph showed **six** completed sawteeth and a seventh
starting — alternating write (magenta) and read (blue), each tracing the same
191 → 100 MiB/s ZCAV curve as on day one. Still no dips, cliffs or plateaus on
any pass.

Six sawteeth is the interesting number. A single-pattern run (`-t random`) is
**two** half-passes. Six means the flag was not in effect.

### Confirming it

`systemctl status` prints the real cgroup command line, and that needs no
privilege:

```
$ systemctl status burnin-sda --no-pager -l | tail -3
     CGroup: /system.slice/burnin-sda.service
             └─10144 /sbin/badblocks -wsv -b 4096 -c 32768 -o /root/bb-sda.log /dev/sda
```

No `-t random`. **`systemd-run` did not eat it** — that was my first theory and
it is wrong: `-w`, `-s`, `-v`, `-b`, `-c` and `-o` all survived, and if
`systemd-run` were permuting options past the command name it would have
rejected `-w` outright (it has no such option). systemd's `getopt_long` optstring
carries a leading `+`, which disables permutation precisely so a wrapped
command's own flags pass through untouched. The flag was therefore lost in the
shell, before `systemd-run` was invoked — most plausibly while fixing the
missing `;` before `done` in the original paste.

**Consequence: the drives get a better burn-in than specified.** Four
solid/alternating patterns (`0xaa`, `0x55`, `0xff`, `0x00`) exercise every bit
cell in both states; one random pattern does not. The cost is wall-clock only,
~58 h against ~15 h, and it was 78 % spent by the time anyone noticed. Nothing
to decide.

### The measurement that actually answers "how far along?"

Everything badblocks emits about progress on this box is root-only: the `-o`
logfile lands in `/root`, the stderr percentages go to journald (`truenas_admin`
is in neither `adm` nor `systemd-journal`), and `/proc/<pid>/io` belongs to root.
`sudo` wants a password, and the box is Ansible-managed code-only, so
interactive escalation is not the move.

But `/proc/diskstats` and `/sys/block/<d>/size` are both world-readable, and
their ratio is an exact pass count:

```bash
SZ=$(cat /sys/block/sda/size)
for d in sda sdb sdc sdd sde sdf; do
  awk -v d=$d -v sz=$SZ '$3==d {printf "%s rd=%.2f wr=%.2f\n", d, $6/sz, $10/sz}' /proc/diskstats
done
```

`$6` is sectors read, `$10` sectors written, both in 512 B units — the same unit
as `/sys/block/*/size`, so the division is unitless and needs no scaling. On a
raw unpooled disk badblocks is the only writer, so the counters are clean.

```
dev  rd_pass  wr_pass
sda  3.00  3.19      sdd  3.00  3.15
sdb  3.00  3.43      sde  3.00  3.23
sdc  3.00  3.25      sdf  3.00  3.27
```

Exactly three read passes everywhere and a fraction over three writes: the run
is inside **W4**, the final write pass, with only **R4** after it. `rd_pass`
being 3.00 on all six — not 2.97, not 3.04 — is itself a small proof that
nothing is being retried.

### Final ETA, integrating the curve instead of averaging it

Averaging the ZCAV curve flatters the remainder, because the 81 % of W4 still
outstanding is the *slow* inner-LBA part. With throughput linear in LBA,
`v(x) = 190 − 90x` MiB/s, pass time is `S·∫dx/v(x)`:

- full pass: `S·(1/90)·ln(190/100)` = 7.56 h (measured: 7.29 h — close enough)
- rest of W4 (x = 0.19 → 1): 6.4 h
- R4 in full: 7.6 h

**≈ 14.0 h remaining**, so all six complete **Friday 28 Aug, ~02:45–03:15**
(sdd trailing, sdb leading). Unchanged from the 08-26 estimate, now confirmed
from the kernel's own counters rather than read off a graph.

**Lesson worth keeping:** when a long-running job's own progress output is
locked behind privilege you have deliberately not granted yourself, look for a
kernel counter that is world-readable instead. `/proc/diskstats` answered a
question the process's logfile, journal and `/proc/<pid>/io` all refused to.

## 2026-08-28 — burn-in done; and TrueNAS 25.10 deleted SMART out from under the role

Eight sawteeth, then flat. All four `badblocks` patterns complete.

```
$ systemctl list-units 'burnin-*' --all
(empty)

dev  rd_pass  wr_pass
sda  4.00  4.00      sdd  4.00  4.00
sdb  4.00  4.00      sde  4.00  4.00
sdc  4.00  4.00      sdf  4.00  4.00
```

Two independent confirmations. `--collect` was deliberately omitted when the
units were created, so a **failed** transient unit would still be sitting there
in `failed` state — an empty list is the success signal, not an absence of
information. And `rd=4.00 wr=4.00` exactly, on all six: four write passes, four
read passes, no fractional overshoot from retried I/O.

48 full-surface traversals across six 4 TB drives. ~87 TB written and verified,
zero anomalies in the throughput trace.

One thing I am **not** claiming: that this proves a clean surface. I am not
certain `badblocks` exits non-zero merely for *finding* bad blocks (as opposed
to failing to run), so "no failed units" is weaker evidence than it looks. The
bad-block lists in `/root/bb-*.log` are root-only. SMART is the real verdict.

### Which is where the day went sideways

The plan said "SMART long test on all six, diff against the baselines". That
step does not exist on this platform any more.

```
$ midclt call smart.test.query
Method does not exist
$ midclt call core.get_methods | grep -i smart
(nothing)
$ systemctl list-units '*smart*' --all
(empty)
$ midclt call disk.query | jq '.[0] | keys' | grep -i smart
(nothing)
$ smartctl -H /dev/sda
Smartctl open device: /dev/sda failed: Permission denied
```

No `smart.*` namespace, no smartd unit, no smartd process, no SMART fields on
the disk record. Not a permissions artefact either — `disk.wipe` *is* in the
method list, so this account is not being filtered down.

That is a big claim (a whole subsystem removed), and I had already been wrong
once this week by trusting a truncated source, so I checked upstream rather
than my own probing. It holds: **TrueNAS 25.10 "Goldeye" removed SMART test
scheduling — UI and API both.** smartmontools stays installed, existing
schedules are rewritten as **cron tasks** on upgrade, and the suggested
replacements are user-managed cron or the Scrutiny app.

**We are a fresh install, so nothing was migrated. Nothing tests these drives
and nothing reads the results. There is no default.**

### What this broke in code I had already written

`roles/truenas-tasks/` called `smart.test.query` and `smart.test.create`. It
would have hard-failed the first time the operator ran `playbook.yml` — caught
here only because the burn-in finishing sent me looking for the SMART step.

Worse, `group_vars/all.yml` already had:

```yaml
truenas_smart_short_cron: "0 3 * * 0"
truenas_smart_long_cron:  "0 4 1 * *"
```

…as **cron strings**, which the role never read — it built `schedule:` dicts
instead. So the variables were dead *and* the code was dead, in opposite
directions, and neither `--syntax-check` nor a lint pass can see either.

### The replacement

Three `cronjob.create` entries, which is the same mechanism upstream migrates
to. Idempotency key is `description`, because middleware identity is an integer
id.

| Job | Schedule | stdout | Purpose |
|---|---|---|---|
| SMART short, all disks | Sun 03:00 | hidden | quick weekly check |
| SMART long, all disks | 1st 04:00 | hidden | full surface monthly |
| SMART health report | daily 07:00 | **mailed** | reads results, mails only on trouble |

The third job is the one that matters. `smartctl -t` only *starts* a test; the
result lands hours later, and with smartd gone nothing would ever look at it.
Scheduling tests without scheduling a reader is how you get a drive that has
been failing its self-test for a month in silence.

It stays quiet by design — TrueNAS only mails a cron job whose stdout is
non-empty, so healthy runs produce no mail at all:

```sh
for d in $(smartctl --scan | cut -d" " -f1); do
  smartctl -H -l selftest "$d" >/dev/null 2>&1; rc=$?
  [ $((rc & 152)) -ne 0 ] && echo "SMART ALERT $d rc=$rc"
done; true
```

**Why 152 and not "any non-zero".** smartctl's exit status is a bitmask. 152 =
8 (disk failing now) + 16 (prefail attribute below threshold now) + 128 (a
self-test logged an error). Deliberately excluded: 32 ("attribute was below
threshold **in the past**") and 64 ("errors present in the ATA error log").
These are 43,000-hour datacenter pulls — both bits are plausibly set from a
previous life, and a daily mail that always fires is a daily mail you learn to
delete unread. Alert fatigue is the failure mode being designed against, not
disk failure.

Verified by substituting a fake `smartctl`:

```
FAKE_RC=0   -> (silent)
FAKE_RC=64  -> (silent)      # historical log noise, correctly ignored
FAKE_RC=8   -> SMART ALERT /dev/sda rc=8
               SMART ALERT /dev/sdb rc=8
```

`cut -d" " -f1` rather than `awk '{print $1}'` is not stylistic: the command is
a single-quoted YAML scalar that gets JSON-encoded into a `midclt` argv, and
keeping single quotes out of it removes an entire class of escaping bug. Same
lesson as the `synology-cert-sync` f-string earlier this week, applied before
it bit rather than after. All three commands are `sh -n` clean.

### Still operator-run

`smartctl` needs root; `truenas_admin`'s sudo wants a password; the box is
code-only. So the post-burn-in verification — long test on all six, then diff
against `/root/smart-baseline-*.txt` — is the operator's to run. The cron jobs
above make it the *last* time that is true: from then on the schedule and the
reader are both in git.

### The verdict: six for six

```
== sda .. sdf  (identical on all six)
  5 Reallocated_Sector_Ct   0x0033   100   100   005    Pre-fail  Always  -  0
197 Current_Pending_Sector  0x0022   100   100   000    Old_age   Always  -  0
198 Offline_Uncorrectable   0x0008   100   100   000    Old_age   Offline -  0
```

Zero, zero, zero — on every drive. `WORST` is 100 as well, so none of these ever
dipped even transiently.

**The baseline diff turned out to be unnecessary, and provably so.**
`Reallocated_Sector_Ct` is a *monotonic* counter: it only grows. Reading 0 today
mathematically requires it to have been 0 on 2026-08-25. Zero is the floor, so
there is nothing a diff could reveal. Worth remembering as a general shortcut —
for a monotonic counter, a current reading at the floor makes the baseline
comparison redundant.

The other two are *not* monotonic (pending sectors can clear), so in principle
one could have spiked and resolved mid-run. But any sector permanently remapped
would appear in `Reallocated`, and that is 0; and a weak sector *recovered* by
being rewritten is exactly what a destructive write test is for. Conclusion
either way: **no sector on any of the six was remapped across ~87 TB of
writes**, on 43,000-hour datacenter pulls. Better than I expected.

## 2026-08-28 (cont.) — the pool gate

`truenas-storage` asserts the pool and never creates it, so the genesis event is
a manual step. The README said "Storage → Create Pool in the UI". Replaced with
a committed script, for a reason that only became visible while writing it.

`disk.query` gives a clean picture:

```
sda..sdf  HUS726040ALA610     4001 GB  pool=None
sdg       INTEL_SSDSC2BB480G6  480 GB  pool=None
$ midclt call boot.get_disks
["sdg"]
```

**The boot device is also SATA.** So the obvious move — read the disk list once,
paste `["sda"..."sdf"]` into a `pool.create` payload — is a latent trap: SATA
enumeration is not stable across reboots, and a list captured today can name the
boot disk tomorrow. That is the same hazard the root `CLAUDE.md` documents for
HDD bay installs, where the new drive took `sda` on node4 but `sdb` on node5/6.

So `bootstrap-pool.sh` re-derives the member set **at execution time** and
gates, fail-closed, on: model matches, disk not already in a pool, disk not in
`boot.get_disks`, count is exactly 6, and no pool exists yet. Verified in both
directions — the happy path prints the payload and changes nothing without
`--create`, and forcing a mismatch aborts with exit 1:

```
$ TRUENAS_DISK_COUNT=7 ./bootstrap-pool.sh ; echo $?
GATE FAILED:
  expected 7 disks, matched 6: ['sda', ..., 'sdf']
1

$ TRUENAS_DISK_MODEL=INTEL_SSDSC2BB480G6 TRUENAS_DISK_COUNT=1 ./bootstrap-pool.sh
GATE FAILED:
  expected 1 disks, matched 0: []
```

That second case is the useful one: aiming the gate directly at the **boot
SSD's own model** yields zero candidates, because `boot.get_disks` removed it
before the count check ever ran. The layers are independent, which is the point
of having more than one.

### A schema correction

Reading `pool.create`'s schema rather than assuming its shape turned up that
**`ashift` is not a parameter**. Accepted keys are `name`, `encryption`,
`topology`, `allow_duplicate_serials` and the dedup/checksum/encryption options
— nothing else. ZFS derives ashift from the disks' reported sector size.

The README had said "Confirm `ashift=12` at creation; it is immutable", which
implied it was settable there. It is immutable *and* not requestable: the only
option is to verify afterwards, and a wrong value means rebuilding the pool is
the sole remedy. Corrected, and `bootstrap-pool.sh` runs `zpool get ashift` as
part of its post-create verification for exactly that reason.

## 2026-08-28 (cont.) — why RAIDZ2 and not dRAID2

Asked at the only moment it can be asked: vdev geometry is immutable, and the
pool had not been created yet.

Prior art first — **`draid` appears nowhere** in this repo or the vault, zero
grep hits. So this was a genuinely open question rather than a re-litigation.

### Taking the dRAID case seriously

The chassis is **non-hot-swap with no backplane**: any drive swap is a full
power-down. dRAID's distributed spare rebuilds automatically, with no human
present and no hardware touched. That is a direct answer to a real operational
pain here, and it deserved better than a reflex "dRAID is for big arrays".

It fails on its own arithmetic.

dRAID distributes rebuild across **redundancy groups**, so the speedup is
roughly children / group width:

| children | group (D+P) | groups | speedup |
|---|---|---|---|
| **6** | **5** | **1.00** | **1.00×** |
| 12 | 10 | 1.10 | 1.10× |
| 30 | 10 | 2.80 | 2.80× |
| 90 | 10 | 8.60 | 8.60× |

At 6 children with a 5-wide group there is **exactly one group**. There is
nothing to distribute across, so the distributed spare — the entire feature —
returns nothing. The non-hot-swap argument was the whole case for dRAID, and it
evaluates to 1.00×.

### What it would have cost to find that out later

| | raidz2 6-wide | draid2:3d:6c:1s |
|---|---|---|
| Usable | **16.00 TB** / 14.55 TiB | 12.00 TB / 10.91 TiB |
| At 80% ceiling | **11.64 TiB** | 8.73 TiB |
| Parity overhead | 33.3% | 40.0% |
| Rebuild speedup | 1× | 1.00× |
| 4 KiB block on disk | 12 KiB | 20 KiB |
| 128 KiB block | 192 KiB (×1.50) | 220 KiB (×1.72) |
| Expandable later | **yes** | no |

- **The 25% capacity loss is two effects stacking.** A distributed spare drops
  effective children 6→5 *and* narrows the data stripe 4→3, so parity overhead
  climbs 33.3%→40.0% at the same time. `media` alone holds a 4 TiB quota today;
  8.73 TiB at the 80% ceiling is tight before immich/backup/keepers land.
- **The padding is real I/O, not bookkeeping.** From `module/zfs/vdev_draid.c`:
  *"dRAID always allocates a full stripe width. Any extra sectors due this
  padding are zero filled and written to disk."* Contrast `vdev_raidz.c`, where
  skip sectors are issued `ZIO_FLAG_NODATA | ZIO_FLAG_OPTIONAL`. TrueNAS
  accordingly floors dRAID datasets at 128 K recordsize — exactly where
  `backup`, `apps`, `personal` and `work` sit. Zero headroom.
- **It would waste the two free bays.** OpenZFS 2.3 added RAIDZ expansion, and
  `raidz_expansion` is live on this box (`zfs-2.3.4-1`, confirmed via
  `zpool upgrade -v`). `zpool-attach(8)` documents it for RAID-Z only and never
  mentions draid. RAIDZ2 can grow 6→7→8 in place; dRAID cannot, ever. The bays
  were reserved as `zfs send | recv` runway — expansion gives them a second,
  cheaper use.
- **Vendor guidance is unanimous and we are far under it.** TrueNAS: "fewer than
  10 disks … RAIDZ is strongly recommended". Klara: "<20 spindles … limited
  benefits". The TrueNAS dRAID primer targets arrays ">100" disks.

### The consistency check that settles it

dRAID's distributed spare is the same bet as a hot spare — and that was already
rejected, deliberately, on 2026-05-29: *"NOT a hot spare — hot spare burns a bay
and idle power for marginal benefit when RAIDZ2 already tolerates 2 failures."*
dRAID prices the identical bet worse: 25% of the pool instead of one bay.
Adopting it would have silently reversed a decision that had already been made
with its reasons written down.

`draid2:4d:6c:0s` (dRAID, no spare) was checked too and is strictly dominated:
identical capacity and fault tolerance to raidz2, minus variable stripe width,
minus the expansion path, plus the padding tax. Worth noting only because it is
what a bare `zpool create tank draid2 <6 disks>` produces by default — the
`data` parameter defaults to `N-P-S`.

**Verdict: RAIDZ2 6-wide stands. `bootstrap-pool.sh` needs no change.**

### Doc hygiene found on the way

The vault's `wiki/concepts/RAIDZ2.md` still described the **dead 4-wide layout**
("4× HGST 4 TB in RAIDZ2 = 8 TB usable"), superseded by the 6-wide re-scope on
2026-06-22 and never updated in the two months since. Corrected, with the dRAID
reasoning added, plus a decision note at
`_memory/chats/homelab/2026-08-28-raidz2-vs-draid2.md`.

## 2026-08-28 (cont.) — `tank` is up, and a `midclt` job-method trap

```
>>> creating pool 'tank' (destructive, one-shot)
8180

>>> verifying
cannot open 'tank': no such pool
```

That `8180` is not an error code — it is a **job id**, and it is the whole bug.

`pool.create` is a **job method**. A plain `midclt call pool.create …` enqueues
the job, prints its id and returns *immediately*; the pool is then built
asynchronously. My verification block ran microseconds later and correctly
reported that no pool existed yet. The run looked like a failure while actually
succeeding.

```
$ midclt call core.get_jobs '[["id","=",8180]]'
method   : pool.create
state    : SUCCESS
progress : 100  Setting pool options
$ midclt call pool.query
[('tank', 'ONLINE')]
```

Fix is one flag — `midclt call -job pool.create …` blocks until the job reaches
SUCCESS/FAILED and propagates a real exit status. Worth internalising as a
general `midclt` rule: **anything long-running is a job method, and job methods
need `-job` or every check you write afterwards races them.** The failure mode
is nasty precisely because it is silent-and-inverted — it reports failure on
success, which invites exactly the wrong follow-up action (re-running a
destructive create).

The gate is what made that safe. On the re-run it refuses:

```
$ ./bootstrap-pool.sh ; echo $?
GATE FAILED:
  a pool already exists: ['tank']
1
```

A destructive one-shot cannot be idempotent by re-execution, so it is idempotent
by *refusal* — which is the property that mattered in the one situation where a
confusing error message tempted a second run.

### Final state

```
  pool: tank
 state: ONLINE
	NAME          STATE     READ WRITE CKSUM
	tank          ONLINE       0     0     0
	  raidz2-0    ONLINE       0     0     0
	    41e7a725-…  ONLINE     0     0     0     (x6)
errors: No known data errors

$ zpool get -H -o value ashift tank
12
$ zfs list -o name,used,avail tank
tank  1.92G  14.4T
```

**`ashift=12`** — the immutable one, correct. **14.4 TiB available**, against the
14.55 TiB predicted from `(N−P)×X`; the delta is ZFS's ~1% reserved slop.

One nice detail: `zpool status` lists members as **GPT partition UUIDs**, not
`sdX`. TrueNAS partitions each disk and references the partition UUID, so the
enumeration instability that justified the whole gate does not apply to the pool
once it exists — only to the moment of creation, which is exactly where the gate
sits.

## 2026-08-28 (cont.) — two bugs that a green `--check` was hiding

First real run was `ansible-playbook … --check`. Recap: `ok=18 changed=0
skipped=11`. Everything skipped, nothing to do, looks converged.

It was not converged. The box at that moment had **one** dataset (`tank` itself),
zero NFS shares, zero cron jobs and zero snapshot tasks.

### Bug 1 — `--check` is structurally blind here

`ansible.builtin.command` **does not support check mode**. Every mutation in this
playbook is a `midclt` command call, so under `--check` Ansible skips all of them
*regardless of their `when:`*. The query tasks ran only because they carry
`check_mode: false`.

The trap is that **a when-false skip and a check-mode skip render identically**:

```
skipping: [truenas] => (item=tank/media)
```

There is no way to tell "already exists" from "cannot evaluate" by reading it.
`changed=0` did not mean converged; it meant *unanswerable*. Confirmed against
the box rather than inferred:

```
datasets    : 1 ['tank']
nfs shares  : 0 []
cron jobs   : 0 []
snap tasks  : 0 []
```

17 missing objects, reported as zero.

Fix: a `post_tasks` drift report. The *query* facts are trustworthy under
`--check`, and `debug` does support check mode, so the block turns those facts
into the answer `--check` should have produced — identical output in both modes:

```yaml
datasets_missing:       [tank/media, tank/immich, tank/keepers, ...]   # 8
nfs_exports_missing:    [/mnt/tank/media, /mnt/tank/immich, ...]       # 3
snapshot_tasks_missing: [tank/media, tank/immich, tank/backup]         # 3
cron_jobs_missing:      [SMART short…, SMART long…, SMART health…]     # 3
scrub_schedule_drift:   true
```

### Bug 2 — TrueNAS creates its own scrub task, so ours never applied

The one row that was *not* empty:

```
scrub tasks : 1 [1]
id=1 pool=1 threshold=35 enabled=True desc=''
  schedule: {"minute":"00","hour":"00","dom":"*","month":"*","dow":"7"}
```

**`pool.create` auto-creates a scrub task** — weekly Sunday 00:00, empty
description. The role's condition was `when: pool_id not in existing_scrub_pools`,
and pool 1 was in that list, so it would skip **forever**. The monthly-03:00
schedule declared in `group_vars` was never going to land. Git says one thing,
the box does another, and nothing reports the gap.

That is the same failure class as the dead `truenas_smart_*_cron` variables and
the removed `smart.*` API, three for three this week: **declared intent that
never executes.** Create-if-missing is not idempotence when something else also
creates the object.

Fixed by making it create-**or**-update (`pool.scrub.update` on drift).

**The padding trap inside the fix.** TrueNAS stores cron fields zero-padded —
`"00"`, not `"0"`. Comparing that against a declared `"0"`/`"3"` would report
drift on every run and re-issue the update forever: idempotence lost in the
opposite direction. Both sides are normalized with
`regex_replace('^0+(?=[0-9])', '')`, which strips leading zeros only when a digit
follows, leaving `*` and `7` alone. Verified across all three shapes:

```
live = TrueNAS default (Sun 00:00)      -> DRIFT=True    (converges)
live = after update, padded  "03"/"01"  -> DRIFT=False   (quiet)
live = after update, unpadded "3"/"1"   -> DRIFT=False   (quiet)
```

Converges once, then stays silent whichever way TrueNAS chooses to store it.

### The pattern

Three bugs in this topic now, all the same shape: **configuration declared in git
that never reaches the box**, each invisible to `--syntax-check`, `helm lint`, and
— as of today — to `--check` as well. The lesson is not "test more"; it is that
*absence of a reported change is not evidence of convergence* unless the tool can
actually evaluate the thing. Verify against the box.

## 2026-08-28 (cont.) — the apply landed; the drift report cried wolf

Full apply: 8 datasets, 3 NTP servers, 3 NFS exports, NFS enabled+started, the
scrub reconcile, 3 snapshot tasks, 3 SMART cron jobs. `changed=8, failed=0`.

Verified independently on the box rather than trusting the recap:

```
datasets   : 9  (tank + 8 children)
nfs shares : 3      cron jobs : 3      snap tasks : 3
scrub      : hour=3 dom=1 dow=*  desc='Monthly scrub (managed by ansible/truenas)'
nfs service: state=RUNNING enable=True
```

The scrub reconcile worked — TrueNAS's weekly Sunday-midnight default is now the
declared monthly 03:00. Note it stored the fields **unpadded** (`"0"`,`"3"`,`"1"`),
one of the three shapes the normalizer was tested against, so the next run
compares equal and stays quiet.

### But the drift report said everything was still missing

```
datasets_missing:    [tank/apps, tank/media, tank/work, ...]   # all 8
nfs_exports_missing: [/mnt/tank/media, ...]                    # all 3
scrub_schedule_drift: true
```

…printed immediately after successfully creating all of it.

The report consumed the facts captured by the roles' **query** tasks — which run
*before* their create tasks. So it reported pre-run state. Correct under
`--check` (nothing changes, so pre-state == current state), badly wrong after an
apply.

Ironic failure: the block added *this morning* to fix a misleading `--check` was
itself misleading in the opposite direction. Yesterday's fix, today's bug. The
common root is the same one all week — **reporting state that was never
re-verified against the box.**

### Fixed by re-reading, which makes it worth more than before

The post_tasks now re-query the five collections after the roles have run, and
the block means the right thing in both modes:

- `--check` → nothing was applied, so it is the **to-do list**.
- apply → everything was applied, so it is a **convergence proof**, and every
  list must be empty.

And since it is now a post-condition rather than a preview, it can assert:

```yaml
- name: Assert the box converged
  ansible.builtin.assert:
    that:
      - _drift.datasets_missing | length == 0
      # … and the rest
    fail_msg: "Apply finished but the box did not converge."
  when: not ansible_check_mode
```

A silent partial apply is precisely what this topic keeps producing, so it now
fails loudly instead. Validated against the live post-apply state: all five
deltas empty, `CONVERGED`.

### One more Jinja trap, caught before it ran

The first draft of the scrub signature was:

```jinja
{{ _cur.schedule is defined | ternary(<build sig>, []) }}
```

Two bugs in nine tokens, both already hit earlier this week:

1. **Precedence** — `|` binds tighter than `is`, so this parses as
   `_cur.schedule is (defined | ternary(...))`, which is not the test intended.
2. **Eagerness** — `ternary` evaluates *both* branches, so the sig-building
   branch would run even when `schedule` is undefined.

Replaced with an inline conditional, which is lazy and has no precedence trap:

```jinja
{{ (<build sig>) if (_cur.schedule is defined) else [] }}
```

`grep -c ternary` across the topic now returns zero. Worth making a standing
rule here: **no `ternary` in this repo's Ansible** — the lazy `if/else`
expression is never worse and removes both failure modes at once.

## 2026-08-28 (cont.) — idempotent, and the assert extended to recordsize

Re-run: `ok=25 changed=0 skipped=12 failed=0`, all five deltas empty,
`Converged: every declared dataset, export, snapshot task, cron job and the
scrub schedule are live.`

That is the *meaningful* `changed=0` — the one backed by a post-apply re-read of
the box, as opposed to this morning's, which was produced by a tool that could
not evaluate anything.

### The gap in the assert

It covered datasets, exports, snapshot tasks, cron jobs and the scrub schedule.
It did **not** cover NTP, timezone, mail, NFS service state, or **recordsize**.

recordsize is the one that mattered. From `group_vars`: *"recordsize applies to
NEW WRITES ONLY, so it must be right before data lands. This is the one chance
to get it right per dataset."* An unverified one-shot property, on a pool that
is about to receive several TiB, is exactly the shape of thing this week kept
punishing. Checked live:

```
tank/apps        recordsize=128K  compression=LZ4
tank/backup      recordsize=128K  compression=ZSTD
tank/immich      recordsize=1M    compression=LZ4
tank/keepers     recordsize=1M    compression=LZ4
tank/media       recordsize=1M    compression=LZ4
tank/personal    recordsize=128K  compression=LZ4
tank/timemachine recordsize=128K  compression=LZ4
tank/work        recordsize=128K  compression=LZ4
```

All eight match the declaration, and `backup` correctly picked up ZSTD.

### Closing it cheaply

The earlier formulations needed awkward nested-attribute gymnastics. Comparing
sorted `"id:value"` strings collapses the whole thing into one `difference`:

```yaml
_want_rs: "{{ (truenas_datasets | map(attribute='name') | map('regex_replace','^', truenas_pool ~ '/') | list)
              | zip(truenas_datasets | map(attribute='recordsize') | list) | map('join', ':') | sort | list }}"
_live_rs: "{{ (_child | map(attribute='id') | list)
              | zip(_child | map(attribute='recordsize') | map(attribute='value') | list) | map('join', ':') | sort | list }}"
recordsize_drift: "{{ _want_rs | difference(_live_rs) }}"
```

Verified in **both** directions, which is the part worth insisting on — an
assert that only ever passes is indistinguishable from one that cannot fail:

```
real state              -> DRIFT=[]
negative control        -> DRIFT=['tank/media:128K']   (wrong value IS caught)
```

**Still not asserted:** NTP servers, timezone, mail config, NFS service state.
Those are all reconciled by their roles and all showed `skipped` on the re-run
(i.e. converged), but they are enforced-without-verification. Lower stakes than
recordsize — none is a one-way door — so left as a known gap rather than
speculative work.

## 2026-08-28 (cont.) — garage on TrueNAS: an S3 target that is not on Ceph

The migration plan asked for OADP, and OADP's shape is right — Velero's
`change-storage-class` RestoreItemAction does exactly "restore this PVC onto a
different StorageClass". What did not work was the *BackupStorageLocation*.

Velero file-system backup writes to object storage and nothing else — verbatim
from the docs, *"Velero FSB supports object storage as the backup storage
only"*. The cluster's only S3 is Ceph RGW, whose data pool is replicated ×3 on
the same three HDD OSDs a media migration would be draining:

```
backup of media-data-pvc  3.21 TiB x 3 = 9.63 TiB raw
cluster raw available                    6.66 TiB
```

It does not fit, and no compression closes that on an already-compressed media
library. But that is a property of *where the BSL points*, not of OADP — and
`backupLocations` is a list. So: a second BSL, on the NAS.

This also retires an older problem. The daily OADP `Schedule` has been
`paused: true` since 2026-06-08, when it snapshotted Loki's WAL PVCs into the
same Ceph it was protecting and drove the cluster to 97 % full. The committed
comment says to unpause "when HDDs land and there's space". A BSL that is not on
Ceph at all is a better answer than more space.

### garage, not seaweedfs

Both are in the TrueNAS catalog. Pulled both schemas rather than guessing:

| | seaweedfs (stable train) | garage (community train) |
|---|---|---|
| components | master + volume + filer + admin + worker | one binary |
| ports in schema | ~14 | 5 |
| storage volumes | 5 | 3 |
| S3 config in schema | **none** — needs `additional_flags` | native |

seaweedfs is the *supported* one, which is a real argument. But for a backup
target that can be rebuilt from scratch in minutes, less surface won. garage at
`replication_factor: 1` is a single-node object store, which is exactly the job.

### Four things checked instead of assumed

1. **`app.create` is a job method.** Caught by reading `core.get_methods` before
   writing the task, so it used `--job` from the start rather than repeating the
   `pool.create` race from earlier the same day.
2. **`--job`, not `-job`.** Checking that flag turned up a live bug in
   `bootstrap-pool.sh`: `midclt call -job …` is an argparse error (single dash
   swallows it as `-j` plus unknown short opts) and prints usage instead of
   running. Verified against a nonexistent method so nothing executed:
   ```
   -job   -> usage: midclt [-h] ...       # runs NOTHING
   -j     -> Method does not exist
   --job  -> Method does not exist
   ```
   It would have silently failed the next pool build.
3. **Only the backnet IP is bindable.** `app.ip_choices` returns exactly
   `{0.0.0.0, ::, 192.168.10.10}` — the mgmt address is not offered. Convenient:
   the backnet is where the nodes reach it. All five ports carry
   `host_ips: [192.168.10.10]`, confirmed by `ss -lntp` showing no `0.0.0.0`
   bind on any of them.
4. **garage runs as uid 568; fresh datasets are `root:root 0755`.** It could not
   have written a byte. The role stats each path and chowns only when wrong.

### Two failures worth recording

**"No pool configured for Docker."** TrueNAS apps run on Docker, and Docker needs
a pool assigned before *any* `app.create` succeeds. A fresh install has
`pool: null`. Now a guarded prerequisite in the role.

**`no_log: true` hid the reason.** The deploy task carries generated secrets, so
it is `no_log` — which also hid the failure, leaving only `Module failed` and a
manual round trip to dig the cause out of `core.get_jobs`. Fixed properly: the
task now registers with `failed_when: false`, and a follow-up reads the job
record and fails with the real message. The payload stays hidden; the error does
not. **Secret-hiding should never mean error-hiding.**

### Bootstrap belongs in git, not in shell history

A deployed garage is RUNNING but useless — `layoutVersion: 0`, no node role,
`/health` returns 503. It needs a one-time layout assign + apply before it
serves S3 at all.

I did that first with ad-hoc `curl`, which is precisely what this repo's
code-only rule exists to prevent, so it was converged into the role:
`GetClusterStatus` → stage + apply layout when `layoutVersion == 0` →
`CreateKey` when absent → `CreateBucket` when absent. `ansible.builtin.uri` runs
on the TrueNAS host, which is how it reaches the backnet-bound admin port.

API version was probed, not assumed — this is garage 2.x:

```
/v2/GetClusterStatus -> 200
/v1/status           -> 400
/v0/status           -> 400
```

Re-run proves idempotence — every bootstrap task skips:

```
Stage the cluster layout   skipping     (layoutVersion == 1)
Apply the cluster layout   skipping
Create the velero key      skipping
Create the velero bucket   skipping
garage S3 endpoint http://192.168.10.10:30188 bucket=velero key=velero layoutVersion=1
```

Effective capacity 7.3 TiB at replication factor 1 — comfortable for a 3.21 TiB
staging copy.

The generated `admin_token` / `rpc_secret` / `web_ui_password` are created with
`openssl rand -hex 32` **on the box** and never leave it: nothing in git, no
vault entry. The S3 secret is likewise never persisted here — garage holds it and
it can be re-read with `GetKeyInfo?showSecretKey=true` when the cluster-side
SealedSecret is minted.

## 2026-08-28 (cont.) — the BSL that could not reach the NAS

Sealed the garage credential, enabled the second BSL, waited for ArgoCD:

```
NAME             PHASE         LAST VALIDATED   AGE
default          Available     2s               91d
truenas-garage   Unavailable   2s               93s

msg=... operation error S3: ListObjectsV2, exceeded maximum number of attempts, 3,
    ... dial tcp 192.168.10.10:30188: i/o timeout
```

**`i/o timeout`, not `connection refused`.** Packets leave and nothing comes
back — a routing symptom, not a missing listener. garage was confirmed up and
answering (`ss` showed all five ports bound; `curl` from the NAS returned 403,
i.e. S3 responding unauthenticated).

### Finding out which half was broken

TrueNAS's own routing table pointed at a plausible culprit:

```
$ ip route get 10.130.1.157
10.130.1.157 via 192.168.1.1 dev eno1 src 192.168.1.25
```

A pod IP routes out the **frontnet default gateway**. If Velero's packets
arrived un-masqueraded, the reply would go to the MikroTik, which has no route
to the pod CIDR — classic asymmetric drop.

Plausible, and wrong. A 90-second socket watch on the NAS across two BSL
validation cycles:

```
$ ss -tan '( sport = :30188 )' | grep -v LISTEN
(nothing)
```

**Zero inbound SYNs.** The packets never arrive at all, so the reply path never
comes into play. The drop is upstream of the NAS.

### The actual finding

**Pod-network → storage-backnet egress does not work on this cluster, and never
has.** Everything that touches `192.168.10.0/24` today does so from the *host*
stack:

| consumer | network |
|---|---|
| Ceph mons/OSDs/RGW | `network.provider: host` |
| `csi-nfs-node`, `csi-nfs-controller` | `hostNetwork: true` |
| **velero** | **pod network** (`podIP 10.130.1.157`) |

Velero is the first pod-network client that has ever tried to reach the backnet.
Nothing was broken by today's work — this path simply never existed, and it took
a new kind of client to reveal it.

Pod → *frontnet* is fine: `synology-cert-sync` reaches `192.168.1.2` nightly.

### Fix

Rebind garage from backnet-only to `0.0.0.0` and point the BSL at
`192.168.1.25`. `app.ip_choices` offers only `{0.0.0.0, ::, 192.168.10.10}` —
the mgmt address is not individually bindable — so `0.0.0.0` is the only way to
listen on both.

That exposed a create-only gap in the role: `truenas-apps` deployed the app but
had no update path, so a changed binding would have been declared-and-never-
applied — the same trap as the auto-created scrub task. Added a
`Reconcile the garage port bindings` task comparing live `host_ips` against
desired and calling `app.update` (also a job method).

```
TASK [truenas-apps : Reconcile the garage port bindings]
changed: [truenas]

$ ss -lntp | grep 3018
0.0.0.0:30188   0.0.0.0:30189   0.0.0.0:30190   [::]:...
$ curl -o /dev/null -w '%{http_code}' http://192.168.1.25:30188/
403
```

```
NAME             PHASE       LAST VALIDATED   AGE
truenas-garage   Available   9s               12m
```

**`Available` is a strong signal, not a weak one.** Velero validates by actually
issuing `ListObjectsV2`, so one green phase proves TCP reachability, the sealed
credential decrypting correctly, path-style addressing, *and* the
`checksumAlgorithm: ""` setting all at once.

### The cost, stated plainly

Velero's S3 traffic now takes **1G frontnet instead of 10G backnet**. Irrelevant
for the ~20 MB rehearsal and for config backups.

**CORRECTION (same day).** I first wrote that this "roughly doubles" a 3.21 TiB
move because "CephFS HDD read runs ~200 MB/s (1.6 Gbps)". That number was
invented — I never measured it — and the real one was already in this repo:

```
blog/blog-hdd-tier-rollout-draft.md, Phase 5, 2026-06-12
  test RWX PVC on cephfs-hdd, IO from a pod (direct):
    write 200 MiB @ 22.1 MB/s
    read           @ 76.6 MB/s
  "Expect ~80-100 MB/s (one client, one stream, HDD OSD primary)."
```

76.6 MB/s is **0.61 Gbps** — under 1 Gbps. So the 1G link is *not* the
bottleneck; **CephFS read is**, and the frontnet penalty is close to zero. My
figure was 2.6× too high and it inverted the conclusion it supported.

The process failure is the interesting part: CLAUDE.md carries an explicit
grep-before-asserting rule, written after a previous incident of exactly this
shape, and the correct measurement sat in the draft documenting the very tier I
was reasoning about. An unmeasured estimate stated with a unit and a decimal
point reads exactly like a measurement — which is why it survived several
messages unchallenged until the operator asked "r u sure???".

Revised: 3.21 TiB at 76.6 MB/s is **~12 h single-stream**, not the ~4.7 h I also
quoted off the same bad number. A copier that parallelises across files should
beat that, which is precisely what the benchmark needs to establish.

Worth noting what is *not* affected: NFS is kernel-mounted by hostNetwork CSI
pods, so media/immich/keepers data still rides the 10G backnet. A direct
PVC→PVC copy therefore has no 1G leg at all — which sharpens the earlier
tool comparison rather than changing it.

### Follow-up: is Ceph client traffic actually on the 10G backnet?

The 76.6 MB/s read figure prompted a fair challenge — three 7200 rpm spindles
that individually sustain 100-190 MB/s should do better than 0.61 Gbps, and
`CLAUDE.md` records that a frontnet-bound Ceph "caps throughput at ~118 MB/s".
Suspiciously close.

The mon endpoints looked like the smoking gun:

```
rook-ceph-mon-endpoints : a=192.168.1.7:6789, b=192.168.1.9:6789, c=192.168.1.8:6789
CephCluster addressRanges : public + cluster = 192.168.10.0/24
```

Frontnet mons against a backnet `addressRanges` is exactly what a failed-to-apply
`addressRanges` would look like — and this repo already documents two reasons it
could happen (Rook does not auto-roll daemons on a network-only change; the
`managedFields: []` SSA gotcha keeps stale values in the live spec).

It was a false alarm, and the check settles it cleanly:

```
$ ceph config get mon public_network      -> 192.168.10.0/24
$ ceph config get osd cluster_network     -> 192.168.10.0/24
$ ceph mon dump | grep '^[0-9]:'
0: [v2:192.168.1.7:3300/0,v1:192.168.1.7:6789/0] mon.a          <- frontnet
$ ceph osd dump | grep '^osd\.'
osd.0 ... [v2:192.168.10.2:6810,...] [v2:192.168.10.2:6812,...]  <- backnet, BOTH addrs
osd.3 ... [v2:192.168.10.2:6802,...] [v2:192.168.10.2:6804,...]
```

All six OSDs carry `192.168.10.x` on **both** public and cluster addresses. The
mon is control plane only: a client fetches the OSDMap over the frontnet once,
then every byte of data IO goes straight to the OSDs on the 10G backnet.

**So 76.6 MB/s is not a network cap.** It is what EC 2+1 across three spinning
disks delivers to a single stream, and 22.1 MB/s write is EC amplification. No
1G bottleneck to hunt for — which is worth writing down precisely because the
mon/OSD address split makes it look like there is one.

Two things follow for the migration:

- **The data path already uses the 10G**, today, with no changes. CephFS is
  kernel-mounted by a `hostNetwork` nodeplugin talking to backnet OSDs; NFS is
  kernel-mounted by a `hostNetwork` csi-nfs-node talking to 192.168.10.10. A
  direct PVC→PVC copy never touches the pod network at all.
- **Only Velero's S3 leg is on 1G**, and at 0.61 Gbps single-stream reads that is
  not currently binding. It would only start to matter if a parallel copier
  pushed past ~118 MB/s — which is now a concrete question for the benchmark
  rather than a guess.

### Data-path diagram

The thing that keeps tripping people up (me included, twice in one day) is that
"which link does this use?" is decided by **whether the traffic originates in a
pod's network namespace or in the host kernel** — not by which pod it belongs to.

```
                    ┌──────────────────── OKD NODE  (×3: node4/5/6) ────────────────────┐
                    │                                                                   │
  POD NETWORK       │   ┌─────────────────┐        ┌──────────────────────────────┐     │
  10.128.0.0/14 ────┼──▶│ velero          │        │ media pods: jellyfin, *arr,  │     │
                    │   │ (S3 client)     │        │ transmission, bazarr ...     │     │
                    │   │ 10.130.1.157    │        └──────────────┬───────────────┘     │
                    │   └────────┬────────┘                      │                      │
                    │            │ pod egress                    │ read()/write()       │
                    │            │ via ovn-k8s-mp0               │ on /data             │
                    │            │ + masquerade                  │ (NO pod networking)  │
                    │            ▼                               ▼                      │
                    │      ┌───────────┐              ┌──────────────────────────┐      │
                    │      │  br-ex    │              │  KERNEL MOUNTS           │      │
                    │      └─────┬─────┘              │  cephfs:// and nfs://    │      │
                    │            │                    │  set up by hostNetwork   │      │
                    │            │                    │  CSI nodeplugins         │      │
                    │            │                    └────────────┬─────────────┘      │
                    │      enp0s31f6                        enp1s0f0np0                 │
                    │        1 GbE                             10 GbE                   │
                    └────────────┼───────────────────────────────┼────────────────────-─┘
                                 │                               │
                 VLAN 5 ─────────┘                               └───────── VLAN 10
              192.168.1.0/24                                          192.168.10.0/24
                     │                                                       │
        ┌────────────┴────────────┐                        ┌─────────────────┴─────────────────┐
        │                         │                        │                                   │
   ┌────▼─────┐            ┌──────▼──────┐          ┌──────▼──────┐                  ┌─────────▼────────┐
   │ ceph MON │            │  TrueNAS    │          │ ceph OSD    │                  │    TrueNAS       │
   │ .1.7/8/9 │            │  .1.25      │          │ x6          │                  │   .10.10         │
   │          │            │  garage S3  │          │ .10.2/3/4   │                  │   NFS exports    │
   │ OSDMap   │            │  :30188     │          │ public+     │                  │  /mnt/tank/...   │
   │ only     │            │             │          │ cluster     │                  │                  │
   └──────────┘            └─────────────┘          └─────────────┘                  └──────────────────┘
```

Reading it as flows:

```
 [1] media I/O today          media pod ─syscall→ kernel cephfs ─▶ OSDs .10.2/3/4      10G  ✅
 [2] media I/O after cutover  media pod ─syscall→ kernel nfs    ─▶ TrueNAS .10.10      10G  ✅
 [3] ceph control plane       kernel client ──────────────────▶ mons .1.7/8/9          1G   ✅ (KBs)
 [4] velero → garage S3       velero pod ─OVN─▶ br-ex ─────────▶ TrueNAS .1.25         1G   ✅
 [5] velero → garage backnet  velero pod ─OVN─▶ ??? ────────────▶ .10.10               ✗ BLOCKED
```

**[1] and [2] are the ones that carry the 3.21 TiB, and both are already 10G.**
The media pods have no network involvement at all — they issue `read()`/`write()`
against a mount the *kernel* owns, and the kernel talks to the backnet.

**[5] is the only thing that does not work**, and it is why the Velero BSL had to
be pointed at `192.168.1.25`. It affects Velero's S3 staging traffic and nothing
else. A direct PVC→PVC copy is flows [1]+[2] exclusively — 10G end to end, no
pod-network involvement, nothing to fix first.

**[3] is why the mon addresses look wrong and are not.** Control plane on the
frontnet, data on the backnet.

## 2026-08-28 (cont.) — the rehearsal: PASSED

`cephfs-hdd` → `nfs-truenas-keepers`, via Velero `change-storage-class`, staged
through the garage BSL on TrueNAS. ~19 MB instead of 3.21 TiB. This is the first
backup **and** the first restore this cluster's OADP install has ever performed
in 91 days.

### Ground truth in

```
files=301   bytes=19,686,283
manifest_digest=051b5137e678e750751d23fe16e72c60441e9c8fa876893ee7c5fd91626876f2
uid_of_files=1000990000
```

### Backup

```
phase=Completed  errors=  warnings=  location=truenas-garage  items=31/31
PodVolumeBackup  scmigrate-1-h27tm  Completed  19,685,978 bytes
```

The PVB gate is the one that matters: a backup with **zero** PodVolumeBackups is
green and empty. One PVB, Completed, non-zero bytes.

Verified on the NAS that bytes really landed, rather than trusting Velero:

```
tank/s3/data  21.3M
GetBucketInfo velero -> objects: 23  bytes: 20,075,161  unfinishedUploads: 0
```

### Restore — `namespaceMapping`, nothing deleted

`Completed` in ~40 s, 0 errors, 7 warnings. ConfigMap deleted immediately after.
The source PVC was never touched.

### Four layers of verification

**1 — backend identity.** The check that separates "the SC field got rewritten"
from "the bytes are on the NAS":

```
PVC  scmigrate-data -> nfs-truenas-keepers, Bound
PV   pvc-342353d7...   (NEW; source was pvc-6c3914a7...)
     driver = nfs.csi.k8s.io         <- not rook-ceph.cephfs.csi.ceph.com
     server = 192.168.10.10          <- the 10G BACKNET
     share  = /mnt/tank/keepers
```

That `server` value is quietly the best result of the day: **the restored volume
mounts over the backnet at 10G**, even though Velero's S3 staging went over the
1G frontnet — exactly as the data-path diagram predicts, because the mount is
made by a hostNetwork CSI nodeplugin, not by a pod.

**2 — checksum replay.** `ok=301`, and `manifest_digest` byte-identical to the
source, which is what proves the manifest was not regenerated against a degraded
tree. `uid_of_files=1000990000` matched too — the destination namespace inherited
the source's `openshift.io/sa.scc.uid-range` because Velero created it. Had the
namespace been pre-created, OpenShift would have assigned a different range and
the restored files would have been owned by a UID the pod does not have.

**3 — byte reconciliation.** `PodVolumeRestore Completed, 19,685,978` — exactly
the PVB figure.

**4 — ZFS ground truth.** `/mnt/tank/keepers/pvc-342353d7.../` with 300 files
under `tree/a`, `tank/keepers` = 19.2M.

`files=302` in the restored volume vs 301 at source is **not** a discrepancy:
`.velero/3ba7fafe-...` is a 0-byte sentinel the `restore-wait` init container
polls for.

### Third reason for `maproot_user: root`, now confirmed empirically

Restored files are owned `1000990000:1000990000`, directories `root:1000990000`.
The node-agent restores **as root and preserves uid/gid**, so under root squash
the restore fails on chown even after provisioning succeeded. The role's comment
block listed two reasons for `maproot_user: root` (csi-driver-nfs creating
per-PV subdirs; jellyfin running `runAsUser: 0`); this is the third, and it is
the one that would have bitten *this* workflow.

### Two operational gotchas

**`oc get backup` is ambiguous.** It resolves to CNPG's
`backups.postgresql.cnpg.io`, so a status query returns
`Error from server (NotFound)` while the Velero backup runs fine, and a wait
loop never matches. Use `backups.velero.io` / `restores.velero.io` explicitly.

**Teardown is where the real risk lives.** Both SCs are `Retain`, so the run left
two Released PVs (expected, deleted) plus data on both backends. Purging the
CephFS orphan means running `ceph fs subvolume rm` in a namespace that also
contains the subvolume backing the live 3.21 TiB media library. Identified three
ways before touching it:

```
media PV names its own subvolume  -> csi-vol-271e7ed8...
only one CephFS PV cluster-wide   -> everything else is orphaned
subvolume info bytes_used         -> 19,685,978 (orphan) vs 3,529,630,407,490 (media)
```

Post-purge: one subvolume left, `media-data-pvc` still `Bound 4Ti`, all media
pods Running.

### What this establishes

The design in the operator's original sketch — *"SC for ceph, new SC for truenas
NFS, move via OADP, repoint the deployment"* — **works end to end, exactly as
drawn.** What remains for the real migration is scale, not mechanism: 3.21 TiB
instead of 19 MB, and the app-downtime question that FSB's restore path forces.

## 2026-08-28 (cont.) — static PVs, not dynamic classes

Question from the operator: *"why do we need 3 SCs for truenas? can we use just
1 and choose folders in the pvc?"* — which turned out to expose a sloppy comment
of mine and then a better design.

**Answer to the literal question: no.** csi-driver-nfs's `share` is a
**StorageClass-level** parameter and cannot vary per-PVC (verified in the
driver's `driver-parameters.md`). One class == one share == one dataset. The
class count is downstream of the dataset count, not a choice.

**And my justification for the dataset count was wrong.** The values comment
claimed each class exists so its consumer gets "its own recordsize, quota and
snapshot policy". Checked:

```
media     recordsize=1M  compression=LZ4(inherit)  quota=0
immich    recordsize=1M  compression=LZ4(inherit)  quota=0
keepers   recordsize=1M  compression=LZ4(inherit)  quota=0
```

Identical. Two of the three stated differentiators do not exist.

The datasets should still be separate, but for the reason actually written in
`group_vars`: **policy, not properties.** media and immich have periodic
snapshot tasks and keepers does not; media is "re-downloadable, no offsite"
while immich is the irreplaceable photo library. Share a dataset and you cannot
snapshot the photos on their own schedule, nor `zfs send` them offsite without
dragging 3.21 TiB of media along.

**Rejected: one class + `subDir` templating.** The driver does support
`subDir: ${pvc.metadata.namespace}/${pvc.metadata.name}`, which gives pleasant
paths — but every PVC then lands in ONE dataset, destroying exactly the
granularity above. Prettier paths are not worth the snapshot/offsite split.

### What we are doing instead: static PVs

```yaml
kind: PersistentVolume
metadata: { name: truenas-media-data }
spec:
  storageClassName: ""          # no class -> no dynamic provisioning
  claimRef: { namespace: media, name: media-data-nfs-pvc }
  persistentVolumeReclaimPolicy: Retain
  csi:
    driver: nfs.csi.k8s.io
    volumeHandle: 192.168.10.10#mnt-tank-media#media-data
    volumeAttributes: { server: "192.168.10.10", share: "/mnt/tank/media" }
```

Three reasons, in increasing order of how much they would have cost later:

1. **The dataset root becomes the data root.** `/mnt/tank/media/Movies`, not
   `/mnt/tank/media/pvc-342353d7-.../Movies`. This pool is also browsed over SMB
   (personal/work shares), and a ZFS snapshot of `tank/media` then captures
   exactly the media data with no indirection.
2. **These are known singletons.** Dynamic provisioning answers "I don't know how
   many volumes I will need". That is not the question here — there is one media
   volume, one Immich library, one keepers volume, forever.
3. **Dynamic + `Retain` is a latent data-loss trap.** Delete and recreate the PVC
   and the provisioner mints a NEW `pvc-<uuid>` directory; the old data is
   silently orphaned at the old path with the app looking at an empty volume.
   The class is `Retain` precisely so data survives PVC deletion — and dynamic
   naming quietly undermines that. A static PV's path is fixed.

`claimRef` pre-binds each PV to exactly one PVC, so it cannot be claimed by
anything else even before that PVC exists. Both sides need `storageClassName: ""`
— empty string means "no class", which is what stops the default StorageClass
from dynamically provisioning instead of binding.

Note the server is `192.168.10.10`, the **10G backnet** — correct here even
though the Velero BSL had to fall back to the frontnet, because NFS is
kernel-mounted by the hostNetwork `csi-nfs-node`. Only pod-network clients are
excluded from the backnet.

### The coupling nobody would guess

**Velero's `change-storage-class` maps StorageClass NAMES.** A static PV has no
class, so the OADP migration route structurally requires a dynamic class — and
therefore delivers the `pvc-<uuid>` layout. A direct PVC→PVC copy has no such
constraint: it writes into `/mnt/tank/media/` and the static PV points at it.

So "what layout do I want on the NAS" and "which migration tool" are the same
decision. Choosing the clean layout chooses the direct copy. Worth settling
before 3.21 TiB lands, not after.

The three dynamic classes stay shipped — they cost nothing, they are what the
rehearsal proved, and they remain the right answer for any future consumer that
genuinely is a fleet.

## 2026-08-28 — measuring the whole migration before moving a byte

Yesterday's session ended with an open decision (OADP vs direct copy) resting on
two numbers I had not actually measured. Today I measured them, and both changed
the answer.

### The complete inventory

Three bulk volumes move; everything else stays on Ceph NVMe.

| Volume | Source | Size | Files | Hardlinked | Re-acquirable |
|---|---|---|---|---|---|
| `immich/immich-library` | Synology NFS `192.168.1.2` | 137 GiB | 6,183 | 0 | **no** — photos |
| `keepers/keepers-data-pvc` | Synology NFS `192.168.1.2` | 1.7 TiB | 4,493 | 0 | yes |
| `media/media-data-pvc` | `cephfs-hdd` | **3.2155 TiB** | 2,203 | **1,478** | yes |

Total ≈ 5.1 TiB against 14.4 TiB free on `tank`. The other 29 PVCs are all
`ceph-nvme-block` RWO — configs, both CNPG clusters, Loki, Prometheus, zot —
and none of them should move.

`media-data-pvc` exact usage, from the kubelet rather than a rounded `df`:

```
usedBytes      3535487893504   # 3.2155 TiB
capacityBytes  4398046511104   # the 4Ti quota
availableBytes  862558617600
```

Cross-checked against Ceph: `ceph_pool_stored{pool_id="17"}` = 3,535,497,592,832 B
— agreement to within 9.7 MB. Raw is 5,303,246,520,320 B, exactly 1.500× stored,
which is EC 2+1 behaving as specified.

**That agreement is itself a finding: `media-data-pvc` is the *sole* consumer of
the EC data pool.** When it leaves, `cephfs-bulk-hdd` is empty.

### Hardlinks: confirmed, and they decide the tool

The structural preconditions were obvious (single flat `/data` mount, no
`subPath`, downloads and library on one filesystem, `TRANSMISSION_INCOMPLETE_DIR_ENABLED=false`),
but the *arr settings live in Postgres, not git, so the repo could not answer it.
Measured directly:

```
find /data -type f            -> 2203
find /data -type f -links +1  -> 1478
du -sh /data/downloads        -> 2.8T
du -sh /data/media            -> 2.8T
du -sch /data/downloads /data/media -> 3.3T   (single pass, inode-deduped)
```

2.8 + 2.8 = 5.6 T apparent against 3.3 T actual, so **~2.3 TiB exists once under
two paths**. A copy without `-H` writes 5.6 TiB instead of 3.2 TiB *and*
decouples every imported file from the torrent still seeding it.

**This is what settles OADP.** Velero's file-system backup does not preserve
hardlinks — so the capacity arithmetic from yesterday (9.63 TiB raw needed
against 6.66 TiB available on the RGW path) was never the binding constraint.
Even with infinite object storage, the restore would land 5.6 TiB and break
seeding. The rehearsal was still worth running: it proved the restore path at
~20 MB. It is simply not the tool for this job.

The file count is the good news. **2,203 files averaging ~1.5 GiB.** An
`rsync -H` inode map for 2,203 entries is kilobytes, so every concern about
hardlink-preserving copies at scale evaporates. (Ceph object accounting predicted
this independently: 843,743 objects at a 4,190,254 B mean = 99.9% of the 4 MiB
object size, i.e. few-and-large.)

### Throughput: the documented figure was stale by 1.6×

Phase 5 validation on 2026-06-12 recorded read 76.6 MB/s / write 22.1 MB/s, and
that number has been quoted ever since — including by me, earlier today, to
produce a "~12 h" estimate. Re-measured from a pod on the live mount:

```
single stream, 2 GiB    ->  124 MB/s
3 parallel, 2 GiB each  ->  170 MiB/s aggregate
```

So single-stream is ~1.6× the June figure and parallelism buys a further ~1.4×
(sublinear, as three spindles under EC 2+1 should be). Revised wall-clock for
3.2 TiB: **6–8 h**, not 12.

The June measurement was taken days after the HDD-tier rebalance, which is the
most likely explanation for the gap. Lesson recorded rather than the number
merely corrected: *a measurement has a date, and a date is part of the value.*

**Bonus confirmation:** 170 MiB/s is 1.43 Gbps — above a 1 Gbps line rate. The
read path therefore cannot be traversing the frontnet, which independently
confirms the "OSDs advertise backnet, clients contact mons on frontnet only for
the OSDMap" claim in CLAUDE.md.

### A read-only route worth remembering

The readonly SA cannot `exec`, and CLAUDE.md says to fall back to the CephCluster
CR status. That works for overall health but is far too coarse for per-pool
capacity. Both of these return 200 under `~/.kube/config-readonly`:

```bash
oc get --raw "/api/v1/nodes/<node>/proxy/stats/summary"                        # per-PVC used/capacity
oc get --raw "/api/v1/namespaces/rook-ceph/services/http:rook-ceph-mgr:9283/proxy/metrics"   # per-pool stored/raw/avail
```

No toolbox, no exec, no break-glass. This is the right way to answer "how full is
that pool" going forward.

### Consequences to decide before the last hop

**The HDD tier loses its only consumer.** With `media-data-pvc` gone,
`cephfs-bulk-hdd` is empty and the three HDD OSDs serve only the RGW data pool
(Loki chunks + OADP). Moving Loki chunks to garage — already queued, precondition
now cleared — empties that too. The terminus is a 3-HDD tier with no purpose:
retiring it frees one 3.5" bay per node, ~15–20 W, and makes `CephPGImbalance`
disappear on its own, since that false positive exists *only* because two device
classes are averaged together.

**Offsite coverage may not follow the data.** Immich's DB backup is documented as
`pg_dumpall` → `<library>/backups/` on the Synology NFS library → NAS offsite.
If the Synology runs a backup job over `/volume1/kubenfs`, migrating immich and
keepers off it silently drops them from that job — and lands the DB dumps on the
same single box as the photos they protect. Confirm before immich moves.

**Availability goes down, deliberately.** Media today survives losing a whole node
(EC 2+1 across three hosts). On TrueNAS it survives two disk failures but sits in
one chassis, already sharing the backnet failure domain with Ceph. Capacity and
simplicity for host redundancy — defensible, but it is a trade, not a lateral move.

### Order

Not smallest-first — **cheapest-to-lose first**: keepers (1.7 TiB, no hardlinks,
one consumer, re-downloadable) → media (3.2 TiB, hardlinks, six consumers) →
immich (137 GiB, but the only irreplaceable payload, so it goes last when the
runbook is boring).

Keepers is also the natural test vehicle for the queued Synology LACP work: its
source is the 1 G frontnet, so it is link-capped at ~118 MB/s, and with zero
hardlinks multi-stream copy is trivially safe there in a way it is not for media.

### Two prerequisites for the keepers hop

1. **The orphan rehearsal directory is no longer cosmetic.**
   `/mnt/tank/keepers/pvc-342353d7-…` sits *inside* the dataset the static PV
   hands to the PVC **as its root**, so post-cutover it would appear as a stray
   entry in transmission's `/data`. Must be removed before staging.
2. **The static PV capacity label is wrong.** `keepers-data` declares
   `capacity: 500Gi` against 1.7 TiB of data. NFS does not enforce it, so nothing
   breaks — but `oc get pv` would report a number off by 3.4×. Wants ≥ 2Ti.

## 2026-08-29 — sequencing the remaining four moves

keepers is done. Four left: repoint immich, move the family photos, move media off
CephFS, and move Time Machine off the Synology and the Mac mini. Order was open.
Planned them together rather than one at a time, because they contend for the same
three read paths and one of them has a closing window nobody would have looked for.

### The finding that set the order

**`casesensitivity` is a ZFS create-time property and cannot be changed afterwards.**
`zfs get -r casesensitivity tank` reports every dataset `sensitive` with source `-`,
i.e. set at create, not inherited. TrueNAS's own preset for a pure-SMB dataset is
INSENSITIVE + NFSV4 + RESTRICTED.

`tank/timemachine`, `tank/personal` and `tank/work` are all `sensitive`, `acltype=posix`,
and all still **192K empty**. Recreating them costs nothing today and is impossible once
data lands. That belongs to Time Machine — the workstream everyone would naturally do
last — so it gets pulled to the front on its own merits. Nothing else in the programme
has a deadline.

Refinement worth keeping: `share_type: SMB` gives INSENSITIVE, but `MULTIPROTOCOL`/`NFS`
give SENSITIVE. A photo dataset that immich NFS-reads *and* humans SMB-browse is correctly
SENSITIVE — which is what it already is — and needs only an `acltype` reconcile, which
**is** updatable post-create. A child created with `share_type: SMB` under a sensitive
parent gets INSENSITIVE regardless, so children are an escape hatch.

### Capacity does not order anything

| | |
|---|---|
| usable | 14.35 TiB (6-wide RAIDZ2, 21.8T raw) |
| used | 1.65 TiB (keepers) |
| media | 3.2155 TiB (measured two ways, 9.7 MB apart) |
| immich | 0.134 TiB |
| Time Machine | **≤ 1.00 TiB by construction** — `tank/timemachine` already carries `quota=1T` |
| family photos | **< ~2.2 TiB**, bounded by the DS418's own 4.0T-used figure minus kubenfs |

Worst case 8.21 TiB of 14.35 = **57%**, leaving 3.27 TiB of headroom below the 80% line.
Capacity does not gate, order, or discriminate between any two sequences. Recorded so
nobody re-derives it.

Photos exceeding 2.2 TiB would *contradict* established figures — that is an audit
problem, not a capacity one. And the cost that actually scales with the photo corpus is
**offsite, not pool**: ~$7.50/mo at 500 GiB, ~$34/mo at 2.2 TiB. Measure before committing
it to Leg A.

### Three non-competing read paths

Media reads CephFS (124 MB/s). Immich and photos both read the DS418 (52.2 MB/s) and must
serialise **against each other**. Time Machine reads the Macs. So media is not before or
after the Synology work — it runs *alongside* it. Combined write 124 + 52 = 176 MB/s into
a 6-wide RAIDZ2 is not free but nowhere near binding.

### Order: media → immich → photos → Time Machine

The keepers run was ordered cheapest-to-lose-first. That reasoning was "prove an unproven
mechanism on data you can afford to lose" — and the mechanism it proved (root `rsync -aH`,
NFS→NFS, privileged namespace, byte-verified) is now proven. So the question becomes which
**new wrinkle** to prove next:

- media — hardlinks (1,478 of 2,203) + a six-deployment quiesce, on re-downloadable data
- immich — a non-root copy in a baseline-PSA namespace, on an irreplaceable corpus
- photos — a DSM-side export + an undecided ownership model, irreplaceable, unmeasured

Cheapest-to-lose-first still says media. It is also the only one blocked by nothing, the
only one that *frees* anything (4.823 TiB raw), and the only one that unblocks downstream
work (Loki → garage → retiring the HDD OSDs).

### immich: copy the library, keep Postgres

The operator asked whether "repoint" could mean pointing at an empty dataset and resyncing
from the phone. Answered from the live DB rather than by argument — 1,969 assets spanning
2021-01-14 → 2026-07-03:

**Lost and manual to recreate:** 8 named persons (of 21 face clusters — detection re-runs,
the *naming* does not), 35 `isFavorite` flags, 1 album with 1,943 members.
**Auto-regenerated, not lost:** 1,969 EXIF rows, 1,317 face vectors, 1,924 CLIP vectors,
35 memories, 4,168 asset_file rows.
**Zero exposure:** shared_link 0, stack 0, tag 0, partner 0, api_key 0.

**And the unbounded one:** all 1,969 rows have `deletedAt` null, so the DB cannot tell us
how many were deleted from the phone over 5.5 years and now exist *only* in immich. That
count is unknowable, and it is exactly the set a phone resync destroys.

Re-uploading also buys nothing back. The storage template was pinned before the bulk
import and on-disk paths already conform (`/data/library/Vadzim/2024/2024-08-24/IMG_5372.dng`),
and the DB's absolute paths survive the move because `mountPath` does not change — only
which PVC backs it. Copy is ~47 min at 52.2 MB/s. Copy `encoded-video/` and `thumbs/` too:
"regenerable" inverts the economics at 278 CPU transcodes and ~3,900 resizes.

**Two blockers the keepers harness does not cover.** The immich namespace is PSA `baseline`
with no privileged binding and the server image has no rsync, so the proven copy Job
(`apk add rsync`, `runAsUser: 0`) cannot run there. A non-root copy is nonetheless
sufficient — 11,788 of 11,789 entries are already `1000980000:1000980000`, the exception
being `/data` itself, which rsync never recreates when copying contents. And the quiesce
must set `hpa.enabled: false` in git *first*: ArgoCD ignores `.spec.replicas` cluster-wide,
and a live HPA with `minReplicas: 1` reverts an imperative `oc scale` within ~30 s. The
HPA object itself *is* reconciled.

### Time Machine: start fresh

Confirmed with the operator. What is lost is version *depth* only; current data lives on
the Macs. Migrating sparsebundles means hundreds of thousands of 8 MiB band files over
1 Gbit, plus volume-UUID and `com.apple.backupd` inheritance, and macOS frequently
concludes "Time Machine must create a new backup" anyway — full cost, fresh start regardless.
The DS418 is being sold, so the history dies either way.

Build two child datasets with their own quotas rather than one share with
`auto_dataset_creation`, because auto-created children get no quota and one Mac could eat
the other's space.

### Next action

Fork `tests/keepers-truenas-migration/` into `tests/media-truenas-migration/` with three
deltas: `activeDeadlineSeconds` 43200 → 86400 (the keepers Job's own comment already says
12 h is not enough for media), the namespace/claim swaps, and — the one that is not a
find-and-replace — two new gates in the verify Job's exit code:

```
find /src -type f -printf '%i\n' | sort -u | wc -l   ==   same on /dst
du -sb /dst   ~= 3.3 TiB, NOT ~5.6 TiB
```

**Because the failure mode is silent.** If `-H` is defeated, rsync exits 0, file counts
match, the existing byte check matches, every gate goes green — and you find out when
tank/media reads 5.6 TiB or both transmissions start re-downloading 2.3 TiB. Same shape as
the `quiesced` flag ArgoCD ignored while reporting Synced/Healthy.

## 2026-08-31 — Time Machine, and the property you only get one shot at

Started the Time Machine workstream. It was pulled to the front of the four-move
programme on 2026-08-29 for one reason: `casesensitivity` is a create-time ZFS property,
`tank/timemachine` was still empty, and that is the only window in which fixing it is
free. Everything else in the programme can be done in any order; this could not.

### What the box actually looked like

The SMB stack was entirely greenfield — worth recording, because the plan had assumed
"needs its own decision set" and not much more:

```
$ midclt call service.query '[["service","=","cifs"]]'
[{'service': 'cifs', 'enable': False, 'state': 'STOPPED'}]

$ midclt call sharing.smb.query      -> 0 shares
$ midclt call user.query  '[["builtin","=",false]]'  -> only truenas_admin (smb=False)
$ midclt call group.query '[["builtin","=",false]]'  -> only truenas_admin

$ midclt call smb.config | jq .aapl_extensions
false
```

And the three datasets were confirmed still recreatable:

```
NAME               USED  REFER  QUOTA  RECSIZE  CASE       ACLTYPE  ACLMODE
tank/personal      192K   192K   none     128K  sensitive  posix    discard
tank/timemachine   192K   192K     1T     128K  sensitive  posix    discard
tank/work          192K   192K   none     128K  sensitive  posix    discard
```

191.81 KiB is what an empty ZFS dataset costs in metadata. Zero snapshots on any of them.

### The version trap, found before it cost anything

TrueNAS 25.10 replaced the old per-share SMB feature booleans with a `purpose` enum plus
a discriminated `options` object. Every pre-25.10 guide — and there are many, Time Machine
on TrueNAS being a well-trodden path — sets `timemachine: true`, `vfsobjects`,
`fruit_metadata`. **None of those fields exist on this box.** So every payload here was
derived from the box's own schema instead of from documentation:

```
$ midclt call core.get_methods | python3 -c '...sharing.smb.create...'
purpose enum: DEFAULT_SHARE LEGACY_SHARE TIMEMACHINE_SHARE MULTIPROTOCOL_SHARE
              TIME_LOCKED_SHARE PRIVATE_DATASETS_SHARE EXTERNAL_SHARE
              VEEAM_REPOSITORY_SHARE FCP_SHARE
```

That same introspection paid for itself twice more.

**First: the ordering constraint is in the schema, not in any guide.** The description of
`TIMEMACHINE_SHARE` reads *"NOTE: `aapl_extensions` must be set in the global
`smb.config`."* So the global flag has to converge before any share is attempted, and the
role is ordered global → groups → users → ACLs → shares → service. Get it backwards and
the validation error names the share, not the missing global.

**Second, and this one would have shipped broken:** `options` is a discriminated union
whose discriminator `propertyName` is `purpose` — so `purpose` is `required` *inside*
`options` as well as at the top level, on a branch that is `additionalProperties: false`.

```
$ ... schema-level required: ['purpose']
```

I had written the payload with `purpose` only at the top level. It renders fine, reads
fine, and would have been rejected outright at create. Caught by reading the branch's
`required` list rather than by trusting that a top-level field propagates down.

**Third:** `user.create`'s `group` field is the group's **database `id`**, not its Unix
`gid` — the schema is explicit ("This is not the same as the Unix group `gid` value").
So the role has to re-query groups after creating them and look the id up. Passing 3001
and expecting it to mean "the group whose gid is 3001" silently binds the wrong group.

### Assert, don't reconcile

The interesting design question was what `truenas-storage` should do when a live dataset's
`casesensitivity` does not match the declaration.

The instinct is a reconcile task, because that is what every other property in this role
gets. It is exactly wrong here. `pool.dataset.update` **accepts** the key, does nothing,
and returns success — so a reconcile would report `ok` forever while the property stayed
wrong. That is the same "declared but never applied" shape that has already produced three
separate bugs in this topic, and the same shape as the `quiesced` flag ArgoCD ignored while
reporting Synced/Healthy during the media migration.

So it asserts and fails the run, naming the drifted datasets, and the fail message carries
the remedy. Verified against the live box before it could ever fire in anger:

```
TASK [Report] ***
    "DRIFT": ["tank/timemachine:INSENSITIVE:NFSV4:RESTRICTED"],
    "declared_and_existing": ["tank/timemachine:INSENSITIVE:NFSV4:RESTRICTED"]
```

One entry, the right one — and critically, the two children that do not exist yet are
*not* flagged, because a declared-but-missing dataset gets created correctly by the next
task and flagging it would be a false alarm.

The assert also runs **before** the create task, so a wrong parent blocks its children
from being created underneath it. Children inherit `casesensitivity` at create; creating
them under a drifted parent would multiply the problem rather than surface it.

### The destroy script, and testing a gate by making it refuse

`destroy-empty-dataset.sh` is the only thing that can make that assert satisfiable. Same
shape as `bootstrap-pool.sh`: dry-run by default, gate re-derived on the box at execution
time, fail-closed.

It only ever **destroys**. Re-creation belongs to the playbook, which already knows every
declared property; a script that also created would be a second definition of the same
datasets, free to drift from `group_vars`.

A gate that has only ever been observed passing is not a tested gate, so it was run against
four datasets it must refuse:

```
--- media ---      NOT EMPTY: tank/media holds 3.23 TiB (3550638024384 bytes)
                   has 3 snapshot(s): ['tank/media@auto-20260829-0200', ...]
                   NFS share(s) still reference /mnt/tank/media
--- s3 ---         NOT EMPTY: tank/s3 holds 21.97 MiB
                   has 3 child dataset(s): [...] -- destroy children first
--- keepers ---    NOT EMPTY: tank/keepers holds 1.65 TiB
                   NFS share(s) still reference /mnt/tank/keepers
--- .system ---    .system is appliance-owned or an absolute path; refusing
--- nosuchthing -- dataset tank/nosuchthing does not exist
```

and once against the one it must pass:

```
gate passed - tank/timemachine is empty (191.81 KiB), 0 snapshots, 0 children, 0 shares
  current: casesensitivity=SENSITIVE acltype=POSIX aclmode=DISCARD recordsize=128K quota=1 TiB
```

Note it reports *every* reason it refused rather than stopping at the first — `media` trips
three independent gates and says so.

### Numbers that changed

The operator chose 1000 GiB for the Mac mini and 500 GiB for the MacBook Air. That sums to
1500 GiB and **overshoots the 1 TiB parent quota `tank/timemachine` already carried**. A
ZFS parent quota caps the whole subtree, so as declared the mini alone would have left the
MBA about 48 GiB — a failure that would surface months later as a backup that stops
completing, on the machine nobody was watching.

Parent raised to exactly the sum (1500 GiB), so it remains a real total ceiling without
ever binding before a child's own quota does.

This moves the capacity table recorded on 2026-08-29: Time Machine was budgeted at
"≤ 1.00 TiB by construction", now 1.46 TiB. Worst case across the whole programme goes
**57% → 60.5%** of the 14.35 TiB usable, leaving 5.67 TiB of headroom. Still nowhere near
the 80% line, so it still does not order anything — but the old figure is now wrong and
should not be quoted forward. (Same discipline as the throughput number that got quoted
for months after it went stale.)

`recordsize` also moved, 128K → 1M, for both children. Time Machine over SMB writes a
sparsebundle whose payload is 8 MiB band files: at 1M that is 8 records per band with no
read-modify-write on a full-band write; at 128K it is 64 records and 8× the indirect-block
metadata, on a 6-wide RAIDZ2 of spinning disks. `recordsize` **is** updatable, unlike the
other three — but it applies to new writes only, so it has to be right before the first
backup rather than before the first byte.

### Ownership: one owner of the concern

`tank/immich` declares `owner_uid` and gets a `filesystem.chown`, because it is POSIX-mode
and there the numeric owner *is* the access control. The Time Machine children deliberately
do **not**, even though they also need a specific owner. They are `acltype=NFSV4` +
`aclmode=RESTRICTED`, where the ACL is the access control — a bare chown would leave the
inherited ACL untouched while looking like it had worked. One `filesystem.setacl` sets owner
and ACL together, so there is exactly one place that decides who can write there.

The ACL is a single `owner@ ALLOW FULL_CONTROL` with `INHERIT`, and nothing else. With no
`everyone@` entry NFSv4 denies by default, so each Mac's account reaches only its own
dataset. `smbd` runs as root and bypasses the ACL, so the share still works.

The drift check on that ACL has a boundary worth stating rather than papering over: it
re-applies when the owner is wrong, the acltype is not NFS4, the ACL is trivial (never set
or stripped), or the set of ACE `tag:id` pairs differs — so a rogue grant added by hand
**is** caught. It does **not** catch someone downgrading `owner@` from FULL_CONTROL to
MODIFY in the UI, because `getacl` returns perms expanded into individual flags while the
declaration uses the BASIC form, and comparing them would mean reimplementing the
middleware's expansion table in Jinja.

### Passwords: choosing noise over silence

`user.query` exposes only the NT hash, and Ansible's builtin `hash` filter has no MD4, so
the declared password cannot be hashed for comparison without leaving the all-builtin
invariant. That leaves two options: set the password only at create (a rotated vault value
then silently never applies — the trap again), or set it every run.

Chose every run, with `changed_when: false` because setting a password to the value it
already has changes nothing observable. The task is idempotent in *outcome* even though the
call always executes, and a vault rotation always lands.

The vault stays optional for the whole topic. Everything in the SMB role except the two
passwords converges without it — global flag, groups, ACLs, shares, service. When the vault
is absent the role **says so per account** instead of reporting a clean converged run that
no Mac can actually log in to:

```
SMB account 'tm-macmini' was SKIPPED -- its vault password
(truenas_smb_password_macmini) is not loaded. Its share is live and its dataset
is ACL'd, but that Mac cannot authenticate until you re-run with `--ask-vault-pass`.
```

That line exists because a skipped task and a converged task render identically in the
recap — the same ambiguity that makes `--check` structurally useless for this playbook.

### `tank/work` — deliberately not decided

Left alone. Pure-SMB would want INSENSITIVE like `timemachine`; multiprotocol would want
SENSITIVE like `personal`, which immich will read over NFS during the photo import. Nobody
has decided which and no consumer exists yet, so guessing would just be a coin flip with a
one-way door behind it.

Recorded in `group_vars` and the README with the thing that actually matters: **the deadline
is not a date, it is the first byte written.** ZFS emits no warning at that moment and the
property keeps reporting a valid value forever after.

### Applied the same evening — and it worked first time

```
PLAY RECAP
truenas : ok=57  changed=9  unreachable=0  failed=0  skipped=26

TASK [Assert the box converged]
"Converged: every declared dataset (incl. create-time-only properties), export,
 SMB share, snapshot task, cron job and the scrub schedule are live."
```

with every drift list empty, including the two new ones:

```
"dataset_createtime_drift": [],
"smb_shares_missing": [],
```

The destroy ran first and the gate printed the drift it was there to fix:

```
gate passed - tank/timemachine is empty (191.81 KiB), 0 snapshots, 0 children, 0 shares
  current: casesensitivity=SENSITIVE acltype=POSIX aclmode=DISCARD recordsize=128K quota=1 TiB
>>> destroying 'tank/timemachine' (irreversible, one-shot)
True
>>> verifying it is gone (expect [])
[]
```

Verified afterwards against the box rather than trusting the recap — the playbook can
assert its own declarations converged, it cannot tell you Samba generated something a Mac
will accept:

```
NAME                       USED  QUOTA  RECSIZE  CASE         ACLTYPE  ACLMODE
tank/timemachine           591K  1.46T       1M  insensitive  nfsv4    restricted
tank/timemachine/macmini   192K  1000G       1M  insensitive  nfsv4    restricted
tank/timemachine/mba       192K   500G       1M  insensitive  nfsv4    restricted

/mnt/tank/timemachine/macmini  uid=3001 gid=3001 acltype=NFS4 trivial=False
     owner@ -1 ALLOW {'BASIC': 'FULL_CONTROL'} {'BASIC': 'INHERIT'}

[macmini-tm]
    fruit:time machine = True
    vfs objects = fruit streams_xattr shadow_copy_zfs ixnas zfs_core io_uring
```

### The two things the design got right, confirmed empirically

**mDNS discovery works with no extra configuration.** The MacBook Air found `mba-tm` on
`truenas.local` on its own — avahi was already running and Samba registers the Time Machine
service itself once `fruit:time machine` is set. Nothing had to be declared for it. Worth
recording because it was the one part of the chain with no server-side proof available:
a share can be perfectly configured and still be invisible in the Time Machine picker.

**The ZFS child quota propagates to the SMB client.** macOS reported **536,87 GB available**
for `mba-tm` — exactly 500 GiB. That closes the open question the design had been assuming
its way past, and it retroactively justifies `timemachine_quota: 0`: the client is already
seeing the true size, so the SMB-level value would have been a second, redundant ceiling
free to disagree with the real one.

It also settles the client-side **Disk Usage Limit**, which should be left at None. Because
the quota is advertised honestly, macOS is managing a volume whose real size is 500 GiB —
the same situation as a dedicated USB disk, which is Time Machine's best-tested shape. A
Custom limit would reintroduce exactly the two-disagreeing-ceilings problem.

### Backup encryption: ON, and the reason is the drives

The pool is deliberately **not** ZFS-encrypted (decided 2026-08-25: one-way door, conflicts
with unattended import after a power event). So Time Machine's own client-side encryption is
the only encryption this data will ever have.

The deciding argument is not "backups should be encrypted" in the abstract — it is that the
pool is six **used datacenter pulls at ~43k hours**. Some of those drives will fail and leave
the building during the life of these backups, carrying a full image of a laptop. Encryption
is transparent server-side (Samba and ZFS see opaque band files, no interaction with
`fruit:time machine`); the only real cost is that the passphrase must be stored somewhere
durable, because it cannot be changed later without starting over.

### Still open after the apply

- **Nothing alerts if a Mac stops backing up.** `pool.snapshottask.query` covers
  `tank/{media,immich,backup}` and not `tank/timemachine` (correct — Time Machine keeps its
  own history, and snapshots would pin rewritten bands against a hard quota). The monthly
  scrub covers the whole pool. But there is no signal at all for "the MacBook Air last
  completed a backup 40 days ago", which is the same detection-without-delivery shape that
  let the Synology wildcard cert expire unseen for a month.
- **SMTP is still unconfigured** — `mail.config` reads `outgoingserver='' smtp=False`, and
  the playbook reports `alerting_unconfigured: true` on every run. So even the SMART cron
  jobs and ZFS alerts mail into a void. The vault now exists, which was the blocker; adding
  the SMTP vars is a small edit away.
- **A side effect worth writing down: creating `vars/vault.yml` cost this topic its
  no-prompt property.** The `first_found` + `errors='ignore'` pattern only skips a vault that
  does not exist; once an encrypted one does, `include_vars` needs the password. So
  `playbook.yml` now requires `--ask-vault-pass` like technitium's, and can no longer be run
  non-interactively. `check.yml` is unaffected. This was a known, stated trade before the
  file was created — recorded here so nobody re-derives it as a regression.

### State at end of session

**Applied and live.** Both Macs are connected and running their first backups; `eno1` peaked
at **912 Mb/s**, i.e. the 1G frontnet at line rate, shared between the two. The original
pre-apply plan was:

```bash
cd ansible/truenas
./destroy-empty-dataset.sh timemachine --destroy
ansible-playbook -i inventory.yml playbook.yml --ask-vault-pass
```

with the two SMB passwords added to `vars/vault.yml` first, or the shares come up with no
account able to authenticate (and the run will say so).

Validated so far, all read-only: playbook `--syntax-check` passes; the drift detector was
exercised against live data and flags exactly `tank/timemachine`; the destroy gate was
exercised against five datasets and refuses four; a scoped `--check` of `truenas-smb`
against the live box completes with no templating error; and both share payloads were
rendered and checked against the middleware schema by hand.

## 2026-09-05 — verifying the rollback still exists, and consolidating the numbers

Two days before the media soak window closes (~2026-09-06), checked that the thing the
soak is protecting actually still exists. `media-data-pvc` is retained on `cephfs-hdd`
purely as the rollback that is not a 3.2 TiB re-copy — but nobody had looked at it since
the cutover.

```
POOL                                       ID       STORED          RAW    MAX_AVAIL
nvme-replicated                             1   312.33 GiB   937.00 GiB   152.51 GiB
ceph-objectstore.rgw.buckets.data          10    12.49 GiB    37.46 GiB     1.83 TiB
cephfs-bulk-hdd                            17     3.22 TiB     4.83 TiB     3.67 TiB
cephfs-metadata                            18    180.3 MiB    541.0 MiB   152.51 GiB
```

Intact. 3.22 TiB stored × 1.5 (EC 2+1 amplification) = 4.83 TiB raw, exactly as it
should be. The rollback is real through the end of the window.

**This was a false alarm I raised myself, and the mechanism is worth recording.** The day
before, I read the same metric endpoint and reported "pool 1 = 341646253492" with the
worry that the EC pool held 341 GB rather than 3.2 TiB. Two errors compounded:

1. I piped through `head -12`, which cut the output off at pool 12 — **`cephfs-bulk-hdd`
   is pool 17 and was never in the output I read.**
2. Pool 1 is `nvme-replicated`. I treated an unlabelled `pool_id` as if it were the one
   I was looking for, because the metric line carries the id and not the name.

The fix in the query is to join `ceph_pool_metadata` (which carries `name`) against
`ceph_pool_stored` on `pool_id` first, and print names — never reason about a bare
`pool_id`. CLAUDE.md had recorded `pool_id="17"` correctly since 2026-08-28; I just
didn't check my own reading against it before raising the alarm.

Incidental from the same output: `nvme-replicated` shows **152.51 GiB MAX_AVAIL** against
312 GiB stored. Not alarming yet, but it is the tightest pool on the cluster and worth
watching — the weekly `node-fstrim` DaemonSet is what keeps it from drifting up, since
`ceph-nvme-block` has no `discard` mountOption.

### Consolidating the throughput numbers

Wrote `data/storage-throughput.md` — every measured figure for all three backends in one
table, each with the client count, stream count, path and method that produced it.

The reason is a pattern that has now repeated five times in this repo: **the number was
usually fine, and the conditions were invented.**

| Claimed | Actual | What went wrong |
|---|---|---|
| "~200 MB/s" CephFS read | 76.6, later 124 MB/s | unmeasured guess, 2.6× high, quoted for months |
| 76.6 MB/s CephFS read | 124 MB/s | real, but two months stale |
| "~270 MB/s peak" TrueNAS | neither peak nor ceiling | a guess dressed as a measurement |
| "246 MB/s sustained" | 246 = one reader; 431 for two | real number, wrong label |
| "~190 MB/s" Time Machine | ~114 MB/s, 1G-capped | derived from a *guessed elapsed time* |

Four of those five are the same failure: a real measurement, relabelled with conditions
nobody checked. So the file's organising rule is that a row without its client count and
method is not reusable, and the corrections table stays in the file rather than being
tidied away — the point is to make the shape recognisable next time.

It also records what is still **unmeasured**, which turned out to be more than expected:
TrueNAS *write* throughput (every figure on record is read), TrueNAS beyond 2 concurrent
readers (it scaled 1→2 nearly linearly and 431 MB/s is still only 34% of 10G),
`nconnect=N` on any mount, and small-file/metadata performance anywhere — the *arr*
library scans are a metadata workload and nothing characterises it.

Closed the "Benchmark CephFS-HDD vs TrueNAS-NFS" README TODO in the same pass; both sides
have been measured since 2026-08-29 and the item had been carrying a stale caveat ("unknown
whether 270 MB/s is a ceiling") that the 431 MB/s two-reader figure already answered.

## 2026-09-05 — building a benchmark harness, and what it cost

Storage change first, because the rule says so: added `tank/bench` (200 GiB,
later 500 GiB), its NFS export, and an `nfs-truenas-bench` StorageClass. All
three exist for one reason — **benchmarking `nfs-truenas-media` would have
written into the live media library.** csi-driver-nfs provisions one
subdirectory *per PV inside the share*, and every NFS class here is `Retain`,
so a benchmark PVC on the media class creates `pvc-<uuid>/` inside 3.39 TiB of
real data and orphans it afterwards. The harness now refuses the three
production classes by name.

Also fixed a defect that had been latent since the topic was written: **`quota`
was declared but never applied to an existing dataset.** It appeared exactly
once in `truenas-storage`, inside the *create* payload, so changing a quota in
git did nothing to a dataset that already existed — and the play still reported
`changed=0` and "Converged", because the convergence block never looked at
quota either. Found by predicting `changed=1` for a 200G→500G bump, getting
`changed=0`, and checking the box instead of assuming the prediction was wrong.
Fourth instance of "declared but never applied" in this topic.

### The harness

`tests/storage-benchmark/` — six fio workloads x three client counts x three
backends, run as Jobs from inside the cluster, which is the only place with a
path to all three locations at once.

The point was never the numbers. Five throughput figures in this repo have been
wrong and four failed identically: *the measurement was real and the conditions
were invented.* So the harness makes conditions structural — the same code that
runs the test emits the row, and backend / workload / clients / node placement
/ filesize / date cannot drift from the figure they describe. fio's JSON is
parsed, never transcribed. And every row is cross-checked against the MikroTik's
own port counters, because fio reports what the client believes and the switch
reports what crossed the wire.

### Nine defects, found by running it

`declare -A` (bash 3.2 on macOS has no associative arrays). `numfmt` (GNU
only). `envsubst` (not in the ceph image). `sort | head` under `pipefail`
(SIGPIPE, but only once output exceeds the pipe buffer — so every big-file run
passed and 80,000 files killed it instantly). A column-0 heredoc terminator
inside a YAML block scalar (valid bash, valid-looking YAML, invalid manifest —
three runs exited 0 having created nothing). `oc wait --for=condition=complete`
(cannot observe failure, so it blocked on an already-Failed job for its full
4783s deadline). A filesize smaller than the server's RAM (returns cache
figures, silently). A deadline that ignored layout (killed a run mid-layout,
and the partial files it left poisoned the next two).

And the expensive one: **a dangling `${WIN}`**, left behind when the window
arithmetic was replaced, which under `set -u` aborted the script *after* each
job Completed but *before* the result was parsed or the job deleted. Twelve
jobs ran successfully, produced no rows, were never cleaned up, and the driver
advanced as if nothing had happened.

### What actually found it

Running **one cell with the driver's display filter removed**. The filter was
hiding the error text, and separately could not match two-hyphen workload names
(`rand-write-4k`), so successful results were invisible too. Two bugs
concealing each other behind a third. When a harness goes quiet, take the
filter off before theorising.

I also blamed the wrong cause first — `grep -m1` under `set -e` — and committed
that claim before the unfiltered run contradicted it. The correction is in the
log at `000ccf4`.

### The instrument was the unreliable one

The worst error of the day was epistemic rather than mechanical. I built the
switch cross-check to catch fio lying, then trusted it *over* fio without ever
validating it — and constructed an elaborate client-page-cache theory (94 GB of
node RAM, fio only reading the first 6.6 GiB of a 64 GiB file) to explain
readings that were artifacts of my own query.

Two defects in it: the window reached back before the job started, capturing the
previous run's traffic; and `rate(...[1m])` against a **30-second scrape
interval** gives two samples, so a 60s burst straddling a boundary averages with
idle time and reads ~25% low. Replaced with an `increase()` counter delta over
the exact window the pod reports for its fio run.

With that fixed, fio and the wire agree at a **0.93 payload/L2 ratio** — which
is what 1500-byte framing predicts. O_DIRECT was working the whole time. There
was never a caching problem.

### What was learned about the storage

Very little, and none of it from the finished machinery. From the switch
counters and the early runs, before the harness was trustworthy:

- The DS418 **saturates its 1 GbE link** in both directions on sequential
  access — 969.5 Mb/s read, 975.1 Mb/s write, against a 1000 Mb/s link. It is
  link-bound, not box-bound, which is the opposite of what the 52.2 MB/s
  migration figure implied.
- At **4k random it is spindle-bound**: 853 read IOPS, ~3.3 MiB/s, which is
  2.8% of the link. Random writes reach 7196 IOPS because the NAS absorbs and
  coalesces them.

That refines the LACP question usefully: **bonding helps sequential and does
nothing for random**, so the payoff depends entirely on what the box serves.
But the 52.2 MB/s from the keepers migration and the 133 MiB/s here are both
true and measure different things — mixed real files versus one contiguous
stream. Which is the whole argument for recording conditions.

### Cost

About two hours of wall-clock for zero quotable rows. Most of it self-inflicted:
the `${WIN}` edit, a display filter that hid its own errors, and a blanket
`oc delete job` that destroyed twelve cells of recoverable pod logs minutes
after I had confirmed they were recoverable.

The harness is real and the defects it found are real. Whether that was worth
two hours against hand-measuring during actual migrations — which is where every
figure in `data/storage-throughput.md` came from — is genuinely open, and is
question one for the review.

---

## 2026-09-05, later — the Synology grid, and three things the harness got wrong about itself

Restarted the full 6x3 Synology grid with the corrected wire cross-check. Four
cells in, the shape was already interesting:

| workload | c3 | c2 | c1 |
|---|---|---|---|
| seq-read-1m  | 120.6 | 118.2 | 108.5 MiB/s |
| seq-write-1m | 117.1 | | |

Flat from one client to three, parked on 1 GbE. That is the LACP question
answering itself — and it contradicts the 52.2 MB/s single-client figure the
README's decision table was built on, which said the *box* was the bottleneck
and the link had headroom. It does not.

Except I cannot quote any of it yet, because verifying it turned up three
defects in the measurement, not the storage.

### 1. The corpus is per WORKLOAD, not per client

I had written in `run.sh` that a 3-client run lays out "two 64 GiB corpora per
client -- the big-file one and the smallfile one -- so 384 GiB total". That is
wrong, and it was wrong from the moment it was written. fio derives its filename
from the JOB name, so each of the six workloads gets its own corpus. Exec'd into
a running pod rather than reasoning about it further:

```
$ ls -la /data/nfs-csi/c0
rand-read-4k.0.0    68719476736
rand-write-4k.0.0   68719349760
seq-read-1m.0.0     68719476736
seq-write-1m.0.0     6891241472
```

Four files, one per workload run so far, 64 GiB each. The real footprint is
6 x 64 GiB x 3 clients = **1152 GiB**, three times what the capacity gate asks
for. The Synology has 7.0 TB free so it never noticed; `tank/bench` at a 500 GiB
quota and the CephFS PVC at 600 Gi would both have died partway through layout,
which on CephFS-HDD is about four hours in.

That last file is the second defect, sitting in plain sight: `seq-write-1m.0.0`
is 6.4 GB against a 64 GiB target. The size gate checks **the largest file in
the directory**, not the file the current workload is about to use, so a short
corpus passes as long as some *other* workload's corpus is full-size. The exact
poisoning shape the gate was written to catch, walking straight through it.

### 2. The physical ceiling was never established, so "impossible" was a guess

Cell 1 (`seq-read-1m`, c=3) came back 120.6 MiB/s and the harness flagged it
SUSPECT: fio claimed more than crossed the wire. Before believing that, I
checked what the wire actually is.

```
mktxp_interface_rate{routerboard="home-router", name="nas"} = 1000
ether9..ether16 = 0
```

One Synology port, 1 GbE, and the DS418's second NIC is not cabled — so a hidden
second link is not the explanation. Then the part I had never measured:

```
$ ip link show br-ex
11: br-ex: <...> mtu 1500
```

**MTU 1500 on the frontnet path.** 1448 bytes of TCP payload per 1538 bytes on
the wire is 94.1%, so a 1 GbE link tops out near 941 Mb/s of NFS payload — about
112 MiB/s. Which means cell 4's `seq-write-1m` at **117.1 MiB/s, annotated
`ok`**, is above the physical ceiling and passed as clean, while cell 1 at 120.6
was flagged. The annotations are unreliable in *both* directions.

Root cause is mundane: the comparison mixes MiB/s with MB/s and compares fio's
payload against the switch's L2 framing, a 5-8% error against a 1.05 SUSPECT
threshold. The same order of magnitude as the thing being tested.

This is the second time in one day that the cross-check, not the storage, was
the broken instrument. The lesson I actually take from it: **a checker built to
catch a lie needs its own calibration before its verdicts mean anything.** The
ceiling it compares against has to be derived from a measured MTU and a measured
link rate, written down, not assumed.

The recoverable part: both raw numbers are recorded in the results TSV, so this
is recomputable after the grid finishes. No cell needs re-running.

### 3. Losing the pod logs, again

`run.sh` deletes each Job as soon as it has parsed the result, which takes the
per-client `FIO_START_EPOCH` / `FIO_END_EPOCH` with it — the same loss that cost
36 minutes earlier today. Rather than change a running harness, added a
read-only harvester alongside it that snapshots every benchmark pod's log every
5 s until the pod disappears. First thing it proved: client start times spread
only ~6 s across a 65 s window, which rules out "the three clients did not
overlap, so summing their bandwidth is invalid" as the explanation for the
over-ceiling numbers.

### Quota, and mirroring a manual change back into code

Operator raised `tank/bench` by hand in the UI, 500 GiB -> 1500 GiB, once the
1152 GiB footprint above was understood. Mirrored into
`ansible/truenas/group_vars/all.yml` the same day — not as bookkeeping, but
because the `truenas-storage` role **reconciles quota on every run** as of this
morning. Leaving the file at 500 GiB would have armed the next playbook run to
shrink a live dataset back under its own contents, mid-benchmark. A reconcile
loop makes drift dangerous in a way that a create-only role never was.

### New: `verify-backend.py`

`run.sh` annotates one row at a time and structurally cannot see anything else.
Every defect that has cost this harness real time was only visible **across**
rows: a partial-file read looks fine on its own and is impossible only next to
the link rate; instrument bias is indistinguishable from caching until you can
see that it is *systematic*. So the grid now gets a second pass that reads all
18 rows and asks what one row cannot:

- coverage — all 18 cells present, no silent gaps
- the MikroTik cross-check as **two** questions: is any row above the link's
  physical ceiling (fio is wrong), and is *every* row biased the same way (the
  checker is wrong)
- aggregate scaling across client counts, which is the LACP signal
- node spread — 3 clients on 3 nodes is 3 NFS mounts is 3 flows; 3 clients on
  one node is one flow and cannot show what bonding would do

It prints findings and never edits or deletes rows. Exit 1 means do not proceed
to the next backend.

---

## 2026-09-05, night — twelve verified Synology rows, and the small-file wall

Run 2 of the Synology grid, with the start barrier in. Twelve bulk cells landed
clean and verified; the six small-file cells did not land at all. Both halves
are worth writing down, because the failures were more instructive than the
successes.

### The barrier changed the answer immediately

```
### BARRIER_RELEASED waited 45s, 3 clients, target 1788633839
### BARRIER_RELEASED waited 48s, 3 clients, target 1788633839
### BARRIER_RELEASED waited 53s, 3 clients, target 1788633839
### FIO_START_EPOCH 1788633839   (x3)
```

Three different waits, one identical start. `seq-read-1m` at 3 clients went from
120.6 MiB/s (run 1) to **112.6 MiB/s** — and that drop is the point: 112.6 MiB/s
is 945 Mb/s of payload, and a 1 GbE link at MTU 1500 with TCP timestamps on
(checked: `net.ipv4.tcp_timestamps=1`, so 1448 B payload per 1538 B frame) tops
out at 941 Mb/s. Run 1's figure sat *above* the physical ceiling. Run 2's sits
on it.

### The verified table

| workload | c3 | c2 | c1 | wire (corrected) |
|---|---|---|---|---|
| seq-read-1m | 112.6 | 111.1 | 109.2 MiB/s | 984 / 982 / 961 Mb/s rx |
| seq-write-1m | 110.3 | 110.3 | 105.1 MiB/s | 968 / 962 / 914 Mb/s tx |
| rand-read-4k | 1.4 (360 iops) | 2.0 (519) | 1.8 (471) | 13 / 26 / 29 Mb/s rx |
| rand-write-4k | 30.0 (7690 iops) | 25.0 (6402) | 27.9 (7143) | 298 / 253 / 264 Mb/s tx |

All twelve carry `ok` from the byte-level wire recheck, with client
synchronisation at 99-100%.

**The LACP verdict, finally measured.** Sequential is flat across client count
and pinned at the link in *both* directions — 109-113 MiB/s read, 105-110 MiB/s
write, against a ~112 MiB/s ceiling. The DS418 saturates 1 GbE with a single
client and gains nothing from two more. So bonding **would** help multi-client
sequential, because there is demand the link cannot carry. It would do nothing
for `rand-read-4k`, which peaks at 2 clients (2.0 MB/s, 519 iops) and *falls* at
three (1.4 MB/s, 360 iops) — four SHR spindles thrashing on seek, using 13-29
Mb/s of a 1000 Mb/s link. This also retires the old "52.2 MB/s, the box is the
bottleneck" figure the README's decision table was built on. It was wrong.

### Correcting the wire figures, and how wrong they were

`recheck-wire.py` now recomputes each row from raw counter deltas over the fio
window and rewrites the wire columns, carrying the superseded value into the
note so the correction is auditable:

```
745.1  -> 983.9 Mb/s     (live check read 24% LOW)
1263.7 -> 960.9 Mb/s     (live check read 32% HIGH -- above 1 GbE line rate)
1039.2 -> 962.1 Mb/s     (ditto, impossible)
424.2  -> 253.3 Mb/s
```

Three of the original figures exceeded the line rate of the link they claimed to
measure. `increase(counter[span+30s]) / span` against a counter that only
refreshes every 30 s does that.

One refinement the data forced: the framing model is only valid at bs=1M. Large
sequential rows land at 1.07-1.08x expected bytes; 4k rows land at 1.1-2.0x,
because per-operation NFS/RPC overhead is a large fraction of a 4 KiB payload.
The first version flagged those as NOISY, which mislabelled good rows. The
direction that is *always* diagnostic is the low one — fewer bytes on the wire
than fio claims is physically impossible — so the upper bound now applies only
to large-block workloads.

### The small-file wall, and three wrong hypotheses

`smallfile-write` at 3 clients never completed a corpus. The sequence:

1. **"fsync is the bottleneck."** Layout was running at 17 files/s aggregate,
   an ETA of 50 hours for 3.1M files, ~166 ms per 64 KiB file — disk-commit
   territory. Added `--fsync=0` to the layout invocation only (defensible on its
   own terms: the measured run rewrites those files with `fsync=1`, so how they
   were first created changes no number). Result: **20 files/s**. No effect.
2. **"the directory is full of stale files from this morning."** 391,612 entries
   in one client directory, far more than the stopped attempt could have made.
   Composition check: **391,608 of them were the new corpus, 0 stale.** Dead.
3. **"the creation rate decays as the directory fills."** Coherent with both the
   391k already present and the 20 files/s now. Measured before acting, and the
   measurement killed it too.

What the measurement actually found:

```
sample A: 391608 files       sample B (301s later): 391608 files
apparent size: 0             blocks on disk (KiB): 0
fio state: Dl                (uninterruptible sleep -- blocked in NFS)
```

**Every file is zero bytes**, early ones and late ones alike, and creation had
completely stalled. `fio --create_only=1` on a *write* job creates the files and
lays out no data — it has nothing to lay out, because the job itself will write
them. The layout step is a no-op for write workloads.

That single fact also explains an anomaly from earlier in the day that I had
noted and not chased: `seq-write-1m.0.0` sitting at 6.4 GB against a 64 GiB
target while the size gate passed. The gate checks *the largest file in the
directory*, not the file this workload will touch, so a full-size
`rand-read-4k.0.0` next door waved it through. Two symptoms, one cause.

Consequence for the campaign, beyond small files: **write workloads have been
measuring allocation, not overwrite.** On the Synology that changes nothing —
the link saturates either way — but on TrueNAS and CephFS-HDD, where the link is
not the constraint, extending a file and rewriting one are different operations
with different costs. That needs fixing before either of those backends runs.

Stopped there rather than spend a fourth hypothesis at midnight. Twelve rows are
verified and quotable; the small-file design needs rethinking rather than
patching, and one candidate is worth noting now: a flat million-file directory
is not what the workload was supposed to model. An *arr library is a tree.
fio takes colon-separated `directory=` and distributes files round-robin, which
would both spread the metadata load and make the test more honest about what it
claims to represent.

---

## 2026-09-06, small hours — TrueNAS measured, and a number that describes a dataset

Twelve TrueNAS bulk cells, zero failures, with the read-shaped layout and the barrier
both in. The layout fix was confirmed on the wire before the first result landed:

```
tank/bench USED: 62.9G -> 67.4G      (growing)
home-switch/TrueNAS tx: 302.3 MB/s = 2419 Mb/s
```

Under the old code that same step produced zero-byte files and near-zero traffic.

| workload | c3 | c2 | c1 | vs Synology |
|---|---:|---:|---:|---|
| `seq-read-1m` | 463.7 | 530.3 | 519.3 MiB/s | **4.7x faster** |
| `seq-write-1m` | 104.0 | 102.7 | 86.8 MiB/s | ~0.9x — no advantage |
| `rand-read-4k` | 0.8 (205 iops) | 0.8 (209) | 1.5 (375) | ~0.4x |
| `rand-write-4k` | 0.2 (61 iops) | 0.2 (60) | 0.2 (60) | ~125x slower |

Sequential reads are **pool-bound, not link-bound** — 530 MiB/s is 4.45 Gb/s on a 10 GbE
link, and a third client makes it worse. That also retires the old "scales with
concurrency, so a single-client number is not the ceiling" line in
`data/storage-throughput.md`, which came from two migration passes rather than a client
sweep. With a real sweep the curve is flat-to-falling; one client gets essentially all
of it.

The headline that would have been wrong: **"TrueNAS is 125x worse than the Synology at
random writes."**

```
tank/bench  recordsize  1M          zpool tank:  raidz2-0 (6 disks)
tank/bench  sync        standard    ...and nothing else. No log vdev.
```

`recordsize=1M` means a 4 KiB request touches a whole 1 MiB record — **256x
amplification in both directions**. The arithmetic closes: 375 iops x 1 MiB is ~375 MB/s
of real disk work, which is exactly what this pool does sequentially. The disks are not
slow; they are moving 256 bytes of record for every byte asked for. On top of that,
`sync=standard` with no SLOG puts every NFS sync write in the ZIL on those same six
spindles.

The Synology sits on a 4 KiB-block filesystem. So the comparison is of **record sizes**,
not hardware — and 1M is the *correct* setting for `tank/bench`, which inherited the
shape of media/immich/keepers where files are large. All four rows now carry that caveat
inline in the results TSV, and the layout string records `recordsize 1M, no SLOG` so
future rows can never lose it. Queued: a `tank/bench16` dataset at `recordsize=16K` to
make `rand-*` a hardware comparison.

This is the same failure the harness exists to prevent, one level up. The measurement was
real; the conditions were unstated. Unstated conditions are how "TrueNAS is terrible at
small IO" becomes repo folklore.

### A gate I nearly broke on the same night I argued for it

The first verification pass printed **CLEAR TO PROCEED** while one row read
`wire 259.95x expected` and was marked `ok`. My shared-port caveat appended a note to a
*passing* verdict instead of replacing it, so a row whose switch port carried 260x the
expected bytes was recorded as checked and fine. One commit earlier I had written that a
gate nobody believes is worse than no gate, and then built one.

A shared-port ratio above 1.5 is now `UNCORROBORATED` — the fio figure stands, the wire
cannot confirm it — and the verifier escalates to blocking if more than half the grid is
uncorroborated. The honest result for TrueNAS is 6 of 12 uncorroborated, all `rand-*`,
where the payload is ~1 MB/s and the live media/immich/keepers NFS traffic on the same
10G port dwarfs it. The Synology had no such problem: nothing else uses that port, and
its ratios sat at a tight 1.07-1.08.

### Small files: the layout works, the scale is still unknown

Calibration on the Synology reached its first point and proved the read-shaped layout:

```
corpus files (subdirs only): 8192 / 8192
one file: 65536 smallfile.0.0
layout.fio: rw=read  filesize=64k  nrfiles=2048
```

Real 64 KiB files, all of them, spread across 64 subdirectories. Compare with the
391,608 zero-byte files the old layout produced. The second calibration point — the one
that cancels fixed costs and yields a marginal per-file rate — was still running when the
session ended, so the question "is 1,048,576 files per client tens of minutes or hours"
is still open. It is the first thing to run next session, and it needs five minutes, not
an evening.

---

## Power optimisation: measured, then abandoned on the evidence (2026-09-08)

Asked to plan power optimisation for the NAS. Measured first, and the measurements killed the project —
which is the useful outcome, because the alternative was a week of tuning for noise.

**Lever 1: drive spindown. Dead.** The 36 h workload sampler (`tests/truenas-workload/`) had 25.2 h of
per-dataset counters at 60 s. Contiguous idle windows:

```
samples with delta: 1513  (~25.2 h at 60s)
zero-IO minutes:    0  (0.0%)
longest zero run:   0 min
total bytes moved:  534.9 GiB
```

**Not one 60-second window with zero pool IO in 25 hours.** Spindown needs minutes of idle to be worth the
spin-up cost and the Load_Cycle_Count wear; it has zero. Where the IO comes from:

| dataset | ops | bytes |
|---|---|---|
| `tank/timemachine/macmini` | 1.14 M | **327.5 GiB** |
| `tank/media` | 2.40 M | 123.6 GiB |
| `tank/timemachine/mba` | 0.49 M | 38.8 GiB |
| `tank/keepers` | 0.62 M | 37.2 GiB |
| `tank/s3/meta` | **1.69 M** | 5.8 GiB |

Time Machine is 366 GiB — 68 % of all bytes. But note `tank/s3/meta`: **1.69 M ops for 5.8 GiB**, the
highest op-to-byte ratio on the box. That is garage's metadata under Loki's chunk writes, and it is a
continuous small-IO trickle. Even if both Macs stopped backing up, the cluster alone guarantees the pool
never idles.

**Lever 2: CPU. Already optimal.**

```
governor = powersave, driver = intel_pstate
C10 residency = 1,113,371 s of ~1,187,000 s total = 93.8% in the DEEPEST C-state
```

A Xeon E-2146G spending 93.8 % of its life in C10 has nothing left to give.

**Lever 3: the ceiling and the floor, from 15 days of plug data.** The Shelly plug predates the pool, so
the burn-in period is preserved as a natural full-load reference:

```
08-25 -> 08-27   81-84 W    badblocks burn-in: 6 drives at full tilt
08-28 -> today   67-72 W    production
quietest hours   65.8 W     observed floor
```

Current draw is **~3 W above the observed floor**, and the entire span from full-tilt to floor is ~17 W.
So removing *all* workload would save about 3 W — inside the +/-1.5 W noise band the `truenas` control
established during the same day's Ceph decommission measurement.

**Conclusion: do nothing.** 6x HUS726040 at ~6.9 W idle is ~41 W, which after PSU conversion is roughly
70 % of the box's 69 W. The spindles ARE the power budget and they cannot stop. ASPM is still at
`[default]` rather than `powersave` and could be worth 1-3 W, but that is unmeasurable here and carries
real risk with the ConnectX-4 — not a trade worth making for a number you cannot verify.

**The only real lever is hardware, and it is a future purchase decision, not a tuning task:** fewer,
larger, slower drives. Six 7200 RPM 4 TB spindles for 24 TB raw is the expensive way to hold this data;
two or three 5400 RPM 12-16 TB drives would deliver the same capacity at roughly a third of the spindle
power. That is a pool rebuild, so it belongs to the next capacity cycle rather than to a power project.

**Worth keeping as method:** the honest answer here came from three independent measurements that each
could have been guessed wrong. "Spin the drives down" is the obvious first suggestion and it is
impossible. "Tune the CPU" is the obvious second and it is already done. And the plug history happened to
contain a full-load reference nobody planned to capture, which is what turned "current draw" into
"current draw relative to a floor and a ceiling" — the only framing in which 3 W is recognisable as
noise rather than opportunity.

## Getting the NAS into Grafana — and the survey mistake that nearly picked the wrong source

2026-09-08. The NAS had zero representation in the cluster's Grafana, which had become the largest observability
hole in the homelab: after the 2026-09-07 retirement of the Ceph HDD tier, **Loki's chunks and Velero's backup
target both moved onto an unmonitored box.**

I filed a design for this earlier the same day. Two of its load-bearing claims were wrong, and both were wrong in
the same way — I concluded from a single probe instead of reading the thing itself.

### Mistake 1: "netdata is not usable, nothing listens on :19999"

That was a wrong-port probe. netdata is not just installed on TrueNAS 25.10, it is **running as the platform's own
reporting backend**:

```
$ pgrep -a netdata
73915 /usr/sbin/netdata -D
73920 /usr/sbin/netdata --special-spawn-server

$ ss -lnt | grep 6999
LISTEN 0  4096  127.0.0.1:6999  0.0.0.0:*

$ curl -s -o /dev/null -w '%{http_code}' 'http://127.0.0.1:6999/api/v1/allmetrics?format=prometheus'
200
```

So the shortcut I ruled out on a bad reason was actually available. The conclusion survived, but only after finding
reasons that hold up — from `/etc/netdata/netdata.conf`:

```
[global]
	bind socket to IP = 127.0.0.1:6999
[web]
	enabled = no
[plugin:proc]
	/proc/diskstats = no
	/proc/meminfo = no
	/proc/stat = no
```

Localhost-bound, and un-binding it means editing a **middleware-owned file** that gets rewritten on upgrade — which
breaks the code-only rule for this box. It is **v1.37.1** (2022). And the metric shape is disqualifying on its own:

```
netdata_net_net_kilobits_persec_average{chart="net.eno1",family="eno1",dimension="received"} 150751.95
```

Those are **pre-averaged** values under netdata's own naming. `rate()` over them is meaningless and no community
dashboard matches. That is a real reason to reject a source. "I curled the wrong port" is not, and I had shipped
the second one as if it were the first.

I also checked the native path before dismissing it — TrueNAS does have a supported reporting-exporter feature:

```
$ midclt call reporting.exporters.exporter_schemas | jq -r '.[].key'
GRAPHITE
```

One type. No Prometheus, and it would export netdata's bespoke metric set anyway.

### Mistake 2: hedging on whether node_exporter could run at all

The design said node_exporter would be "a TrueNAS app declared in `truenas-apps`, like garage". It cannot be —
there is no `node-exporter` in **any** train:

```
$ midclt call app.available | jq '[.[].name] | length'
430
# filtered for export/prometheus/node/metric/netdata/scrutiny/grafana:
stable    netdata      1.4.13
stable    prometheus   1.4.16
community glances      1.1.9
community grafana      1.4.17
community scrutiny     1.3.10
community beszel-hub   1.1.12
```

I noted that `app.create` accepts `custom_app: true` and then **left it as an open unknown** — "whether TrueNAS's
custom-app runner permits `network_mode: host` plus a read-only bind of `/`". The operator pushed back on exactly
that, correctly. It was answerable in about ninety seconds by reading the middleware that was sitting on the box:

```python
# middlewared/plugins/apps/custom_app_utils.py
    # Validate the compose configuration with docker compose
    if compose_yaml_string and not verrors:
        is_valid, error_msg = validate_compose_config(compose_yaml_string)

# middlewared/plugins/apps/compose_utils.py
def validate_compose_config(compose_yaml: str) -> tuple[bool, str]:
    ...
        cp = run(['docker', '--config', '/etc/docker', 'compose', '-f', tmp_file.name, 'config'], ...)
```

The **entire** validation is a `docker compose config` run. No allowlist, no denylist, no schema of permitted keys.
If plain docker compose accepts it, TrueNAS accepts it — so `network_mode: host`, `pid: host` and the rootfs bind
were never in question. The forums were no help here (one inconclusive thread about a Home Assistant install
failing on an unrelated lifecycle error); the source was decisive and was local.

And the container is not a preference — it is the only option:

```
$ findmnt -no SOURCE,FSTYPE,OPTIONS /
boot-pool/ROOT/25.10.6 zfs ro,nodev,relatime,xattr,noacl,casesensitive
```

The root filesystem is **read-only**. There is nowhere to install a binary or a unit file. (`tank/ix-apps` is on the
data pool, so apps do survive an OS upgrade — the boot pool is separate.)

### What the box actually offers

```
/proc/spl/kstat/zfs/  ->  arcstats, abdstats, zil, zfetchstats, tank, boot-pool
ARC                       25.1 GiB / 30.2 GiB c_max;  hits 526,889,641 : misses 11,322,871  = 97.9%
zil_commit_count          687,912
/proc/net/rpc/nfsd        present
zpool list -H             tank ONLINE 45% 1%
```

`zil` is the one worth calling out: it turns the one-off SLOG study into a standing signal instead of a
measurement someone has to remember to repeat.

### The cluster side, and the exclusion that broke the obvious design

ARC, ZIL, SMART and NFS server stats only exist on the box, so unlike `shelly-exporter` and `mikrotik-exporter`
(both of which run the exporter as a pod here and reach out), this needs an agent there and a bare scrape target
here. There is no `ScrapeConfig` CRD on this cluster — only `ServiceMonitor` — so the route is a **selectorless
Service plus a hand-written Endpoints object**, which is the same trick `kube-system/kubelet` and
`default/kubernetes` already use.

I shipped that, and it did not work. The Application went `Synced`/`Healthy` — and the Endpoints object did not
exist:

```
$ oc -n truenas-exporter get endpoints
No resources found in truenas-exporter namespace.

$ oc -n openshift-gitops get application truenas-exporter \
    -o jsonpath='{range .status.resources[*]}{.kind}/{.name} {.status}{"\n"}{end}'
Namespace/truenas-exporter Synced
Service/truenas-exporter Synced
ServiceMonitor/truenas-exporter Synced
```

Three resources where the chart renders four. The Endpoints object is not failing — it is **not there at all**:

```
$ oc -n openshift-gitops get cm argocd-cm -o jsonpath='{.data.resource\.exclusions}'
- apiGroups:
  - ""
  - discovery.k8s.io
  clusters:
  - '*'
  kinds:
  - Endpoints
  - EndpointSlice
```

OpenShift GitOps excludes **both** `Endpoints` and `EndpointSlice` cluster-wide. Excluded kinds are filtered out of
the manifest set before apply, so ArgoCD never touches them — and, because it does not track them either, the
Application reports perfect health while the thing it was supposed to create does not exist. That is the worst
failure shape in this whole repo: green everywhere, silent underneath. It is also the precise hazard I had written
a paragraph about in the chart README an hour earlier, arriving from a direction I had not checked.

Both escape hatches are excluded, so "use an EndpointSlice instead" is not an out, and there is no `ScrapeConfig`
CRD on this cluster. That leaves two real choices: relax the exclusion on the ArgoCD CR (a cluster-wide change to
an operator-owned object that is not in git, and it would make ArgoCD watch every Endpoints object in the cluster —
among the highest-churn resources there are), or give the Service something real to select. We took the second.

So the chart ships a **one-container socat forwarder**:

```
socat -d TCP-LISTEN:9100,fork,reuseaddr TCP:192.168.1.25:9100
```

socat rather than nginx because Prometheus speaks plain HTTP over TCP and needs nothing rewritten — an L4 forward
is the entire job, and socat needs no config file, no writable directory and no privileged port, which makes it
trivially compatible with OpenShift's `restricted-v2` arbitrary UID. An nginx image would need a ConfigMap plus
writable temp paths to do strictly less.

That rework then hit a second, smaller wall worth recording because it is the *same shape as a trap from earlier
the same day*. Copying `mikrotik-exporter`'s headless Service brought `clusterIP: None` along with it — and the
first cut of this chart had shipped the Service without the field, so one had already been allocated:

```
$ oc -n openshift-gitops get application truenas-exporter -o jsonpath='{.status.operationState.message}'
one or more objects failed to apply, reason: Service "truenas-exporter" is invalid:
spec.clusterIPs[0]: Invalid value: []string{"None"}: may not change once set (retried 5 times).
```

`spec.clusterIP` is immutable. This is structurally identical to the `strategy: RollingUpdate` → `Recreate` failure
on `shelly-exporter` hours earlier: an immutable (or SSA-undeletable) field blocking a change that was only ever
cosmetic, ArgoCD burning all five retries against it. And the resolution is the same one: a ServiceMonitor scrapes
POD endpoints and never touches the Service IP, so headless buys nothing here. **When an immutable field blocks a
cosmetic improvement, change the manifest, not the cluster** — deleting and recreating the Service to win
tidiness would be a manual mutation for zero functional gain.

One non-obvious decision inside the forwarder: the pod's probe is a **TCP check on socat's own listener, and
deliberately does not reach through to the NAS.** An HTTP probe against `/metrics` would mark the pod NotReady whenever the NAS is
down → pod drops out of the Service's endpoints → the Prometheus target **disappears**. A vanished target is far
less visible than a present one reporting `up == 0`. Keep the pod Ready whenever socat is alive and let `up` carry
the NAS's health.

The scrape targets `192.168.1.25`, the **frontnet** address — a pod cannot route to `192.168.10.0/24`, which is the
trap that broke the Velero BackupStorageLocation on 2026-08-28. The exporter is bound to that same address on the
NAS side so the two cannot drift apart.

`instance` is stamped `truenas` rather than the default `192.168.1.25:9100`, matching
`shelly_power_watts{instance="truenas"}` — so the box's power draw and its ZFS behaviour carry the same name and a
single dashboard can show both. That is the actual content of "single pane"; the rest is panels.

### What is done and what is not

grafana.com **1860** covers CPU, memory, load, filesystem, disk IO and network for free. ZFS pool
health/capacity/fragmentation, scrub recency, per-disk SMART, ARC hit ratio, `zil_commit` rate and NFS latency are
**not** in 1860 and are phase 2, alongside a textfile-collector cron for the things only a shell knows. The
collector directory is already created and already passed to node_exporter, so phase 2 is only "write files there".

One detail worth recording because I got it wrong first: the textfile-collector directory started life as an
`ansible.builtin.file` mkdir. The box's own convention, written into `group_vars` next to the garage paths, is the
opposite — *"Separate datasets (not subdirectories) so each gets its own recordsize, and so the app's host_path
mountpoints exist without anyone mkdir-ing."* `tank/s3`, `tank/s3/config`, `tank/s3/meta` and `tank/s3/data` are
all real datasets. So `monitoring` + `monitoring/textfile` are declared in `truenas_datasets` and converged by
`truenas-storage`, which runs first; the apps role creates nothing. Reading the conventions the repo already states
would have been faster than writing the task twice.

The playbook run is the operator's — `ansible/truenas/playbook.yml` has needed `--ask-vault-pass` since
2026-08-31. Until it runs the target reports DOWN, which is the right visible failure rather than a silent one.

### The lesson worth keeping

Both mistakes were the same mistake: **I probed once, got a result, and wrote the result up as a property of the
system.** Port 19999 was empty, so "netdata is not usable". The compose runner was undocumented, so "unknown
whether host networking works". In both cases the authoritative answer was on the box — a config file and a
hundred lines of middleware Python — and reading it took less time than writing the hedge did.

The Endpoints exclusion is the same lesson a third time, and the most expensive: I checked whether the *cluster*
supported the pattern (`ScrapeConfig` CRD absent, `serviceDiscoveryRole` unset → Endpoints role) and concluded the
design was sound, without checking whether **ArgoCD would carry it**. The tool between the manifest and the cluster
is part of the platform. And the thing that makes this one worth remembering is not the exclusion itself — it is
that a dropped resource produces a **green** Application. `Synced`/`Healthy` means "everything I am willing to look
at matches", not "everything you wrote exists". Counting the objects in `status.resources` against the objects in
`helm template` is a five-second check that would have caught it immediately.

### It works

The operator ran the playbook. The custom compose app deployed exactly as the middleware source said it would:

```
$ midclt call app.query | ...
  node-exporter RUNNING custom=True
  garage        RUNNING custom=False

$ ss -lnt | grep 9100
LISTEN 0  4096  192.168.1.25:9100  0.0.0.0:*

$ zfs list -H -o name -r tank/monitoring
tank/monitoring
tank/monitoring/textfile
```

`network_mode: host` and the read-only rootfs bind were accepted without comment — as expected once the validation
turned out to be a bare `docker compose config`. Note the listener: **frontnet only**, not `0.0.0.0`. The box also
holds `192.168.10.10` on the storage backnet and there is no reason to offer metrics on an interface nothing can
scrape them from.

The full path — apiserver → Service → socat → NAS — proves out through the readonly kubeconfig, no exec needed:

```
$ oc get --raw "/api/v1/namespaces/truenas-exporter/services/http:truenas-exporter:9100/proxy/metrics"
metric families: 683       total series: 3459
  node_zfs_arc_*      147
  node_zfs_zil_*       20
  node_nfsd_*          90
  node_filesystem_*   495
  node_hwmon_temp_*   112
  node_textfile_scrape_error 0
```

Worth doing the arithmetic rather than trusting the shape. Against the direct on-box reads taken about an hour
earlier:

| | direct read, earlier | via the cluster, now |
|---|---|---|
| `arc_hits` | 526,889,641 | 529,761,242 |
| `arc_misses` | 11,322,871 | 11,352,736 |
| `zil_commit_count` | 687,912 | 693,589 |

Monotonically increasing counters, not a cached snapshot. `zil_commit_count` moving by 5,677 in an hour is the
SLOG question turning into a standing signal instead of a study someone has to remember to repeat.

`node_textfile_scrape_error 0` is the small quiet win: the collector found its directory and read it without
complaint, which is the dataset-not-mkdir decision paying off before anything has even been written there.

**And the live scrape settles the scope of phase 2 better than my design notes did.** The zfs collector gives ARC,
ZIL and per-dataset IO counters (`node_zfs_zpool_dataset_nread`/`nwritten`) for free — but grepping the actual
output shows **no pool health, no capacity, no fragmentation, and no SMART whatsoever**. So the textfile cron is
not a nice-to-have refinement; it is the only route to the four things an operator actually looks at when a NAS is
unwell. Phase 2 is now specified by observation rather than by guess.

The readonly SA has no path to the UWM Prometheus API (`prometheuses/api` needs CREATE; the `federate` port
rejects the apiserver-proxy token), so the last mile — is Prometheus actually *ingesting* this — needed a
break-glass read:

```
$ oc -n openshift-user-workload-monitoring exec prometheus-user-workload-0 -c prometheus -- \
    wget -qO- 'http://localhost:9090/api/v1/query?query=up{job="truenas-exporter"}'
up = 1   instance=truenas  job=truenas-exporter  service=truenas-exporter
```

Two things to check beyond `up == 1`. First, that the labeldrop actually fired on real samples:

```
node_zfs_arc_size -> labels: [__name__, endpoint, instance, job, namespace, service]   value 25.0 GiB
```

No `pod`, no `container`. (`up` itself still carries them — synthetic scrape metrics are added *after*
`metric_relabel_configs`, so the labeldrop cannot reach them. That is expected, and harmless: nothing plots `up`
across a reschedule.) This is the fix that stops the series forking every time the forwarder moves node — the
failure `shelly-exporter` demonstrated earlier the same day, applied prophylactically here.

Second, and the actual point of the exercise:

```
$ count by (job) ({instance="truenas"})
  shelly-exporter    13
  truenas-exporter 3504
```

**Two jobs, one `instance`.** The Shelly plug's 13 power series and node_exporter's 3,504 system series describe
the same physical box under the same name, so one dashboard variable spans both and "how hard is the NAS working"
sits next to "what is it drawing" with no join hack. That is what a single pane actually means, and it cost one
`relabelings` stanza.

## Phase 2 — the textfile collector, and why not Graphite

With node_exporter live, the obvious next question was whether TrueNAS's own reporting exporter could supply the
rest instead of writing a collector. It offers exactly one type:

```
$ midclt call reporting.exporters.exporter_schemas | jq -r '.[].key'
GRAPHITE
```

No InfluxDB — TrueNAS dropped that when reporting moved to netdata. So the real question is whether netdata's
metric set, shipped over Graphite, covers pool health / capacity / fragmentation / scrub / SMART / snapshot age.
It does not, and the reasons are worth writing down because "TrueNAS already exports metrics, just use that" is a
reasonable-sounding shortcut:

```
$ curl -s 'http://127.0.0.1:6999/api/v1/allmetrics?format=prometheus' | grep -i pool
netdata_pool_usage_bytes_average{chart="truenas_pool.usage",family="pool.usage",dimension="available"} 454708050000
netdata_pool_usage_bytes_average{chart="truenas_pool.usage",family="pool.usage",dimension="used"}      7269391300
netdata_pool_usage_bytes_average{chart="truenas_pool.usage",family="pool.usage",dimension="total"}     461977400000
netdata_pool_usage_bytes_average{chart="truenas_pool.usage",family="pool.usage",dimension="available"} 8515349650000
...
```

**Both pools carry identical label sets.** boot-pool and tank are distinguishable only by magnitude — as Prometheus
series they collide outright. Disk temperature is worse in a different way:

```
netdata_Temperature_for__serial_lunid_K7GE897L_5000cca269c607f9_disk_Celsius_average{...} 39
netdata_Temperature_for__serial_lunid_BTWA64640719480FGN_55cd2e414d882542_disk_Celsius_average{...} 33.85
```

One **metric name** per disk, with the serial and lunid baked into the name. No `avg by (disk)`, no single alert
rule covering all seven drives, no dashboard that keeps working when a drive is replaced. And:

```
$ ... | grep -icE "scrub|fragment|snapshot"
0
```

Nothing at all for the three remaining metrics. So Graphite would mean standing up a `graphite_exporter` plus a
mapping config in the cluster, to deliver two of six metrics in a shape nothing can query. The textfile collector
writes all six correctly, through the scrape path that already exists.

### What the collector emits, and the two bugs its own test run found

A Python script on a 5-minute cron, writing `truenas_zpool_*`, `truenas_dataset_*`,
`truenas_snapshot_age_seconds`, `truenas_disk_*` and a set of staleness guards. It lives on the data pool because
the root filesystem is read-only.

I ran it on the box before shipping it, as `truenas_admin` rather than root. Two things fell out that I would not
have found by reading it:

**1. A completely broken SMART collector reported itself perfectly healthy.**

```
truenas_textfile_collector_errors 0
$ grep -c "^truenas_disk_" /tmp/tf-out/truenas.prom
0
```

Zero errors, zero disk metrics. Run as non-root, `smartctl` prints `Permission denied` **to stdout** and exits
non-zero — so the helper that treats "non-zero exit AND no stdout" as failure saw output and counted nothing, and
the JSON parse then failed inside a `continue`. This is the same shape as the garage bucket that had a key and no
permission between them: everything converges, nothing works. The fix is to export the comparison rather than a
boolean:

```
truenas_disk_smart_scanned 7
truenas_disk_smart_read_ok 0
```

`read_ok < scanned` is now an alert. Under root it should read 7/7.

**2. boot-pool's OS snapshots would have made a "stale snapshot" alert useless.** The first version exported every
dataset, including `boot-pool/ROOT/25.10.5/{audit,conf,etc,...}` and their TrueNAS upgrade snapshots — which are
legitimately 43 days old. Any sensible "newest snapshot is too old" rule would have fired permanently on datasets
that are supposed to look exactly like that, and the alert would have been muted within a week. `boot-pool` is now
excluded wholesale from dataset and snapshot collection; its capacity still reaches Prometheus via
`truenas_zpool_*`, which is the only boot-pool fact worth acting on.

One design note that is easy to get wrong: **the write must be atomic.** node_exporter reads whatever is in the
directory at scrape time, and a half-written file does not just lose one metric — it sets
`node_textfile_scrape_error 1` and discards the *entire* scrape's textfile metrics. So the collector writes to a
temp file that deliberately does **not** end in `.prom` (the collector only globs `*.prom`) and `os.replace()`s it
into place.

### The thing the monitoring found before it was even deployed

```
$ midclt call pool.query | jq '.[] | {name, scan}'
tank  scan: {"function": null, "state": null, "start_time": null, "end_time": null, "errors": null, ...}
```

**`tank` has never been scrubbed.** Every scan field is null, 11 days after the pool was created on 2026-08-28.

The scrub task itself is correct — 1st of the month at 03:00, exactly as declared. What happened is its own
threshold: `truenas_scrub_threshold: 35` skips a scheduled scrub if the pool was scrubbed more recently than 35
days, and on 09-01 the pool was 4 days old. The next run, 10-01, falls at 34 days — still inside the threshold. So
the first parity verification on this pool may not happen until **November**, roughly two months after 3.5 TiB of
media plus Loki's chunks and Velero's backups landed on it, across six wear-matched drives with ~43,500 power-on
hours each.

Nothing was broken. The task ran, decided correctly by its own rules, and left the pool unverified — and there was
no signal anywhere that would have told anyone. That is precisely the class of thing this whole exercise exists to
surface, and it turned up before the collector was even deployed. `TrueNASPoolNeverScrubbed` now covers it.

### The install step failed, and `become` was the wrong instinct

First playbook run after shipping phase 2:

```
TASK [truenas-tasks : Install the node_exporter textfile collector] ***
[ERROR]: Task failed: Module failed: Destination /mnt/tank/monitoring not writable
```

`/mnt/tank/monitoring` is `root:root 0755`; the playbook connects as `truenas_admin`. The reflex fix is
`become: true`, and this repo had already written down why that is wrong — in `inventory.yml`, months ago:

> NO become. [...] `sudo` on this box REQUIRES A PASSWORD (`sudo -n true` -> "a password is required"), so a
> `become: true` role would hang on the prompt or need the become password in the vault. **Do not "fix" a
> permission error by adding become** -- if a midclt method is refused, the account's ROLE is what to look at.

So the question became: what writes a file as root without sudo? The middleware runs as root and exposes
`filesystem.put`. It is not usable from the CLI:

```
$ midclt call --job filesystem.put /mnt/tank/monitoring/.puttest '{"mode": 493}' < /tmp/puttest.txt
ValueError: Pipe 'input' is not open

$ midclt call --help
usage: midclt call [-h] [-q] [-j] [-jp {progressbar,description}] method [method ...]
```

`filesystem.put` receives its content over the WebSocket upload channel, and `midclt call` has no flag to open one.
Worth recording, because "midclt can do anything the UI can" is the working assumption everywhere else in this
topic and this is the first place it does not hold.

That leaves ownership as the mechanism, which is what the garage role already does for its host_paths. Rather than
loosening the two existing datasets, the script gets **its own dataset** with declared ownership:

```yaml
  - name: monitoring/bin
    owner_uid: 950
    owner_gid: 950
```

`monitoring` and `monitoring/textfile` stay `root:root`; the cron job still runs as root and still writes its
`.prom` files into the root-owned directory. And this is not a privilege boundary being crossed — `truenas_admin`
is a member of `builtin_administrators` (gid 544), which is precisely what authorises the middleware socket. That
account can already do anything `midclt` can do, which is anything root can do. A directory it may write grants it
nothing it did not already have; pretending otherwise would be security theatre with a real cost in complexity.

The declarative bit is the part worth keeping: no new mechanism, no shell step, no chown task in the tasks role —
one entry in `truenas_datasets`, converged by the storage role that already runs first.

### First render, three bugs — and only one of them was where I looked

The playbook landed (`ok=59 changed=5 failed=0`) and the dashboard came up. Three problems, worth separating
because they failed in quite different ways.

**1. Every `truenas_*` panel said "No data".** Not a bug — the textfile collector had only just been installed and
its 5-minute cron had not fired. The `node_*` panels (ARC, ZIL, NFS) had data throughout, which is exactly the
split you would expect.

**2. The power stat showed three values, all labelled `truenas`:** 72.5 W, 70.6 W, 70 W. A direct query said
otherwise:

```
$ shelly_power_watts{instance="truenas"}
  86 W  labels: {endpoint, instance=truenas, job=shelly-exporter, namespace, service}
```

One series *now*. But the panel window is 24 hours, and the `pod`/`container` labeldrop only landed on
shelly-exporter earlier the same day — so the window still spans the fork. `avg by (instance)` merges them, the
same fix `shelly-power.json` already needed. I had fixed that dashboard and then written the identical bug into a
new one hours later, because I copied the *metric* forward without the *lesson*.

**3. The interface panel was rendering the wrong machine.** The legend showed `ceph-shim rx`, `ovs-system rx`,
`genev_sys_6081 rx`, `enp0s31f6 rx` — OKD node interfaces, on a TrueNAS dashboard. My first instinct was that the
query needed a job filter, so I checked:

```
$ count by (job) (node_network_receive_bytes_total)
  job=truenas-exporter    series=9
```

Only TrueNAS. The diagnosis appeared wrong — and the reason it appeared wrong is that I had queried
`prometheus-user-workload-0` directly, while **Grafana does not**:

```
$ oc -n grafana get grafanadatasource -o jsonpath='...'
prometheus -> https://thanos-querier.openshift-monitoring.svc:9091
```

Thanos merges platform metrics with user-workload metrics. UWM alone sees only `job="truenas-exporter"`; through
Thanos, the three OKD nodes' own node_exporter is equally in scope. So the panel was correct about what it asked
for and wrong about what it meant, and **the verification path I trusted could not see the bug at all.**

That last part is the generalisable bit, and it is not specific to this dashboard: any panel in this repo that uses
a bare `node_*`, `container_*` or other platform-shared metric name is silently cluster-wide. Every `node_*` query
in this dashboard is now scoped `{instance="truenas"}`.

Three bugs, and the one I would have caught by reading was the one I introduced by copying. The one that needed
real investigation was invisible from the tool I had been using to verify all afternoon.

### Reading the result — and a panel that confused its own author's intent

Once the collector's cron fired, the whole point of the exercise showed up in one query:

```
SERIAL             MODEL                SMART  TEMP  HOURS   REALLOC  PENDING  UNCORR
BTWA64640719480FGN INTEL SSDSC2BB480G6  PASS   34    49143   0        0        -
K4KSH3VL           HUS726040ALA610      PASS   40    44081   0        0        0
K4KTDL9L           HUS726040ALA610      PASS   38    44048   0        0        0
K7GE89HL           HUS726040ALA610      PASS   39    43697   0        0        0
K7GE897L           HUS726040ALA610      PASS   40    43697   0        0        0
K7GEX0MR           HUS726040ALA610      PASS   39    43696   0        0        0
K7GEWZLR           HUS726040ALA610      PASS   38    43696   0        0        0
```

Seven drives between 43,696 and 49,143 power-on hours — five to five-and-a-half years of continuous service —
with **zero** reallocated, pending and uncorrectable sectors across the whole set. For a cohort of second-hand
datacenter pulls that is a genuinely good hand, and until today none of it was visible anywhere.

The operator's question on seeing the first render was "how do I read SMART?", which was fair: the panel labelled
**SMART readable 7 / 7** is a *collection-health* meta-metric — how many disks the collector could read — and it
sat in the top row looking like it was the SMART data. It has been renamed **SMART collection** and now says so,
and the Disks row gained a real per-disk table.

Worth writing the interpretation down, because the intuitive reading of these attributes is wrong on used drives:

* **SMART** is the drive's own overall self-assessment. `FAIL` means it is predicting its own failure — act now.
* **Reallocated (attr 5)** — sectors already remapped to spares. Damage that has been *contained*.
* **Pending (197)** — sectors that failed a read and are waiting to be remapped. **This is the more urgent of the
  two**: it is data currently at risk, not damage already dealt with. The intuitive ranking is backwards.
* **Uncorrectable (198)** — sectors that could not be recovered at all.

And the rule that matters for this box specifically: **a non-zero count is not automatically alarming here.** These
drives arrived with five years of history. A count that *moves* is the signal, which is why the alert is
`delta(...[24h]) > 0` rather than `> 0`. A threshold alert on absolute count would either fire forever or be set so
high it never fires — the classic way a drive-health alert gets muted and stops meaning anything.

The table is keyed by **serial**, never `/dev/sdX`. That is the same hazard that produced a false
`CephNodeDiskspaceWarning` on the OKD nodes the same day, when pulling a drive moved every node's boot disk from
`sdb` to `sda` and started a brand-new `node_filesystem_*` series that a 48-hour `predict_linear` then extrapolated
into nonsense.

### First scrub, and an autotrim that does nothing

The operator started a manual scrub rather than waiting for the threshold to let one through. It shows up in the
new metrics immediately, which is the first end-to-end proof that the scrub path works:

```
$ zpool status tank | grep -A2 scan:
  scan: scrub in progress since Tue Sep  8 16:46:21 2026
	9.60T / 10.0T scanned at 10.9G/s, 545G / 10.0T issued at 621M/s
	0B repaired, 5.33% done, 04:26:14 to go

$ midclt call pool.query | ...
tank {"function": "SCRUB", "state": "SCANNING", "percentage": 5.42, "errors": 0, "end_time": null}

$ grep scrub /mnt/tank/monitoring/textfile/truenas.prom
truenas_zpool_scrub_ever{pool="tank"} 0
truenas_zpool_scrub_errors{pool="tank"} 0
truenas_zpool_scrub_in_progress{pool="tank"} 1
```

`state: "SCANNING"` was a guess when I wrote the collector; a live scrub confirms it. The `percentage` field was
being thrown away, so the collector now exports `truenas_zpool_scrub_percent_complete` too and the dashboard has a
progress gauge. Note `scrub_ever` is still 0 and correctly so — it keys off `end_time`, and nothing has *completed*
yet.

Autotrim was enabled on `tank` at the same time. Two things about that.

**It does nothing on this pool.**

```
$ zpool status -t tank | grep -i trim
	    41e7a725-...  ONLINE  0 0 0  (trim unsupported)
	    b559dfb7-...  ONLINE  0 0 0  (trim unsupported)
	    ...
$ for d in /sys/block/sd*; do echo "$(basename $d) rota=$(cat $d/queue/rotational) $(cat $d/device/model)"; done
sda rota=1 HUS726040ALA610      ... sdf rota=1 HUS726040ALA610
sdg rota=0 INTEL SSDSC2BB480G6
```

All six `tank` members are spinning disks; TRIM is an SSD/NVMe operation. Harmless, but not a performance change,
and worth saying plainly so nobody later cites it as one. The single SSD is `boot-pool`, which is the only place
autotrim could act — and `pool.query` does not return `boot-pool` at all (the middleware manages data pools only),
so `pool.update` has no id to address it by. Managing it would mean dropping to `zpool set` over SSH, outside how
this topic works, for a pool that holds a mostly-static OS.

**It was set outside Ansible, on a box whose whole premise is code-only.** Nothing reverts it, which is exactly what
makes this the dangerous kind of drift: the setting works, nobody notices it is undeclared, and it disappears on the
next rebuild with no run ever reporting a difference. It is now in `truenas_pool_properties` and reconciled by the
storage role, and `truenas_zpool_autotrim` is exported so the live value is visible rather than merely present.

### CPU, load and RAM — and the ZFS memory trap

These were never missing; node_exporter collects them and grafana.com 1860 renders them in depth. They were just
not on the *single pane*, which now has a System row. One panel needed a warning written into it:

```
node_memory_MemTotal_bytes      33.56 GB
node_memory_MemAvailable_bytes   8.12 GB
node_zfs_arc_size               25.13 GB
```

8 GiB "available" out of 33 GiB reads like a box about to start swapping. It is not. **ZFS ARC is not Linux page
cache** — it is allocated memory that the kernel does not count in `MemAvailable`, even though ARC gives it back
under pressure. On any ZFS system the honest figure is `MemTotal - MemAvailable - ARC`, and the panel plots that
explicitly as `used (excl. ARC)`. Low available memory with a large ARC is ZFS working exactly as designed, and it
is the single most common way a ZFS box gets misdiagnosed as short of RAM.

### Reclaiming 1.15 TiB, and a second run-in with "no become"

With the recordsize question answered and its six rows safely in the results TSV, the benchmark corpus was no
longer worth 1.15 TiB. Deleting it took three steps and the middle one was not obvious.

The Kubernetes side was clean: delete the two PVCs, then the PVs. Both were `Retain`, which matters twice — it
means CSI never calls `DeleteVolume` (so none of the stuck-provisioner hazard from the RBD notes applies), and it
means **nothing was actually reclaimed** by either delete. The data sat untouched on the NAS with no cluster object
referencing it. Removing the PV objects is still worth doing rather than leaving them `Released`, because
`oc get pv | grep -E "Released|Failed"` is step one of the CSI-mount pre-flight in CLAUDE.md and two permanent
entries there is a standing false alarm for every future session.

Then `rm -rf` on the box failed, ~180 times:

```
rm: cannot remove '/mnt/tank/bench/pvc-9235d31c-.../nfs-truenas-bench/c0/rand-read-4k.0.0': Permission denied
```

The corpus was written by cluster pods through NFS with `maproot=root`, so every file is root-owned, and this
playbook's account has no `become` by design. Same wall as the collector install earlier the same day, and the same
question: what acts as root here? `midclt` again — except **there is no unlink method** in the `filesystem`
namespace at all (`chown`, `mkdir`, `put`, `setperm`, `stat`, `listdir`, `getacl`, `setacl`, `statfs`, `get`).

So the pattern is to borrow ownership rather than borrow privilege:

```
$ midclt call --job filesystem.chown \
    '{"path": "/mnt/tank/bench/pvc-9235d31c-...", "uid": 950, "gid": 950,
      "options": {"recursive": true, "traverse": false}}'
$ rm -rf /mnt/tank/bench/pvc-9235d31c-...
```

`filesystem.chown` runs as root through the middleware and takes `recursive`. 182 inodes, so it is instant.
One catch that cost a second pass: chowning the *contents* lets you empty the directory but not unlink the
directory itself, because that entry lives in the dataset root, which is still `root:root`. The dataset root needs
the same treatment, and should be chowned back afterwards so the declared state is unchanged:

```
tank/bench    767G -> 192K
tank/bench16  387G -> 192K
tank          45% -> 38%,  free 11.8T -> 13.5T
```

Note the pool freed **1.7 TiB** for 1.15 TiB of logical data — RAIDZ2 parity is in the raw figure and not in
`zfs used`. Worth knowing before sizing anything from one number or the other.

`traverse: false` on the chown is deliberate: it stops the recursion crossing a dataset boundary, so a stray path
cannot take the operation somewhere it was not aimed.

The harness survives: both datasets, both NFS exports, both StorageClasses and the 1M/16K recordsize settings stay
declared, so the next grid provisions a fresh PVC and re-lays. The cost of the reclaim is precisely that layout
pass, which is the trade the operator chose knowingly.

### The custom-app update path, proven end to end within the hour

The operator's question — "garage gets an update button, how do I deal with the custom one?" — turned out to expose
a real defect in what I had shipped, not just a documentation gap.

TrueNAS will never offer that button for a custom app:

```
$ midclt call app.query | ...
node-exporter  custom_app: True | upgrade_available: False | version: 1.0.0
               images: ['quay.io/prometheus/node-exporter:v1.9.1']
$ midclt call app.outdated_docker_images node-exporter
[]
```

`upgrade_available` is false *permanently* — there is no catalog entry to compare against — and `version` is a
synthetic `1.0.0` that never moves. `app.outdated_docker_images` only detects a **mutable** tag (`:latest`) whose
digest changed upstream; against a pinned tag it returns `[]` forever. So nothing on the box will ever tell you the
image is old.

Worse, my role was **create-only** (`when: app_name not in truenas_app_names`), which meant bumping the tag in
group_vars would have changed nothing on the box while the play still reported converged. That is the third
instance in this repo of the same shape — the auto-created scrub task, the un-applied dataset quota, and now this.
The fix is a reconcile task comparing the declared image against `app.query`'s `active_workloads.images`, plus a
`set_fact` so the compose payload exists once rather than twice.

The other half is Renovate. It had no visibility into an image tag living in an Ansible vars file, so
`renovate.json` gained a `customManagers` entry (`fileMatch` on `group_vars/all.yml`, `datasourceTemplate: docker`
— worth checking the schema for that field name, `managerFilePatterns` is *not* valid inside customManagers).

It worked faster than expected. The PR appeared within minutes, with a base SHA equal to the commit that added the
manager:

```
#175  chore(deps): update quay.io/prometheus/node-exporter docker tag to v1.9.1 -> v1.12.1
      base: aaba476   (the customManagers commit itself)
      1 file changed: ansible/truenas/group_vars/all.yml, +1 -1
```

Merge, `ansible-playbook`, and:

```
$ midclt call app.query | ...
   ['quay.io/prometheus/node-exporter:v1.12.1'] state=RUNNING
$ curl -s http://192.168.1.25:9100/metrics | grep node_exporter_build_info
node_exporter_build_info{...,version="1.12.1"} 1
$ up{job="truenas-exporter"}   1
$ truenas_textfile_collector_errors   0
```

`build_info` rather than the tag, deliberately — a tag proves what was requested, `build_info` proves what is
actually running.

**One prediction of mine did not come true, which is worth recording as much as the ones that do.** I flagged
v1.12.0's `[ENHANCEMENT] hwmon: disambiguate colliding chip labels` as a likely series-fork on
`node_hwmon_temp_celsius`. It changed nothing here:

```
chip=0000:00:01_1_0000:02:00_0   chip=platform_coretemp_0
chip=target0:0:0_0:0:0:0 ... chip=target4:0:0_4:0:0:0
```

Identical before and after. Reading the changelog line more carefully, it disambiguates chip labels that *collide*
— and ours are already distinct. A correct caution, an incorrect application of it.

So the net position is arguably better than the catalog app's button: a reviewed PR, then one playbook run, with
the version verifiable from the binary rather than from the tag that was asked for.

### Two graphs disagreeing, and neither being wrong

The operator put TrueNAS's own interface graph next to the Grafana panel and they did not match:

```
TrueNAS (netdata):   Sent  Max 314 Mb/s   Mean 47.2 Mb/s
Grafana panel:       peak ~130 Mb/s at 17:01:30
```

A 2.4x gap on the peak invites the conclusion that one of them is broken. Neither is. Measuring the same hour
through different rate windows:

```
rate[1m]  peak 161.8 Mb/s        irate  peak 161.8 Mb/s
rate[2m]  peak 152.0 Mb/s
rate[5m]  peak 130.3 Mb/s   <- what the panel showed
rate[15m] peak  96.9 Mb/s
mean (any window)  46.6 Mb/s     vs TrueNAS's 47.2
```

**The means agree to within rounding.** That is the check that settles it: both are integrating the same bytes.
They differ only on the peak, and the peak difference is pure sampling resolution — netdata's `update_every` is
**2 seconds**, our ServiceMonitor scrapes every **30**. A two-second burst cannot survive a thirty-second sample,
which is why even `irate()` — the last two points, the most responsive form available — stops at 161.8.

There is no fix for that short of scraping at netdata's resolution, and it is not worth doing: the panel exists to
show sustained load, and TrueNAS's UI is right there for burst peaks. The panel now says so.

One thing *was* wrong though, and the comparison surfaced it: `[5m]` on a 30-second scrape is over-smoothed. The
convention is a rate window of at least 4x the scrape interval, making `[2m]` the floor. Moving to it recovers
130 -> 152 Mb/s for nothing, and still averages 4 samples.

### "Proper versioning" that cannot come from where it is being asked for

The Application Info panel reads:

```
Name: node-exporter    App Version: custom    Version: 1.0.0    Source: N/A
```

That cannot be improved, and the source says so unambiguously:

```python
# catalog_reader/custom_app.py
APP_VERSION = 'custom'
VERSION = '1.0.0'

def get_version_details() -> dict:
    """
    This is basically a stub which will be used in middleware to get version details of custom app
    """
```

Hardcoded module constants behind a function whose own docstring calls it a stub. `app.create` *does* accept a
`version` field — but the custom path calls `get_version_details()` and never consults it; `version` is for
`catalog_app` installs. Every custom app on every TrueNAS shows `custom / 1.0.0`, forever. Editing the module is not
an option either: the root filesystem is read-only, and an upgrade would revert it regardless.

So the honest answer is that the version has to live where it is actually true, and there are two places:

1. **`node_exporter_build_info{version="1.12.1"}`** — now its own stat panel on the dashboard. This reports the
   **running binary**, which is strictly better than any of the alternatives: the image tag says what was
   *requested*, and the Application Info panel says nothing at all.
2. **OCI labels on the compose service** (`org.opencontainers.image.version` etc.), so `docker inspect` on the box
   is self-describing even without Prometheus.

Worth noting the general shape, because it recurs: when a UI cannot express something, the reflex is to make the UI
lie less. The better move is usually to find the place where the fact is already true and surface it there.

### 2026-09-09 — the scrub gauge that lies when idle

Spotted from the dashboard rather than from an alert. The "Scrub progress" gauge read **96.2%**, which
I read as a scrub running and nearly finished. The TrueNAS UI disagreed:

```
Last Scan:          Finished Scrub on 2026-09-08 20:36:48
Last Scan Errors:   0
Last Scan Duration: 3 hours 50 minutes 27 seconds
```

The scrub had been done for ~22 h. The `Days since scrub` panel on the same dashboard said `0.902 day`
and was correct all along — two panels disagreeing, and I believed the wrong one.

Cause, from the middleware directly:

```
$ midclt call pool.query | ...
tank state=FINISHED pct=96.2175965309143 errors=0 fn=SCRUB
```

**`pool.query` keeps returning the last `percentage` after the scrub ends.** The collector emitted
`zpool_scrub_percent_complete` whenever `percentage` was non-null, gated on nothing, so the gauge parked
at the final value indefinitely. It had `zpool_scrub_in_progress` right there and did not use it.

Two things worth carrying forward:

**A finished ZFS scrub does not report 100%.** It landed at 96.22. ZFS counts blocks examined against an
*estimated* total, and the estimate runs high, so a clean completion lands a few percent short. Anyone
treating "<100%" as "incomplete" will be wrong every time.

**A metric that is only meaningful in one state must not be published in the others.** The fix is to emit
progress only while `state == SCANNING`, so the series is simply absent when idle and the gauge shows
`idle` rather than a stale number. "Did the scrub pass" is answered by `zpool_scrub_age_seconds` and
`zpool_scrub_errors`, which were always correct.

Needs an `ansible/truenas` playbook run to land the collector change; the dashboard half ships via ArgoCD.

**Landed 2026-09-11** on the first playbook run after the fix: the textfile now carries
`truenas_zpool_scrub_in_progress{pool="tank"} 0` and no `scrub_percent_complete` series at all,
where the same file read `96.22` an hour earlier.

---

## 2026-09-09 — replacing Synology Drive Client: why Syncthing, and why not Nextcloud

The Synology Drive Client was still running on the MacBook, two-way syncing
`/Users/vadzimdziadziulia-laptop/Projects` against `nas.homelab.sudops.pl`. It
is one of the last real client dependencies on the DS418, and the job it does
is narrow: keep `~/Projects` identical between the Mac mini and the MacBook Air.

### Grepping first, which changed the shape of the answer

Before proposing anything I searched the repo, per the standing rule. Three
things came back that mattered:

- `tank/personal` and `tank/work` are already declared, 128K recordsize, and
  the README lists the *human* SMB shares as the known-open half of
  `truenas-smb`.
- Time Machine SMB targets are already managed for both Macs. So **backup was
  never the thing Drive Client provided** — that was already covered.
- `truenas-apps` already deploys custom compose apps (`app.create` with
  `custom_app: true`), which is how garage and node_exporter run.
  **CORRECTION 2026-09-11: wrong about garage.** garage is a *catalog* app
  (`catalog_app: garage`); only node_exporter is custom, and its block in
  `group_vars` states why in its first line — no TrueNAS train ships it.
  Syncthing *is* in the stable train. I copied the custom-app shape without
  checking the catalog, and that unchecked assumption produced two of the three
  defects the first playbook run found (see 2026-09-11).

The second point is the one that reframed it. If backup is covered, what is
actually needed is multi-device availability, and that is a different problem
with a different right answer.

### The one-way door I nearly walked through

The obvious place to put a `~/Projects` mirror is `tank/work`. That would have
been a mistake twice over.

`tank/work` is earmarked as a human SMB share, and the NAS's Syncthing folder
has to be **receive-only** — which means Syncthing reverts anything written
into it on its next scan. Someone saving a file into that share over SMB would
watch it disappear with no error. Two writers, one directory tree.

And `tank/work` carries this in `group_vars`:

```
# THE DEADLINE IS NOT A DATE, IT IS THE FIRST BYTE WRITTEN.
```

`casesensitivity` is fixed by ZFS at create time. `tank/work` is still empty
and still undecided, so putting the sync there would have forced that decision
by accident, in a commit that was ostensibly about something else. A separate
`tank/sync` dataset avoids both problems and leaves the `work` decision open.

For `tank/sync` itself the property *is* decidable, and that is worth writing
down because it is the reverse of the usual reasoning: nothing will ever mount
it over SMB, so the only writer is Syncthing on the Linux side receiving from
two case-**insensitive** APFS volumes. A pair of names differing only by case
cannot arrive. `SENSITIVE` therefore has nothing to collide, and it stores the
names it was given rather than normalising them.

### Nextcloud, evaluated properly

My first pass dismissed Nextcloud in half a sentence as "heavier", which it
deserved better than. The honest comparison:

The topologies differ — Syncthing is a peer mesh with no server of record,
Nextcloud is client-server where the server *is* the truth — but that is not
the problem. The property we wanted (the NAS never originates a change) is
satisfied either way, since Nextcloud forbids writing into its data directory
outside the app anyway.

**The payload is the problem.** `~/Projects` is git working trees: tens of
thousands of small files under `.git/objects`. Nextcloud's desktop client does
per-file HTTP operations against the server; Syncthing runs a block-exchange
protocol over one persistent connection. That is an architectural difference,
not a tuning gap, and a small-file corpus is exactly where it shows — the same
metadata-bound shape the storage benchmark work already measured at 4.61
ms/file. Nextcloud's server-side per-file versioning would also fire on every
`.git/index` rewrite, duplicating what the ZFS snapshots do; you would turn it
off, having installed a database to get it.

The costs are concrete in *this* repo: PostgreSQL, Redis and PHP-FPM as a
second stateful service with its own backup and its own stepwise major
upgrades, plus TLS — which means `truenas-cert-sync`, an item the README
explicitly parks behind the cert-alerting work. Nextcloud pulls a deferred
item onto the critical path.

And two of its three big draws already have owners here: immich has the photos
(`tank/personal` literally says so), and the code is on GitHub. What is
genuinely uncovered is share links and phone access — neither of which
Syncthing does, and neither of which was being asked for. Recorded as the
condition under which the decision should be revisited rather than as a
rejection.

### What the NAS is actually for

Worth being clear, because it is not what the framing suggests: **the two Macs
peer directly. The NAS is not load-bearing for the sync.** It earns its place
as the always-on third node, and — the real reason — as the snapshot host.

Two-way sync propagates a deletion to every peer within seconds. Drive Client
had a recycle bin; the replacement is a ZFS periodic snapshot task on
`tank/sync`, every 2 h kept 30 days. That is denser than anything else on this
pool, deliberately: everywhere else a snapshot sits under data that changes on
purpose, and here it sits under a daemon reacting to two laptops.

The quota is the same class of reasoning. 200 GiB on a dataset whose contents
are written by a daemon reacting to two laptops, where a mis-scoped folder on
either Mac — a home directory instead of `~/Projects` — writes at line rate.

### The seam

Syncthing's folder definition and device pairings are **not** converged. It
rewrites `config.xml` at runtime, so a templated file would fight the
container. They are recorded as documented state in the README instead, with
the device-ID table left to fill in.

Phase 2 could converge them over Syncthing's own REST API with
`ansible.builtin.uri`. That is legitimate here despite this topic deliberately
avoiding `uri` for TrueNAS itself — that avoidance was specifically about
TrueNAS's REST API being removed in 26, and Syncthing's is stable. It needs an
API key in the vault.

### Two things that would have bitten on the first run

**Migration order.** If the two Macs' trees are not already identical when
Syncthing pairs them, the result is the *union* of both plus a scattering of
`.sync-conflict-*` files. Drive Client has to finish and be removed first.

**The ignore list has to be synced, not configured.** `.stignore` is not itself
synced by Syncthing, so three hand-maintained copies would drift silently. The
idiom is a one-line `.stignore` containing `#include .stignore-shared`, with
the real list in the included file — which *is* synced. Committed as
`ansible/truenas/files/projects-stignore-shared` (renamed `sync-stignore-shared`
on 2026-09-14, when it started serving two folders — see below).

`.git` stays out of that ignore list on purpose. Ignoring it would leave the
peers sharing a working tree with no branch and no history, and would make the
NAS copy useless as a restore source. The cost is a behavioural rule no setting
substitutes for: don't have the same repo open and being written on both Macs
at once.

### The tag, which I got wrong

I pinned `syncthing/syncthing:2.0.0` while the Docker Hub lookup was blocked,
and flagged it as a guess rather than pretending otherwise. It was wrong — the
current release is **2.1.5**:

```
$ curl -s "https://hub.docker.com/v2/repositories/syncthing/syncthing/tags?page_size=10&ordering=last_updated" | jq -r '.results[].name'
2.1.5
2.1
2
latest
edge
2.1.4
```

Worth noting what the registry also shows: syncthing publishes moving tags
(`2`, `2.1`, `latest`, `edge`). Those are the one case
`app.outdated_docker_images` can actually detect, since it compares digests on
a mutable tag — but they also let the box change under a run nobody asked for.
This repo pins exact tags everywhere and lets Renovate propose the moves, and
that trade holds here.

Nothing is on the box yet; this needs an operator playbook run.

---

## 2026-09-09 — certificates for TrueNAS and its apps: the August plan does not survive contact

Revisited after the Syncthing work added a third HTTP endpoint to the box. The
short version: the delivery mechanism this draft recorded in August is weaker
than it looked, and the half of the problem worth solving is not the half that
looks like the problem.

### What August already settled, and still holds

`*.homelab.sudops.pl` covers `truenas.homelab.sudops.pl` with zero cert-manager
work — verified live at the time, `notAfter Oct 21 2026`. DNS is one line in
`ansible/technitium/group_vars/all.yml`; `homelab_records` currently has `nas`
and `dns` and no `truenas`. None of that has changed.

### What has changed

That section left one thing open:

> **Open:** which API generation 25.10 Goldeye exposes — SCALE has been moving
> from REST v2.0 to a JSON-RPC websocket API, so `certificate.create` +
> `system.general.update{ui_certificate}` is the right *shape* but not yet the
> right transport.

Current repo state answers it, and answers it against the plan. `ansible/truenas`
exists in its present form *because* `ansible.builtin.uri` cannot speak
JSON-RPC-over-websocket and REST is removed in TrueNAS 26. A cluster CronJob
porting `synology-cert-sync` hits the identical wall, and every exit is bad:

- **Deprecated REST** — works on 25.10, gone in 26. A scheduled rewrite, which
  is the exact thing rejected when this topic chose `midclt` over `uri`.
- **SSH + midclt from a pod** — puts an SSH private key in the cluster and makes
  the cluster an administrator of the NAS. The dependency direction this repo
  keeps deliberately pointed the other way.
- **A websocket client in the pod** — more machinery than the Synology chart,
  and that chart's embedded interpreter inside a quoted shell string is already
  this repo's documented cause of a month-long silent failure.

So "needs porting not designing" was true of the *shape* and false of the
*mechanism*. Worth writing down as its own lesson: an open question parked in a
design note can be answered later by unrelated work, and nobody re-reads the
note to notice.

### The half that matters is not the half that looks like it

Checked rather than assumed:

```
$ oc get backupstoragelocation -A -o jsonpath=…
openshift-adp/truenas-garage    aws  http://192.168.1.25:30188

$ oc -n openshift-logging get secret loki-storage -o jsonpath='{.data.endpoint}' | base64 -d
http://192.168.1.25:30188
```

| endpoint | what TLS protects | cost |
|---|---|---|
| TrueNAS UI `:443` | a browser warning | one `ui_certificate` call |
| **garage `:30188`** | **Velero backups + Loki chunks** | garage does not terminate TLS; needs a proxy, and `:443` belongs to the UI |
| syncthing GUI `:8384` | a browser warning | drop `https-cert.pem` into the config dataset |
| node_exporter `:9100` | metrics on the LAN | not worth it |

**Velero backups contain Kubernetes Secrets, and they cross the LAN in
plaintext today.** That is the only part of this with a real consequence, and
the TrueNAS UI certificate — the obvious reading of "a cert for TrueNAS" — does
nothing about it. The cheap half is cosmetic and the valuable half is the hard
one. Both consumers also address the box by IP, which no wildcard can cover.

### Fronting garage with a cluster Route — considered, rejected

Tempting: an Endpoints/Service pointing at `192.168.1.25:30188`, a Route with
the existing wildcard, TLS terminated at the router, zero cert delivery to the
NAS.

Rejected. **You cannot restore a dead cluster through the dead cluster's own
ingress.** The backups exist for the case where the cluster is broken, so
putting the cluster on their access path defeats them. Same principle that
keeps DNS in `ansible/` rather than in `components/`.

### Native ACME on TrueNAS — the option August did not consider

TrueNAS SCALE has had built-in ACME with DNS authenticators. If 25.10 still
does, the box renews its own certificate and **there is no delivery path to
break** — which retires the exact failure class that hid for a month on the
Synology: a no-op path running daily, a replacement path running quarterly, and
the quarterly one broken.

The costs are real though. A second ACME client and a second Cloudflare token,
this one in the Ansible vault. A second Let's Encrypt certificate for a name the
existing wildcard already covers. And a divergence from "cert-manager issues for
this homelab", which is worth something on its own.

**Verify against `core.get_methods`, not documentation.** 25.10 removed smartd,
the `smart.*` API and the test scheduler; "24.x had it" proves nothing about
this box. Same epistemics as the SMB `purpose` enum.

### The dependency chain nobody escapes

Any option needs the `truenas` A record, and then both consumers switched from
`192.168.1.25` to the hostname — a change to the Velero BSL and to the
`loki-storage` secret. Cluster DNS has no explicit forwarding for this zone:

```
$ oc get dnses.operator.openshift.io default -o jsonpath='{.spec.upstreamResolvers.upstreams}'
[{"port":53,"type":"SystemResolvConf"}]
```

So pod resolution of `truenas.homelab.sudops.pl` inherits whatever the nodes
resolve with. That wants confirming *before* the consumers are switched, not
after — a BSL that cannot resolve its endpoint is a backup path that fails
quietly, which is the shape of failure this whole thread is about.

### Decision

Recorded, not built. The README gate still stands — the queued
blackbox-exporter TLS-expiry probe measures where a *client* stands, and that
is what nothing was doing when the Synology cert expired while cert-manager
reported healthy. Whatever lands here should land after something is watching.

---

## 2026-09-11 — first playbook run: it converged, then crashed in its own post-check

The run that applied the Syncthing work:

```
TASK [Compute the declared-vs-live delta]
[ERROR]: Task failed: ... Error while resolving value for '_drift':
         object of type 'dict' has no attribute 'acltype'
Origin: ansible/truenas/playbook.yml:135:19   (_want_ct)

PLAY RECAP
truenas : ok=63  changed=6  unreachable=0  failed=1  skipped=43
```

`changed=6` before the failure is the important number: every role had already run. The crash
was in `post_tasks` — the verification — so the first question was what the box actually looked
like, not what the play said.

### What the crashed run left behind

```
tank/sync            casesensitivity=SENSITIVE acltype=POSIX aclmode=DISCARD quota=200 GiB recordsize=128K
tank/apps/syncthing  casesensitivity=SENSITIVE acltype=POSIX aclmode=DISCARD quota=None    recordsize=128K
snapshot task        tank/sync  every */2 h  keep 30 DAY  enabled=True
apps                 syncthing DEPLOYING (container: starting) · node-exporter RUNNING · garage RUNNING
```

The one-way door went through correctly — `tank/sync` was created `SENSITIVE` as declared. Two
separate defects remained, both mine.

### Defect 1 — a tuple invariant nobody wrote down

Both create-time checks — the storage role's pre-check and the playbook's post-check — build
`dataset:CASESENSITIVITY:ACLTYPE:ACLMODE` for every dataset that declares `casesensitivity`, via
`map(attribute='acltype')`. The three timemachine datasets declare all three. `tank/sync` declared
only the first.

Why the storage role did not catch it: its pre-check deliberately compares only datasets that
*already exist*, and `tank/sync` did not. So the dataset was created, and then the post-check —
which deliberately covers datasets created on this very run — hit the missing key. The next run
would have crashed in the pre-check instead, since the dataset now exists.

Reproduced locally before fixing, with the post-check expression copied verbatim and evaluated
against the real `group_vars`: same error, same line. After declaring the live values
(`acltype: POSIX`, `aclmode: DISCARD`, read back from `pool.dataset.query` — not a new decision),
the same expression renders and its `difference` against the live pool's 22 datasets is `[]`.

The invariant is now explicit: a guard in `truenas-storage` fails *before any create* if a dataset
declares `casesensitivity` without both `acltype` and `aclmode`, and names it. Against the unfixed
file it printed `["sync"]`; against the fixed one, `[]`.

### Defect 2 — pinning the GUI broke the image's own healthcheck

Syncthing had been `starting` for several minutes. Docker's health record is not readable as
`truenas_admin` (no passwordless sudo, not in the docker group), so I tested the hypothesis
directly. With host networking the container's loopback *is* the host's:

```
http://127.0.0.1:8384/rest/noauth/health     -> rc=7 (connection refused)
http://192.168.1.25:8384/rest/noauth/health  -> {"status": "OK"}
```

And the image, from syncthing's own `Dockerfile` at `v2.1.5`:

```
HEALTHCHECK --interval=1m --timeout=10s \
  CMD curl -fkLsS -m 2 127.0.0.1:8384/rest/noauth/health | grep -o --color=never OK || exit 1
```

`STGUIADDRESS=192.168.1.25:8384` — the pinning I added so host networking would not expose the
GUI on the backnet — closes loopback, so the image's healthcheck could never pass. Syncthing was
healthy; its health probe was structurally unable to see it. Fixed by overriding the healthcheck
with the same command pointed at the pinned address, both taken from one variable.

### Defect 3 — that fix would never have reached the box

The Syncthing reconcile was copied from node_exporter's, which calls `app.update` only when the
**image** differs. A healthcheck is not an image, so the fix would have sat in git while every run
reported the app converged — the exact "declared but never applied" shape this topic keeps
producing.

`app.config` returns the stored compose essentially verbatim (labels, env, no healthcheck key when
none was sent), so a self-describing label round-trips. The compose is now stamped with
`pl.sudops.compose-sha` — a sha1 of its own content — and the reconcile compares that against the
live label. The image is part of the hashed compose, so image bumps are covered by the same check.
Tested against the real `app.config` pulled from the box:

```
vs live app.config (no label yet):     live_sha=""        want_sha=2474a111…  would_update=true
vs what app.update would then store:   live_sha=2474a111… want_sha=2474a111…  would_update=false
```

One update, then idempotent. node_exporter still reconciles on image only, which is now written
down as a known gap rather than left for the next compose change to discover.

### Side note — the workstation could not reach the API

The same session's health sweep failed on every call with
`dial tcp 192.168.1.240:6443: connect: no route to host` — from `oc` in the shell *and* from the
kubernetes MCP server's `kubectl`. `ping`, `dig` and `ssh` from the same shell reached the LAN
normally. From TrueNAS, `curl -sk https://<ip>:6443/readyz` returned **200** on the VIP and all
three nodes, so the cluster was fine and the fault was local to the Mac, affecting only
third-party binaries. The suspected cause is macOS Local Network privacy; the unified log showed
no matching denial, so that is unconfirmed. An SSH `-L` tunnel through TrueNAS did not work around
it — every connection was reset at the far end, most likely because TrueNAS's sshd has TCP
forwarding off.

Two lessons worth keeping. "No route to host" to a VIP that answers ping says nothing about the
cluster; ask from another host on the LAN before concluding anything. And an empty result from a
failed command piped into `wc -l` prints `0` — the sweep briefly showed "0 snapshots" for both
Postgres clusters, which was a count of error output, not of snapshots.

### Second run — `changed=2`, and a failure that had been silent since 09-08

After the fixes above the next run came back clean:

```
PLAY RECAP
truenas : ok=66  changed=2  unreachable=0  failed=0  skipped=46
```

Syncthing was `RUNNING`, with the healthcheck and `pl.sudops.compose-sha: 2474a111…` in its stored
config — the value the local test had predicted. But I had expected one change, not two. TrueNAS keeps
every middleware job since `middlewared` started (2026-08-25 here), so the whole history was readable:

```
$ midclt call core.get_jobs '[["method","=","pool.update"]]' '{"order_by":["id"]}'
41558 2026-09-08 16:47 SUCCESS [1, {"autotrim": "ON"}]     <- set by hand
41629 2026-09-08 17:12 FAILED  [1, {"autotrim": true}]     <- first playbook run after it was declared
41659 2026-09-08 17:23 FAILED  [1, {"autotrim": true}]
41694 2026-09-08 17:34 FAILED  [1, {"autotrim": true}]
51809 2026-09-11 20:44 FAILED  [1, {"autotrim": true}]
51861 2026-09-11 21:02 FAILED  [1, {"autotrim": true}]
error: [EINVAL] data.autotrim: Input should be 'ON' or 'OFF'
```

Five runs, the same call rejected every time, every play reporting `failed=0`. Two defects stacked:

- **YAML 1.1 booleans.** The hand-set at 16:47 sent the string `"ON"` and worked. Transcribing it into
  `group_vars` as `truenas_pool_properties: { tank: ON }`, unquoted, made it the boolean `true` — the role's
  own comment said `pool.update` takes the strings `"ON"`/`"OFF"`. The drift check then compared the live
  `"on"`, uppercased, against `true`, found drift every time, and fired every time.
- **A job method called without `--job`.** `pool.update` runs as a middleware job. Without `--job`, `midclt`
  returns the job id at once with rc 0; the job fails afterwards and nothing reads it, so the task reported
  `changed`. Audited every mutating call in the topic against `core.get_methods`, which marks job methods:
  `pool.update` was the only one missing `--job`.

No damage — autotrim was already on, and on six spinning disks it does nothing. The real cost was that no
run since 09-08 could have reported `changed=0`, so an unexpected change would have hidden inside a
`changed=1` that had become normal.

Fixed by quoting the value, adding `--job`, and a guard that rejects anything but the strings ON/OFF with
a message naming the YAML cause. Verified with the task's own expressions, extracted from the role file,
against the live `pool.query`:

```
BEFORE (tank: ON):    payload {"autotrim": true}  would_fire=true   guard_passes=false
AFTER  (tank: "ON"):  payload {"autotrim": "ON"}  would_fire=false  guard_passes=true
```

The BEFORE row reproduces the job log's payload exactly. The next run should report `changed=0`.

The general lesson, and the reason this took a job log to find: the middleware's own record of what
happened is a better source than the play recap. `failed=0` described what Ansible saw, which was a job
id being returned.

---

## 2026-09-11 — Syncthing moves to the catalog app

Prompted by a direct question: why build a custom app when the TrueNAS catalog has one? Because I
had not checked (see the correction on the 09-09 section). Evidence gathered before switching,
since `app.create` has no dry-run:

```
$ midclt call catalog.get_app_details syncthing '{"train":"stable"}'
latest: 1.3.13   (the only version offered)
run_as.user/group            default 568
syncthing.additional_envs    list
network.{web,tcp,udp}_port   {bind_mode, port_number, host_ips}
network.host_network         default false
storage.config               ix_volume | host_path
storage.additional_storage   list of {type, mount_path, host_path_config...}

$ midclt call app.ip_choices
{"0.0.0.0": "0.0.0.0", "::": "::", "192.168.10.10": "192.168.10.10"}

$ midclt call app.query ...
syncthing custom_app=True version=1.0.0
```

And iX's template (`truenas/apps`, `ix-dev/stable/syncthing/templates/docker-compose.yaml`) settles
the healthcheck question: it sets `STGUIADDRESS=0.0.0.0:<web port>` *inside* the container, probes
that port with its own healthcheck, and publishes ports — with `host_ips` — only when
`host_network` is false. Pinning happens where Docker publishes the port, not inside Syncthing,
which is exactly what my custom compose got wrong.

Three things the evidence forced:

- **No frontnet pinning.** `app.ip_choices` does not offer `192.168.1.25` — the same limit a
  comment on garage already recorded. Ports bind on all interfaces; the GUI also answers on the
  storage backnet, whose only members are the three OKD nodes' host stacks. A GUI password is now
  a mandatory pairing step.
- **No local discovery of the NAS.** Without host networking the broadcast does not cross the
  docker bridge, so the Macs add it by address, `tcp://192.168.1.25:22000`.
- **`SYS_ADMIN`.** The template adds it and sets `PCAP` so the syncthing binary holds
  `cap_sys_admin`. Not configurable. Accepted.

The role now deletes the existing app only while `custom_app` is true (self-limiting: once it is
gone the condition cannot recur), creates the catalog app the way garage is created, and
reconciles the declared values against `app.config` by projecting the same fields out of both
sides — `app.config` merges schema defaults in, so a whole-dict comparison would drift forever.

Verified locally against real box data:

```
rendered values vs catalog schema + app.ip_choices   PASS
delete guard vs live app.query                       true  (custom app present -> delete)
_st_exists right after the delete                    false (-> create)
_st_exists on a later run                            true  (-> reconcile)
reconcile vs simulated post-create config            would_update=false
reconcile vs drifted host_ips / mount path           would_update=true
```

One harness lesson: my first simulated config failed with "unexpected '}'" — a `}}` inside a Jinja
expression closes the block. Nested closing braces in an inline expression need a space.

Side finding: garage declares `version: "1.2.5"` and runs `1.2.8`. The pin is read only at create
and upgrades happen from the Apps screen, so catalog declarations go stale — now a LOW TODO, and
Syncthing inherits the same shape.

## 2026-09-11 — the workstation LAN block, narrowed

Following up the side note above. The result is a clean line, and it is not the one I first
suspected:

```
binary                                                signature                    LAN
/usr/bin/curl, /usr/bin/ssh                           Apple platform binary        reaches
/Library/Developer/CommandLineTools/usr/bin/python3   Apple (team 59GAB85EFG)      reaches
/opt/homebrew/bin/python3, oc, kubectl, node          ad-hoc, no team              ERR 65 No route to host
```

Destination does not matter — Homebrew Python fails even to TrueNAS port 22, which `ssh` reaches.
And the parent does not matter: the same Homebrew Python fails under the `claude` process, in a
plain iTerm2 window, and under Terminal.app. That exonerates the Claude Code update of 09-10
(2.1.268) and rules out iTerm2's permission alone.

Ruled out with evidence: routing (`route` → `en0`, direct), a Claude Code sandbox (none configured),
the WireGuard profile (disconnected), Defender network protection (`mdatp health`:
`stopped`/`disabled`), the cluster (from TrueNAS, `/readyz` is 200 on the VIP and all three nodes),
and the SSH-tunnel workaround's failure (TrueNAS `ssh.config` has `tcpfwd: false`).

Still in play: the laptop is Intune-managed (`profiles status`: MDM enrollment Yes, User Approved)
with Defender's network extension registered as a content filter, and something changed between
09-09 (worked) and 09-11 20:36 (failing). Visible changes in that window: Command Line Tools 27.0
(09-11 11:06) and iTerm2 3.7.1 (09-11 21:21, after the first failure); policy pushes are not
visible from here. The open question is whether the block is specifically ad-hoc-signed code or
anything not signed by Apple — there is no Developer-ID-signed runtime on this Mac to test with.

The working read path meanwhile: Apple's curl against the API with the read-only service-account
token, passed through a 0600 curl config deleted after use, so it never appears in a command line.
The whole health sweep ran that way.

This matters beyond `oc`: the Syncthing pairing walkthrough said `brew install syncthing` — an
ad-hoc-signed formula. It now says `brew install --cask syncthing-app`, the Syncthing project's
macOS app.

## 2026-09-11 — sweep, run through curl

Clean: 3/3 nodes Ready, 46/46 Applications Synced+Healthy (immich at `c638f82` after the chart-only
#178, `/api/server/version` still `3.1.0` as pinned), every CSV Succeeded, every Certificate Ready
(`homelab-wildcard` renews 09-21, expires 10-21), Ceph HEALTH_OK, no non-running or crashlooping
pods, both CNPG clusters `ContinuousArchiving=True`.

The snapshot pruner's first two live runs (09-10 and 09-11, 05:30) both succeeded; 09-11 pruned one
per cluster at the floor of 7. `nvme-replicated` read **28.42% / 324 GiB MAX AVAIL**, down from
59.39% on 09-09 with nothing added — daily `node-fstrim` and Ceph's snapshot trimming are the
candidates, not attributed.

The only restarts in 48 h were all three transmission containers at 03:00 UTC, exit 0. Their
previous-container logs end the same way:

```
2026-09-11 03:00:09 /etc/openvpn/tunnelDown.sh tun0 1500 0 10.100.0.2 255.255.240.0 init
2026-09-11 03:00:14 SIGTERM[hard,] received, process exiting
```

OpenVPN takes the SIGTERM and exits cleanly, so the container exits 0. **Correction (2026-09-12): not a
VPN drop.** The chart's liveness probe is a deliberate nightly restart —
`exit $(test $(date +%H) -eq 3 && echo 1 || echo 0)` with `failureThreshold: 1` — so the kubelet kills all
three during hour 03 by design, and `SIGTERM[hard,]` is the kubelet's signal. The one off-schedule restart
that session was different and says so in the same log line: `transmission-slave` at 17:38Z on 09-12
logged `Inactivity timeout (--ping-restart)` and then `SIGTERM[soft,ping-restart]`, OpenVPN restarting
itself. The hard/soft flag separates the two causes with no further digging.

---

## 2026-09-12 — the catalog switch applied, and an inventory of what is empty

```
truenas : ok=66  changed=2  unreachable=0  failed=0  skipped=48
```

`changed=2` is the delete plus the create, which is what the run was predicted to do. On the box:

```
state: RUNNING | custom_app: False | catalog: syncthing stable | version: 1.3.13
images: ['syncthing/syncthing:2.1.5']   container: running
GUI /rest/noauth/health: {"status": "OK"}
listeners: 0.0.0.0:8384 tcp, 0.0.0.0:22000 tcp+udp
```

Idempotence was then checked against the **real** `app.config` rather than a simulation — the
declared and live projections came back identical, `would_update: false` — so the next run reports
`changed=0` without having to run it to find out.

One puzzle worth recording: `ls -la /mnt/tank/apps/syncthing` printed nothing at all. Not empty —
**unreadable**. `filesystem.stat` gives `mode 16832` = `0700`, owner `apps` (568), so only the
middleware can list it. Through `filesystem.listdir` both halves of the prediction show up:

```
config          DIRECTORY   <- live state; the catalog app mounts the dataset at /var/syncthing
config.xml, config.xml.v0, cert.pem, key.pem, https-cert.pem, https-key.pem, index-v2/
                            <- orphans from the custom app, unused
```

`/mnt/tank/sync` is still empty: nothing has been paired yet.

### Which datasets are empty — and one that should not be

`191.8K` is what an empty dataset reports on this pool, so it reads as a zero:

| dataset | used | snapshots | status |
|---|---|---|---|
| `tank/media` | 3.5T | 14 | in use |
| `tank/keepers` | 1.7T | — | in use |
| `tank/timemachine` (macmini 273.3G, mba 197.3G) | 470.6G | — | in use |
| `tank/s3` (garage: data 7.4G, meta 53.6M) | 7.4G | 2 | in use |
| `tank/apps/syncthing` | 431.6K | — | in use (new) |
| `tank/monitoring/{bin,textfile}` | ~440K | — | in use, small by nature |
| `tank/sync` | 191.8K | 9 | empty **by design** until pairing |
| `tank/immich` | 303.7K | 15 | pre-created; library move gated on the UPS |
| `tank/apps` | 623.4K | — | parent; NUT/`oc` tooling also awaits the UPS |
| `tank/work`, `tank/personal` | 191.8K each | — | human SMB shares were never created |
| `tank/bench`, `tank/bench16` | 191.8K each | — | benchmark scratch, deliberately kept |
| **`tank/backup`** | **191.8K** | **61** | **declared `OFFSITE = YES`, and nothing writes to it** |

Most of those are pending by design. `tank/backup` is not: it has a 90-day recursive snapshot task
producing snapshots of an empty dataset — 61 of them — for a tree whose whole purpose is offsite
backup. Nothing was ever pointed at it; the Immich DB dump goes to the NFS library and CNPG's WAL
and base backups go to R2. The failure mode is the familiar one in this topic: a task that reports
success while protecting nothing, which reads as coverage.

Also spotted from the same query: `tank/bench` and `tank/bench16` still have **enabled NFS
exports**, so that cleanup is four-sided rather than three — StorageClasses, datasets, exports, and
the stray PVC.

---

## 2026-09-12 — removing four empty datasets, and keeping what they taught

Asked to remove `bench`, `bench16`, `personal` and `work` after the empty-dataset inventory above.
All four were at the 191.8 KiB baseline. The removal is **four-sided**, and only one side is a
`group_vars` edit:

| side | where | prunes itself? |
|---|---|---|
| dataset declarations | `truenas_datasets` | no — the storage role creates and reconciles, never prunes |
| NFS exports (bench, bench16) | `truenas_nfs_exports` | no — `truenas-shares` only creates missing exports |
| StorageClasses | `components/storage/nfs-csi/values.yaml` | yes, ArgoCD prunes |
| harness backends | `tests/storage-benchmark/{run.sh,README.md}` | n/a |

The gate script reported the split cleanly:

```
$ ./destroy-empty-dataset.sh personal
gate passed - tank/personal is empty (191.81 KiB), 0 snapshots, 0 children, 0 shares
$ ./destroy-empty-dataset.sh bench
GATE FAILED:
  NFS share(s) still reference /mnt/tank/bench: ['/mnt/tank/bench']
```

**An ordering trap worth writing down.** The script's own dry-run advice is "after destroying, run
the playbook to re-create it" — correct for its usual job, which is fixing a create-time-only
property. Here it is exactly backwards: the declarations have to be gone from `group_vars` *before*
any playbook run, or the next run recreates all four. And because `truenas-shares` never prunes,
dropping the two export entries does not remove the live exports; that needs `sharing.nfs.delete`,
for which this repo has no code path at all. So the order is: commit the removal, delete the two
exports by hand, destroy the four datasets, then converge.

### What the benchmark scratch taught, preserved here because the config is gone

Two results are worth more than the datasets were:

**Record size, not hardware, produced the "TrueNAS is 125× worse at random writes" figure.** The
2026-09-06 grid measured 205-375 read iops and ~60 write iops on rand-4k against `tank/bench`,
which is `recordsize=1M`. A 4 KiB request touches a whole 1 MiB record — 256× amplification both
ways — while the Synology sits on a 4 KiB-block filesystem. The arithmetic closes: 375 iops × 1 MiB
is about what this pool does sequentially. The comparison was of record sizes.

**Why the twin was 16K and not 4K**, which would have matched the Synology exactly: `tank` is
raidz2 6-wide at `ashift=12`, so a stripe is 4 data + 2 parity 4 KiB sectors. A 16 KiB record fills
it exactly; a 4 KiB record would occupy one data sector plus two parity sectors — 3× space
amplification, measuring RAIDZ geometry rather than drives. 16K takes 256× down to 4×, the honest
floor for this pool shape.

Also preserved: the quota on the scratch dataset was the backstop, not the record size. The
harness has its own capacity gate, but a backstop that depends on the tool being used correctly is
not a backstop. And sizing it needs the fio detail that each *job* names its own corpus, so a
3-client grid lays 5 × 64 GiB × 3 = 960 GiB, not 384 GiB — `zfs list tank/bench` read USED 767G
after the 12-cell bulk grid.

The six `bench16` rows in `data/storage-benchmark-results.tsv` are untouched, so the measurements
outlive the datasets.

Noted while editing, not fixed: `run.sh` still lists `cephfs-hdd` as a backend, though that tier
was retired on 2026-09-07.

### Applied on the box, same evening

The exports first, since the gate refuses a dataset a share still references:

```
$ ssh truenas_admin@192.168.1.25 'midclt call sharing.nfs.delete 4 && midclt call sharing.nfs.delete 5'
True
True
```

The dry runs for `bench` and `bench16` then flipped from `GATE FAILED: NFS share(s) still reference`
to `gate passed ... 0 snapshots, 0 children, 0 shares`. Each of the four destroys verified itself:

```
>>> destroying 'tank/bench' (irreversible, one-shot)
True
>>> verifying it is gone (expect [])
[]
```

Each also printed its standard closing line, "Now re-create it with the declared properties" —
ignored, as planned, because the declarations were already out of `group_vars`.

Checked afterwards across all four sides rather than trusting the per-dataset checks:

```
removed datasets still present:  none
tank datasets:                   17, set-equal to truenas_datasets
NFS exports:                     /mnt/tank/media, /mnt/tank/immich, /mnt/tank/keepers
StorageClasses:                  nfs-csi, nfs-truenas-{immich,keepers,media}
                                 (nfs-csi Application Synced+Healthy at 6f78ea0 — ArgoCD pruned both)
PVC/PV on the removed classes:   none
```

Only the converge playbook run remains, and it should report `changed=0`.

### The workstation LAN block cleared

By 22:11 the same day the block described above was gone: `oc get nodes` under the read-only
service-account kubeconfig returned all three nodes, and Homebrew's ad-hoc-signed Python connected to
both `192.168.1.240:6443` and `192.168.1.25:22`, both of which had failed with errno 65. What
cleared it was **a restart of the Mac**. That argues against the Intune/Defender-policy explanation,
since a pushed policy would survive a reboot, and points toward a stuck macOS networking-privacy
state instead — an inference, not something verified.

The same check turned up a useful contrast. An `oc get no` against the operator kubeconfig failed with
`the server has asked for the client to provide credentials` — an HTTP 401. That is the opposite of
the earlier symptom: TCP and TLS both succeeded, and only the OAuth token had expired.

### Converged

```
truenas : ok=65  changed=0  unreachable=0  failed=0  skipped=49
```

The first `changed=0` since 2026-09-08 — every run in between carried the silently failing autotrim
`pool.update`, so no run could have reported a converged box. One recap confirms three separate
things: the autotrim fix holds, Syncthing's value reconcile is idempotent against the real
`app.config`, and the dataset removal left nothing declared-but-missing and nothing
present-but-undeclared.

## 2026-09-14 — the Drive Client layout was two trees, so Syncthing gets two folders

Everything above assumed Drive Client did one job: keep `~/Projects` identical on the two Macs. Pairing day
showed the real configuration, straight from the client's "Selective Sync Settings":

```
Mac mini:    ~/Documents/*  <-> /mydrive               (two-way)
MacBook Air: ~/projects/*   <-> /mydrive/work/projects (two-way)
```

So the mini mirrored its whole Documents tree to the DS418, and the MacBook synced one server *subfolder* to
a local folder of a different name. A MacBook change reached the mini at `~/Documents/work/projects` by way of
the NAS. Drive Client can map a server subfolder to a local folder; Syncthing cannot — a folder is a folder on
every member, and a device either has the whole tree or is not a member.

Two designs were on the table. One folder, Synology-faithful: every member joins `documents`, the MacBook at a
root like `~/Documents` with an "everything except `work/projects`" ignore list (`!/work/projects`, `/work/*`,
`!/work`, `*`). It keeps a single tree on the NAS, but it moves the MacBook's projects path, and the
include-then-ignore-all idiom is the Syncthing footgun where one typo syncs the whole tree. Two folders, chosen:

| folder | Mac mini | MacBook Air | NAS |
|---|---|---|---|
| `projects` | `~/Documents/work/projects`, Send & Receive | `~/projects`, Send & Receive | `/data/projects`, Receive Only |
| `documents` | `~/Documents`, Send & Receive | not a member | `/data/documents`, Receive Only |

`projects` is nested inside `documents` on the mini. Syncthing does not stop that, and without help it indexes
the subtree twice — every MacBook change would be re-announced through `documents` as a competing version. The
guard is one anchored line in the shared ignore list, `/work/projects`: it matches only from the `documents`
root (there is no `work/` under `~/projects`), so the same file serves both folders. The list also grew the
macOS metadata set (`.DS_Store`, `._*`, Spotlight, Trashes, fseventsd) now that a whole home subtree is in it,
and was renamed `files/sync-stignore-shared`.

On the box this is one dataset with two folder roots. `truenas_syncthing.data_mount` moved from
`/data/projects` to `/data`, one line in `group_vars/all.yml`; the role already chowns the dataset to uid 568
when it is wrong, so Syncthing creates both roots itself. The 200 GiB quota and the 2-hourly snapshots now
cover both trees together, which is what the Synology recycle bin did anyway. The mount change is a playbook
run (`--ask-vault-pass`, operator-run); the app restarts and keeps its state under `/var/syncthing`, so the
device ID survives. The README's pairing walkthrough was rewritten for two folders, with the ignore files
placed *before* any folder is added, and two mini-side preconditions for `documents`: iCloud "Desktop &
Documents" off, and the Files and Folders permission for the Syncthing app.

Folder settings, so the GUI is not read as a list of knobs: two non-defaults on the NAS — Receive Only, and
Ignore Permissions on (POSIX dataset written as uid 568; the Macs' modes still travel Mac to Mac because the
index entry carries the announcing Mac's mode). Watch for Changes off on the NAS (nothing legitimately changes
there; the hourly rescan reverts anything written by hand). No file versioning anywhere: Time Machine on the
Macs, the snapshot task here. Ownership and extended-attribute sync off. Everything else default.

## 2026-09-14 — two pairings, not three: the MacBook and the NAS are never paired

The walkthrough above had every node paired with every other node ("on each Mac, add this box"). The
decision, stated while pairing: the MacBook pairs with the mini only, and the NAS pairs with the mini only.

```
mini  -> truenas   documents + projects
mini <-> mba       projects
```

Syncthing does not need a full mesh for a shared folder: the mini is a member of `projects` with both, so it
carries the folder between them, and on the NAS the MacBook simply never appears. The cost is that a MacBook
change reaches the snapshot host only once the mini has it — with the mini asleep it waits, and `git push`
covers tracked work meanwhile. That replaces the "always-on third node so a MacBook change lands somewhere"
argument the README used to make for the NAS's membership; the NAS is now the snapshot host and nothing else.

The live state on the MacBook at the time, read from its own config and REST API over loopback
(`~/Library/Application Support/Syncthing/config.xml`, `/rest/system/connections`, `/rest/config/*`), showed
how far the first attempt had drifted from both the old walkthrough and the new decision:

```
device BP6BD55 Vadzims-Mac-mini.local   addresses=['dynamic']
device VEVHQPF TrueNAS                  addresses=['dynamic']      <- paired, and by discovery rather than by address
options globalAnnounce=True localAnnounce=True relays=True nat=True   <- step 2 not done
folder projects path=~/Projects type=sendreceive devices=[BP6BD55, GB7E5RR]   <- shared with the mini only: correct
conn VEVHQPF connected=True addr=192.168.1.25:58066 type=tcp-server           <- the NAS dials the MacBook
```

The log explains the `tcp-server` direction and why a `dynamic` address for the NAS worked at all:

```
20:46:51 INF Established secure connection (device=VEVHQPF ... connection.remote=150.40.127.4:22067 connection.type=relay-client connection.lan=false ...)
20:46:52 INF Lost device connection (... error="reading length: EOF" ...)          x3
20:47:34 INF Established secure connection (device=VEVHQPF connection.local=192.168.1.61:22000 connection.remote=192.168.1.25:22000 connection.type=tcp-server connection.lan=true ...)
```

First contact with the NAS went through a public Syncthing relay — the LAN-only rule broken in the first two
minutes, because both ends still had relays and global discovery on — and every LAN connection since has been
the NAS dialling in, which means the NAS learned the MacBook's address the same way. The MacBook itself never
dials the NAS: `dynamic` cannot be discovered across the docker bridge, exactly as the README predicted.

Two more findings from the same log. The NAS offered the MacBook a folder that was created on the NAS rather
than accepted from the mini:

```
21:25:20 WRN Unexpected folder ID in ClusterConfig; ensure that the folder exists and that this device is selected under "Share With" ... (folder.label=Projects folder.id=wcphp-qgqsp device=VEVHQPF)
22:32:36 INF Lost device connection (... error="handling index-update for wcphp-qgqsp: wcphp-qgqsp: no such folder" ...)
```

A folder added on any node gets a random ID; labelled "Projects" or not, it never syncs with the Macs'
`projects`. Only the mini's offer, accepted, carries the right ID. And the MacBook's app was running from the
mounted DMG (`/Volumes/Syncthing/Syncthing.app`), not from `/Applications` — gone after an eject or a reboot.

What is working: mini ↔ MacBook. The MacBook found the mini by local discovery at `192.168.1.3:22000`
(`tcp-client`, `lan=true`), `projects` is shared both ways, and the first pass was moving — 117,083 global
items, the mini at 67 %, the MacBook at 63 %, tens of thousands of metadata updates per minute in the log.

The NAS side could not be read the same way: `/mnt/tank/apps/syncthing/config/config.xml` is uid 568 mode
700, `truenas_admin` gets `Permission denied`, and the inventory forbids `become` by design. Its state is
whatever the GUI shows, which is the walkthrough's premise anyway.

To make live state match the decision, all GUI, all user-run: on the MacBook remove the TrueNAS device, turn
off global discovery, relaying and NAT traversal (local discovery stays), and move the app to `/Applications`
before ejecting the DMG; on the NAS remove the MacBook device, remove the self-created "Projects" folder
(`wcphp-qgqsp`), accept the mini's `projects` at `/data/projects` Receive Only, and confirm the three
connection settings are off there too; on the mini, nothing — it already shares `projects` with both. The
README walkthrough now says "on the Mac mini only" at step 3, names the MacBook path `~/Projects` as the GUI
has it, and carries the random-folder-ID trap in step 5.

## 2026-09-21 — alert email delivers: TrueNAS test mail arrived through Mailjet

The test mail from **System > General > Email > Send Test Mail** landed in the inbox today —
"TrueNAS truenas.local: Test Message", sender name `TrueNAS truenas`. First delivered message
since the alert-email work started on 2026-09-07.

Live state, read ad hoc (the password field dropped before printing):

```bash
ansible all -i inventory.yml -m ansible.builtin.shell -a \
  "midclt call mail.config | python3 -c \"import sys,json; d=json.load(sys.stdin); d.pop('pass',None); d.pop('oauth',None); print(json.dumps(d))\""
{"fromemail": "alerts@sudops.pl", "fromname": "TrueNAS truenas", "outgoingserver": "in-v3.mailjet.com",
 "port": 587, "security": "TLS", "smtp": true, "user": "<mailjet api key>", "id": 1}
```

`root` and `truenas_admin` both carry the alert address, and the middleware's own job log agrees
with the inbox: `core.get_jobs [["method","=","mail.send"]]` → one job, `SUCCESS`, 17:09Z.

All of that is what the role declares — `fromemail` separate from the SMTP username,
`truenas_alert_to` applied to the admin users — so the three defects fixed in code on 09-07 are
now fixed on the box too. The other half was never ours: from 09-07 Mailjet accepted and queued
every message (`250 OK queued`) and dropped it afterwards because the account's sending was
suspended. A message arriving through the same account means that is over.

Cause confirmed the same evening: Mailjet support replied at 16:18Z (11:18 CDT) that sending is
enabled, after the account verification exchange. The NAS's successful `mail.send` is 51 minutes
later. Nothing on our side changed between the last dropped message and the first delivered one.

The account comes with a **temporary limit of 20 emails per hour**, reviewable after a week of
regular sending. The NAS will never get near it. Alertmanager could in one bad hour: it groups by
`namespace` with `group_interval: 5m`, so a single namespace whose critical alerts keep changing
can send 12 mails an hour, plus the resolved notices, and two such namespaces at once exceed 20.
That is the shape of the false etcd/CVO critical storms this cluster has had. Left as is on
purpose — the first mails of an incident are the ones that matter and those get through; what to
remember is that a gap in the inbox during a storm may be the limit, not the pipeline
(`alertmanager_notifications_failed_total{integration="email"}` tells which).

One thing in the received mail that looks wrong and is not: the From address shows as
`alerts_at_sudops_pl_<id>@icloud.com`, not `alerts@sudops.pl`. The recipient is an iCloud
Hide My Email address, and that relay rewrites the sender on the way to the real mailbox so a
reply can be routed back. The message left the NAS as `alerts@sudops.pl`.

Still unobserved: the cluster's Alertmanager uses the same account, sender and recipient, but it
only mails `severity = critical` (plus the `UserNamespace*` and `CNPGWALArchiveFailing*` routes),
and none has fired since. Tracked in the README TODO until one real alert mail lands.

## 2026-09-25 — the cluster's own alert mail arrives

Four days after the NAS proved the Mailjet account delivers again, nothing had come from the
cluster. That was correct, not a fault: seven alerts were firing and none of them routes to email.
Alertmanager's own view of which receiver each active alert went to (break-glass kubeconfig; the
operator login had expired):

```bash
KUBECONFIG=~/.kube/config-breakglass oc -n openshift-monitoring exec alertmanager-main-0 -c alertmanager -- \
  wget -qO- 'http://localhost:9093/api/v2/alerts?active=true'
```

`PodDisruptionBudgetAtLimit` ×2, `KubeCPUOvercommit` and `TargetDown` (nmstate) are `warning`,
`UpdateAvailable` and `InsightsRecommendationActive` are `info`, all to `Default`; `Watchdog` to
`Watchdog`. Neither receiver has an `email_configs` block. Only `severity = critical`,
`UserNamespace*` and `CNPGWALArchiveFailing*` reach `Critical`, the one that mails.

The send counters said the same thing from the other side. `alertmanager_notifications_total
{integration="email"}` read 10 in total (main-0 2, main-1 8), `failed` 0, and a `query_range`
put the last increment at 09-14 18:10Z. Every one of those ten went out during the Mailjet
suspension (09-07 to 09-21), so each was accepted with `250 queued` and dropped afterwards. Since
sending was re-enabled on 09-21 the cluster had not attempted a single mail.

So the test was a synthetic critical alert posted straight into Alertmanager with the `amtool`
that ships in the container (0.29.0), with a ten-minute lifetime so it resolves on its own:

```bash
KUBECONFIG=~/.kube/config-breakglass oc -n openshift-monitoring exec alertmanager-main-0 -c alertmanager -- \
  amtool alert add EmailDeliveryTest severity=critical namespace=email-test \
  --annotation=summary="Manual test of Alertmanager to Mailjet delivery" \
  --end="$(date -u -v+10M +%FT%TZ)" --alertmanager.url=http://localhost:9093
```

`amtool` printed a parser warning — an annotation value with spaces is not valid for the new
UTF-8 matcher parser, so it fell back to the classic one and accepted the input. Next time, quote
the value inside the argument: `--annotation='summary="Manual test ..."'`. Writing into a pod is
refused to Claude by auto mode, so the command was run by hand.

What happened, in order:

- 15:01:59Z posted. The alert sat on main-0 only, routed to `Critical`. Alerts posted through the
  API are not gossiped between replicas — only the notification log and silences are — so exactly
  one mail per state goes out.
- main-0's email counter went 2 → 3 between 15:02:42 and 15:02:53Z (the 30 s `group_wait`),
  `failed` still 0.
- `[okd.sudops.pl] FIRING EmailDeliveryTest` was in the inbox by 15:03:19Z: "1 alert for
  namespace=email-test", the three labels, the summary annotation and a Source link.
- The alert ended at 15:11:59Z; the RESOLVED notice was sent by 15:12:47Z (counter 3 → 4,
  `failed` 0) and `[okd.sudops.pl] RESOLVED EmailDeliveryTest` landed too, same body on a green
  header.

What this proves and what it skips: it covers Alertmanager → Mailjet → the iCloud relay → the
inbox, through the production route (`severity = critical` → `Critical`), the subject template and
`send_resolved`. It skips rule evaluation and Prometheus → Alertmanager, which every alert on the
board already exercises. The README item that waited for one cluster mail to land is closed; what
remains of it is asking Mailjet to lift the temporary 20 emails/hour limit from 09-28.

## 2026-10-11 — immich: the library move starts, without the UPS and ahead of the offsite job

The immich move had two things in front of it: the UPS, and the gate written into
`components/apps/immich/values.yaml` — an offsite path from TrueNAS before cutover, because the
Hyper Backup task backs up a path on the Synology and would go on reporting green against a
directory that no longer changes. The operator decided today to move anyway, in this order:
library to TrueNAS, then a TrueNAS → Synology copy into the `photo/backups` share folder, and only
then the full archive import; OVH follows when the account is sorted. What that leaves exposed in
between is whatever gets uploaded after cutover: it is on TrueNAS (RAIDZ2, nightly snapshots) and
on the phone that took it. Postgres is unaffected.

### What is there to move

Not what the 2026-08-29 section planned for. Measured over SMB from the workstation (the Synology
exports `kubenfs` and `photo` over SMB too, which nobody had used for this before):

```
/Volumes/kubenfs/pvc-57345d42-…   487 files, 6,135 directories, 1.3 GiB
  library/        145 files  0.87 GiB   (Family: 141, Vadzim: 3)
  backups/         15 files  0.37 GiB   (nightly DB dumps)
  thumbs/         321 files  0.04 GiB
  encoded-video/, upload/, profile/   6 files
```

On 08-29 it was 1,969 assets and 0.134 TiB. 617 of the 625 date folders under `library/Vadzim/`
had an mtime of today between 17:00 and 18:00 local and were empty; thumbnails and transcodes
were gone to match. I stopped and asked before going further: the operator had deleted the old
single-account library on purpose, ahead of re-importing under the multi-user design. So the
"copy the library, keep Postgres" reasoning from August still holds for the mechanism, but the
copy is a minute rather than 47, and one quiesced pass replaces bulk-then-delta.

A side finding from the same listing: Immich's own nightly dump has files for 09-20 to 10-01 and
for 10-10 and 10-11, and nothing for 10-02 to 10-09. Eight nights without the built-in dump, while
the CNPG archive to R2 stayed green. Not investigated yet.

### Target checked before publishing anything

Read-only `midclt` over SSH as `truenas_admin`:

```bash
midclt call pool.dataset.query '[["id","=","tank/immich"]]' '{"select":["id","used","available","recordsize","compression"]}'
midclt call filesystem.stat /mnt/tank/immich
midclt call filesystem.listdir /mnt/tank/immich
midclt call sharing.nfs.query '[["path","=","/mnt/tank/immich"]]'
midclt call pool.snapshottask.query
```

```
tank/immich        used 191.81 KiB, available 6.14 TiB, recordsize 1M, LZ4
/mnt/tank/immich   uid 1000980000, gid 1000980000, mode 0755, 0 entries
NFS export         enabled, hosts [192.168.10.2, .3, .4], maproot_user root
snapshot task      tank/immich, recursive, daily 02:00, 30 days, enabled
```

and on the cluster: `sa.scc.uid-range=1000980000/10000` on the namespace, `immich-server` running
as 1000980000 with fsGroup 1000980000 under `restricted-v2`. The ownership coupling from `acc6ff7`
still holds.

### The copy Job cannot be the keepers one

The keepers Job is alpine, root, `apk add rsync`. None of that works in a `baseline` namespace with
no privileged binding. What I used instead: `quay.io/openshift/origin-cli:4.22`, already run by
the repo's CronJobs. It has rsync because every OpenShift image inherits it —
`openshift/images` `base/Dockerfile.rhel9` on `release-4.22` installs `procps-ng rsync iproute
diffutils python3` — whereas `openshift/oc`'s own `images/cli/Dockerfile.rhel` adds nothing of
the sort, so reading only that file says "no rsync". Not run-tested from here: both Jobs check
for their tools first and exit 90 if one is missing.

Two more adaptations. The Jobs set no `runAsUser`, so the SCC injects the namespace UID, which
owns every file on both sides. And the copy passes the top-level entries to rsync by name rather
than `/src/ /dst/`, so rsync does not stamp the Synology directory's mode and group onto the
dataset root that `ansible/truenas` owns; the verify Job ignores exactly that one `./` line and
checksums every file, not a sample of 20.

Runbook and Jobs: `tests/immich-truenas-migration/` (this also resolves the reference that
`acc6ff7` left pointing at a directory that was never committed).

### Steps so far

1. `772de93` — `staticVolumes.volumes[immich-library].enabled: true` in
   `components/storage/nfs-csi/values.yaml`. `helm lint` clean, 3 PVs rendered, the diff against
   the previous render is the one new PV (`truenas-immich-library` →
   `192.168.10.10:/mnt/tank/immich`, claimRef `immich/immich-library-nfs`), kubeconform 19/19 valid.
2. `4c41d40` — `library.truenasMigration.stagePvc: true` and `hpa.enabled: false` in
   `components/apps/immich/values.yaml`, pushed together. Render diff against the previous
   commit: one PVC added (`immich-library-nfs`, `volumeName: truenas-immich-library`,
   `storageClassName: ""`), the HPA removed, nothing else; kubeconform 19 valid, 1 skipped (Route).
   Live at 17:23:05Z: `pv/truenas-immich-library` Bound, `pvc/immich-library-nfs` Bound (2Ti),
   no HPA in the namespace, `immich-server` 1/1 and still mounting `immich-library`.

Next is operator-run: scale the server to 0, run the copy Job, run the verify Job.

## 2026-10-11 — keepers: the Synology copy is reclaimed (step 7, six weeks late)

While preparing the immich move the operator asked whether `kubenfs/pvc-3f531e77-…` could go, then
started deleting it. Checked first: `transmission` mounts `keepers-data-nfs`
(`192.168.10.10:/mnt/tank/keepers`) and has since 2026-08-28, no pod in the namespace mounts
`keepers-data-pvc`, and its PV is `Retain`. So the directory was only the rollback, and after six
weeks nobody was going back.

The chart still rendered the old PVC unconditionally and kept `cutover: false` as a live switch
back to it, which would now mount a directory that is being deleted. Removed in one change:
`templates/keepers-data-pvc.yaml`, the `stagePvc`/`cutover` flags and their template branches, and
`sharedData.storageClassName`/`size`. `keepers-data-nfs` is rendered unconditionally and the
Deployment names it directly.

```bash
helm lint components/apps/keepers/                      # 0 failed
helm template keepers components/apps/keepers/ -n keepers -f components/apps/keepers/values.yaml
diff <(grep -v -E '^\s*#|^\s*$' old.yaml) <(grep -v -E '^\s*#|^\s*$' new.yaml)
```

With comments stripped, the diff is the one PVC (`keepers-data-pvc`, `nfs-csi`, 50Gi) and nothing
else: 15 objects before, 14 after, the Deployment byte-identical, so transmission does not restart.

The keepers runbook had the reclaim order backwards (delete the PVC by hand, change the chart
last); with selfHeal on, that recreates the PVC and `nfs-csi` provisions a new empty directory.
Corrected there. What is left for the operator: the PV goes `Released` once ArgoCD prunes the PVC
and has to be deleted by hand.

Also seen in `kubenfs`: `pvc-6dac6815-…` belongs to `default/storage-bench-nfs-csi` (Bound), and
`pvc-1e07045b-…` and `pvc-3099a28e-…` match no PV in the cluster.

### The move itself (2026-10-11, 17:32–17:53Z)

Operator-run, in the order of the runbook; I read the Job logs with the readonly account.

```
17:32:37  oc -n immich scale deploy/immich-server --replicas=0     -> 0 replicas, no pod, no HPA
17:32:53  oc -n immich apply -f tests/immich-truenas-migration/01-copy-job.yaml
```

```
=== running as: uid=1000980000(1000980000) gid=0(root) groups=0(root),1000980000 ===
  /src  <- 192.168.1.2:/volume1/kubenfs/pvc-57345d42-d1f7-4ee1-8f36-8761a7d01b16  (nfs4)
  /dst  <- 192.168.10.10:/mnt/tank/immich  (nfs4)
Number of files: 6,621 (reg: 487, dir: 6,134)
Number of regular files transferred: 487
Total transferred file size: 1.39G bytes
real	7m5.148s
=== rsync exit 0 ===
clean.
```

So `origin-cli:4.22` does carry rsync, and the Job ran under `restricted-v2` with the injected UID
as planned. Seven minutes for 1.39 GB is not throughput: the 487 files were across after 4 m 42 s
(itself slow, the DS418 was deleting 1.7 TiB of keepers data at the same time), and the rest went
on creating 6,134 mostly empty directories.

```
17:41:57  oc -n immich apply -f tests/immich-truenas-migration/02-verify-job.yaml
```

```
  files: src=487 dst=487      dirs : src=6135 dst=6135      counts MATCH
  src=1389025561  dst=1389025561  delta=0
  difference count: 0
  dst-only entries: 0
  checking 487 of 487 files     identical: 487
  ALL CHECKS PASSED
```

Cutover `541eb15`: `immich.persistence.library.existingClaim: immich-library-nfs`. The render diff
against the previous commit is one line, the Deployment's `claimName`. ArgoCD had repointed the
(still scaled-down) Deployment by 17:51:07Z; the operator scaled it to 1 at 17:52:02Z.

```
pod immich-server-8ffb68796-6kfkx Running node6 ready=true restarts=0 data-claim=immich-library-nfs
pv behind that claim: 192.168.10.10:/mnt/tank/immich (Bound)
[Api:StorageService] Successfully verified system mount folder checks
[Api:Bootstrap] Immich Server is listening on http://[::1]:2283 [v3.3.1] [production]
```

HPA restored in `6a41fa8`. Immich was down for about 20 minutes.

What is deliberately left: `immich-library` (the Synology PVC) stays Bound as the rollback, and
the Hyper Backup task now backs up a directory that no longer changes. Both wait for the
TrueNAS → Synology copy, which is the next thing to build and comes before the archive import.

## 2026-10-11 — the "monthly" scrub was a scrub every second month

The operator noticed that no scrub ran on 2026-10-01. The task was there and enabled: 03:00 on
day 1 of the month, threshold 35 days, last scrub finished 2026-09-08 20:36.

The threshold is the cause, and the middleware's own code says how (`pool_/scrub.py` on 25.10.6):

```python
if (datetime.now() - last_scrub).total_seconds() < (threshold - 1) * 86400:
    self.logger.debug('Pool %r last scrub %r', name, last_scrub)
    return False
```

On 10-01 the last scrub was 23 days old, under the 34 required, so the run returned without
starting anything — at debug level, which is why it left no trace. The setting is upstream's
default and it is designed for upstream's default schedule: try every Sunday, actually scrub when
35 days have passed. Here the schedule had been changed to monthly and the threshold left alone,
and those two do not compose: 28 to 31 days after a scrub is never 34, so every other month is
skipped. The task's description said "Monthly scrub" the whole time.

Fixed in `group_vars/all.yml`: `truenas_scrub_threshold: 25`. The shortest gap between two 1sts
is 28 days, so every month runs, and a scheduled scrub within about three and a half weeks of a
manual one is still skipped. The role already reconciles threshold drift, so it applies on the
next converge. Without a manual scrub the next run is 2026-11-01 either way (54 days after the
last).

### 2026-10-14 — 25.10.7 is out; how much does its block-cloning fix matter here?

TrueNAS 25.10.7 is available and already downloaded (`midclt call update.status`: `new_version.version` 25.10.7,
download 100 %). Its notes include ZFS 2.3 → 2.3.9, "resolving silent read corruption after block cloning". Checked
on the box first:

```bash
zpool get -H -o name,property,value feature@block_cloning tank      # active
zpool get -H -o name,property,value bcloneused,bclonesaved,bcloneratio tank   # 16.1M / 16.1M / 2.00x
cat /sys/module/zfs/parameters/zfs_bclone_enabled                    # 1
zfs version                                                          # zfs-2.3.4-1
```

So clones exist, but only 16 MB of them. Most likely they came from one small copy job: something that calls
`copy_file_range` (coreutils `cp`, NFS 4.2 server-side COPY, or Samba server-side copy). Which one can't be told from
here.

The upstream bug:
- **The race (openzfs/zfs#18412).** A file is truncated, then `copy_file_range` writes over that range in a later
  TXG. A read then returns zeros for the first 128 K record. The reporter found the on-disk data intact.
- **The fix, in two steps.** PR #18421 (2.3.7) fixed it, but opened the opposite case: a block freed after being
  cloned could read stale cloned data. PR #18724 (2.3.9) fixes that, so 2.3.9 is the real fix and 2.3.7 or 2.3.8
  would not be.
- **Existing clones.** I found no evidence that settled clones read wrong, though that is inference; upstream does
  not say either way. There is no on-disk format change and no repair step, and ZFS cannot list affected files.

The other ZFS fixes in 25.10.7 (redacted send, zvol sync writes and the ZIL, dRAID rebuilds) don't apply to a RAIDZ2
pool with no zvols. The interim knob is `zfs_bclone_enabled=0`, which stops new clones. It isn't worth it at this
risk. Forum reports on 25.10.7 show no ZFS, NFS or SMB regression; there is one unexplained boot hang.

Decision: upgrade within days, in a planned window, because the reboot pauses every NFS consumer in the cluster.
Tracked in the README TODO.


### 2026-10-14 — snapshot space per dataset and update-available, in the collector

Two additions shipped with the Storage Box exporter; the rest of that rollout is in
`blog/blog-offsite-backup-draft.md` ("2026-10-14 — the box itself in Prometheus").

**Why.**
- A deleted folder in `tank/backup` stays on disk for 90 days through the 6-hourly snapshots, and nothing showed it.
  I found that while planning the full-size restore drill.
- The 25.10.7 update (section above) was visible only in the UI.

**The collector** (`ansible/truenas/roles/truenas-tasks/files/node-exporter-textfile.py`):
- `usedbysnapshots` is now the fifth column of the existing `zfs list -Hp -o name,used,available,referenced,usedbysnapshots -t filesystem`
  call, exported as `truenas_dataset_snapshots_used_bytes{dataset}`. The field-count check moves from 4 to 5.
- `collect_update` reads `midclt call update.status`. It exports `truenas_update_available` = 1 with label `version`
  (from `status.new_version.version`) when a release is offered, and `truenas_update_available 0` with no label when
  none is. `truenas_update_downloaded` is 1 when `update_download_progress.percent` is 100 for that version.
- Rulings. A reply with no `status` object exports nothing and counts no error: unknown is not "up to date". A
  `status` without `new_version` exports `truenas_update_available 0`. A download for another version than the
  offered one exports `truenas_update_downloaded 0`, and the metric is exported only while an update is offered.
  A failing call, or a reply that is not an object, counts one collector error, like `cloudsync.query`.
- Missing keys never raise. The code uses no syntax newer than Python 3.9.

**The harness.** The stand-in `zfs` prints exactly the columns requested, and the stand-in `midclt` answers
`update.status` in eight modes (`offered`, `none`, `other-version`, `partial`, `nostatus`, `notobject`, `fail`,
`bad`). RED against the unchanged collector: 8 failed. GREEN: 28 PASS, 0 failed, and the old collector test still
passes.

**The real-box read-only run.** I ran the collector's read paths against the box over SSH, with no write. It printed
18 `truenas_dataset_snapshots_used_bytes` lines: `tank/backup` 130,944 bytes (not zero, as expected), `tank/media`
about 48.6 GB, `tank/sync` about 7.06 GB, `tank/immich` about 92 MB, the rest 0. The update lines, as printed:

```
truenas_update_available{version="25.10.7"} 1
truenas_update_downloaded{version="25.10.7"} 1
```

with 0 errors. 25.10.7 is offered and already downloaded.

**`TrueNASUpdateAvailable`.** Severity `info`, `for: 1h`, console-only, in a new `truenas-updates` group. The
truenas rules go 16 to 17 (after the offsite-review rule's removal), and the route test pins it to `Default`.

**The two tiles.** The single pane's Health row gets a "TrueNAS update" stat. Its query is
`truenas_update_available == 1 or label_replace(truenas_update_available == 0, "version", "up to date", "job", ".*")`:
the offered version is the series' own `version` label, and the 0 sample is relabelled so the tile reads "up to
date". When `update.status` cannot be read, or its reply has a shape the collector cannot verify, the collector exports
no sample, so the tile has no series to show and falls back to its "no data" text on a grey background; "no data"
never reads as up to date. A `promtool` test pins the three PromQL cases, not Grafana's rendering; the final review
fixed the collector (only an explicit `null` `new_version` means 0) and the tile colours. The Capacity row gets a snapshot
space table (bytes and share of `truenas_dataset_used_bytes`), which is why the two timeseries there went from width
12 to 8.

**Still to come.** The metrics exist only after the operator's next `playbook.yml` run (Part B, Task 10); until then
the tile shows "no data" and the snapshot table is empty.

## 2026-10-15 — 25.10.6 → 25.10.7, in a planned window

The upgrade decided on 2026-10-14 (block-cloning fix in ZFS 2.3.9, section above). The operator ran the install;
I did the pre-flight and the checks afterwards, all read-only.

### Pre-flight (08:24Z)

```bash
ssh truenas_admin@192.168.1.25 'midclt call system.version; midclt call update.status; \
  midclt call core.get_jobs "[[\"state\",\"=\",\"RUNNING\"]]"; zpool status -x tank; \
  midclt call boot.environment.query; midclt call smb.status SESSIONS; midclt call alert.list'
```

| check | result |
|---|---|
| version, update | TrueNAS-25.10.6; 25.10.7 downloaded (100 %) |
| running jobs | none |
| pool | `tank` healthy, 56 %; `boot-pool` 1 % |
| boot environments | 25.10.5, 25.10.6 (active) — the rollback if the reported boot hang hit |
| SMB sessions | one, the Mac's Time Machine user; `tmutil status` on the Mac: `Running = 0` |
| alerts on the box | `HasUpdate` only |
| next scheduled work | 12:00 Warsaw (`tank/backup` every 6 h, `tank/sync` every 2 h); Cloud Sync 05:00/06:00 had both succeeded |

What the reboot touches in the cluster, read from the PVs and the chart values:

- three static NFS PVs, all `mountOptions: ["nfsvers=4.1","hard"]`, against `192.168.10.10`:
  `immich/immich-library-nfs` (immich-server), `media/media-data-nfs-pvc` (jellyfin, sonarr, radarr, bazarr, both
  transmissions), `keepers/keepers-data-nfs` (transmission);
- garage S3 at `192.168.1.25:30188`: Loki's object store and the Velero BSL `truenas-garage`.

With `hard` mounts the I/O blocks during the reboot and resumes afterwards rather than failing, and no import or
backup was running, so Immich was not stopped first.

### Window

| time (UTC) | evidence |
|---|---|
| 08:28:45 | first Loki ingester `failed to flush chunks ... S3: PutObject ... StatusCode: 0` |
| ~08:30 | box up (`uptime` at 08:31:35 read `up 1 min`) |
| 08:31:10 | Velero BSL validated `Unavailable` (garage not answering yet) |
| 08:31:12 | last Loki flush error |
| 08:32:16 | Velero BSL `Available` |

About two and a half minutes of garage and NFS unavailability, end to end.

### After

```
TrueNAS-25.10.7
zfs-2.3.9-1
zfs-kmod-2.3.9-1
pool 'tank' is healthy          boot-pool ONLINE 2%   tank ONLINE 56%
boot environments               25.10.5, 25.10.6, 25.10.7 (active)
update.status                   new_version: null
alert.list                      empty
services                        nfs, cifs, ssh RUNNING
apps                            syncthing, garage, node-exporter RUNNING
nfs.get_nfs4_clients            192.168.10.2, .3, .4 — minor version 1, confirmed
```

- `ansible-playbook -i inventory.yml check.yml`: ok=5 changed=0, version `TrueNAS-25.10.7`, the three NFS exports
  present.
- Every NFS consumer pod kept running with no new restarts (the transmissions' 22 are the 03:00 UTC liveness
  restart), and none logged an error, `EIO`, stale-handle or timeout line in the 12 minutes around the window.
- Loki logged no flush error after 08:31:12. At 08:34Z both ingesters' `loki_ingester_flush_queue_length` read 0 and
  each had flushed 12 chunks in the previous 3 minutes; `increase(loki_ingester_chunks_flush_failures_total[15m])`
  was 27 and 10, the same as the log lines.
- The cluster alert board held only the known set (Ceph mon disk on node5, the CNPG PDBs, nmstate `TargetDown`,
  Insights, `UpdateAvailable`, Watchdog). Nothing TrueNAS-related fired.
- The textfile collector's 08:30 run fell inside the boot, so `truenas.prom` still held the 08:25:05Z values
  (`truenas_update_available{version="25.10.7"} 1`) until the 08:35:06Z run wrote `truenas_update_available 0`,
  unlabelled, and no `truenas_update_downloaded` line. UWM Prometheus read the same at 08:35:30Z, so
  `TrueNASUpdateAvailable` is resolved.

## 2026-10-23 — `TrueNASPoolScrubOverdue` fires, as the 10-11 section predicted

`TrueNASPoolScrubOverdue` (warning) has been firing since 19:40Z. The rule is `truenas_zpool_scrub_age_seconds >
60 * 60 * 24 * 45` with `for: 1h`. UWM Prometheus at about 21:00Z:

```
truenas_zpool_scrub_age_seconds{pool="tank"}  ->  45.10 days; last scrub ended about 2026-09-08 18:41Z
```

This is the gap the 2026-10-11 section described. The 10-01 run was skipped by the old 35-day threshold, and the next
scheduled run is 2026-11-01, 54 days after the last scrub. 54 days is past 45, so the alert fires until a scrub
completes. The threshold fix (`truenas_scrub_threshold: 25`) prevents the next skip. It does not close this gap.
To clear the alert before 11-01, the operator can start a manual scrub. With threshold 25 that would make the 11-01
run skip, and 12-01 would run.

## 2026-11-09 — 25.10.8 is out; what applies here

`TrueNASUpdateAvailable` (info) has fired since 2026-11-05. The box already downloaded it (read-only):

```bash
ssh truenas_admin@192.168.1.25 'midclt call system.version; midclt call update.status'
TrueNAS-25.10.7
new_version 25.10.8, update_download_progress 100 % ("Update downloaded."); boot environments 25.10.5, 25.10.6, 25.10.7 (active)
```

The release notes from `update.status` (`new_version.release_notes`): kernel v6.12.113 with fixes for more than 1,600
upstream CVEs; dataset passphrases no longer in plain text in an internal job's arguments; NVMe over TCP large
transfers; SMB service settings with directory services; the 25.10.7 rsync regression (quoted extra options); Cloud
Sync with B2 credentials that have spaces; the TrueNAS Connect timeout; NVIDIA GPU IDs in apps. "Pre-Update Actions:
None required when updating from 25.10.7."

Against this box:

| fix | applies? |
|---|---|
| NFS server use-after-free CVEs (CVE-2026-89662, -89658, -89659, -89660, -90036, -90037, -89708) | yes: the cluster's three NFS 4.1 PVs (immich library, media, keepers) |
| NFS lock manager (CVE-2026-89485) | no: NLM is NFSv3, the PVs are `nfsvers=4.1` |
| Kerberos NFS (CVE-2026-89551, -89542) | no: `sec=sys` |
| network stack (IP fragment queues, BIG TCP, guest checksum offsets) | the general kernel network path, yes; guests, no (no VMs) |
| NVMe over TCP | no |
| dataset passphrase in job arguments | no encrypted datasets (`pool.dataset.query` encrypted = none) |
| SMB with directory services | no directory services |
| rsync quoted options | no rsync tasks (`rsynctask.query` empty) |
| Cloud Sync B2 | no: both Cloud Sync tasks use SFTP |
| TrueNAS Connect, NVIDIA | no |

So it is the kernel and its NFS-server fixes that matter here. The box is reachable only from the LAN and the backnet.

Forum reports so far (announcement thread, 2026-11-05/06) are mostly clean upgrades. One user lost the web UI and
inbound connections after **reinstalling** the garage app on 25.10.8, with bond messages on the console; here nothing
gets reinstalled, the box has no bond (`interface.query`: `eno1`, `eno2`, `enp2s0f0np0` MTU 9000, `enp2s0f1np1`, all
`PHYSICAL`), and garage is checked after the reboot anyway.

Cost is the same as 25.10.7: a reboot of about 2.5 minutes in which the hard NFS mounts block, Loki's flushes to
garage and the Velero BSL fail and recover, and the five apps (paperless, traefik, garage, syncthing, node-exporter)
restart, so the `*.homelab.sudops.pl` names are down for that time. Plan: the 2026-10-15 procedure (read-only
pre-flight, operator install, the same checks afterwards) in a quiet hour, not on a Monday evening and not inside the
Rook close-out reads.

## 2026-11-09 — 25.10.7 → 25.10.8

The operator said to go ahead the same afternoon. Pre-flight, read-only, 14:13Z (the 2026-10-15 shape):

| check | result |
|---|---|
| version, update | TrueNAS-25.10.7; 25.10.8 downloaded |
| running jobs | none |
| pool | `tank` healthy, 60 %; `boot-pool` 2 % |
| SMB sessions | one, `tm-mba`; `tmutil status` on that Mac: `Running = 0` |
| Cloud Sync | all last runs `SUCCESS` |
| next scheduled work | `tank/sync` snapshot at the next even hour, ~45 min away |
| cluster | no Velero Backup or data mover running, BSL `truenas-garage` Available, 3 Loki ingesters; NFS users: `immich-server` (library), jellyfin, sonarr, radarr, bazarr and both transmissions (media), transmission (keepers) |

`update.run` takes `dataset_name`, `resume`, `train`, `version` and `reboot` (`core.get_methods`; a job method). The
operator ran:

```bash
ssh truenas_admin@192.168.1.25 'midclt call -job update.run "{\"version\": \"25.10.8\", \"reboot\": true}"'
```

A readonly watcher (`tn-watch.sh`, scratch: box version over ssh, the Velero BSL, NFS consumer restart counts, Loki
flush errors, every 15 s) recorded:

| time (UTC) | evidence |
|---|---|
| 14:17:29 | box unreachable |
| 14:17:51 | first Loki `failed to flush` (garage) |
| 14:18:32 | Velero BSL `Unavailable` |
| 14:20:12 | middleware answers `TrueNAS-25.10.8` |
| 14:20:47 | last Loki flush error |
| 14:20:52 | garage, syncthing, node-exporter RUNNING; paperless and traefik DEPLOYING |
| 14:21:18 | Velero BSL `Available` |

About 3 m 20 s from the box dropping to garage answering, against 2.5 min for 25.10.7; the apps take about half a
minute longer than the middleware.

After (14:23Z):

```
TrueNAS-25.10.8, kernel 6.12.113-production+truenas, zfs-2.3.9-1 (unchanged)
all pools are healthy            boot-pool ONLINE 3%   tank ONLINE 60%
boot environments                25.10.5, 25.10.6, 25.10.7, 25.10.8 (active)
update.status new_version        None
alert.list                       empty
services                         cifs, nfs, ssh RUNNING
apps                             paperless, traefik, garage, syncthing, node-exporter RUNNING
nfs.get_nfs4_clients             192.168.10.2, .3, .4
```

- `ansible-playbook -i inventory.yml check.yml`: ok=5 changed=0, version `TrueNAS-25.10.8`.
- The eight NFS consumer pods kept running with no new restarts (the transmissions' 22/23/22 are the 03:00 UTC liveness
  restart), and none logged `EIO`, stale-handle or timeout lines in the 10 minutes around the window.
- Loki: no flush error after 14:20:47Z.

## 2026-11-20 — facts moved from CLAUDE.md and the README TODO

The repo-level `CLAUDE.md` and the README TODO list were trimmed on 2026-11-20. These are the facts about this topic that left them, quoted as whole sentences as they stood at commit 94f34f1 so the history stays with the topic.

### From the README TODO

**Syncthing replaces Synology Drive Client**

- **Syncthing replaces Synology Drive Client — CATALOG APP CONVERGED 2026-09-12; LAYOUT REDESIGNED 2026-09-14 (two folders) AND THE `/data` MOUNT APPLIED THE SAME DAY (`ok=66 changed=1`); PAIRING IN PROGRESS.**
- Syncthing cannot map a subfolder, so the design is now two folders — `projects` (mini `~/Documents/work/projects` ↔ MBA `~/Projects`, and mini → NAS `/data/projects` Receive Only; **the MBA and the NAS are never paired**, the mini carries the folder between them — decided 2026-09-14) nested inside `documents` (mini `~/Documents` → NAS `/data/documents`, Receive Only) with `/work/projects` in the shared ignore list as the nesting guard. `truenas_syncthing.data_mount` moved from `/data/projects` to `/data`, applied by the 2026-09-14 playbook run (the app restarted; state and device ID survived). Already on the box: `tank/sync` (`SENSITIVE`, 200 GiB quota — sized 2026-09-14: the mini's `~/Documents` is 85 GB including the projects subtree, so both folder roots together are ~79 GiB before the ignore list trims them, 2.5× headroom for 30 days of snapshots; revisit at ~120 GiB of data), `tank/apps/syncthing`, a 2-hourly/30-day snapshot task, and `ansible/truenas/files/sync-stignore-shared`.
- **Now a catalog app** (stable, `1.3.13`), deployed the way garage is. It was first built as a custom compose app without checking the catalog, which produced the loopback-healthcheck and image-only-reconcile defects found 2026-09-11 — both were fixed, then made moot by the switch.
- Verified locally before commit: the rendered values against the catalog's own schema and `app.ip_choices` (pass), the delete guard against the live `app.query` (fires — the current app is custom), and the drift check against simulated configs. **Applied 2026-09-12:** the run deleted the custom app and created the catalog app (`changed=2`), the app came up `RUNNING` with GUI health `OK`, and the next full run reported `ok=65 changed=0 failed=0` — the first converged run since 2026-09-08.
- Nextcloud was evaluated and rejected for this payload (git trees are small files over per-file HTTP, plus a database, Redis, PHP-FPM and TLS).
- **This box is a RECEIVE-ONLY peer paired with the mini only**: the Macs sync directly, and the NAS is the snapshot history that replaces Drive Client's recycle bin (with the mini asleep, MBA changes wait for it — accepted).
- **Live state on the evening of 2026-09-14 did not match yet** (read from the MBA's config and loopback REST API): the MBA had the NAS paired with first contact through a public relay and global discovery/relays/NAT still on, the NAS was offering a self-created folder with a random ID (`wcphp-qgqsp`) instead of the mini's `projects`, and the MBA's app ran from the DMG; mini ↔ MBA was correct and mid-first-sync.
- Fix list: walkthrough steps 2, 3 and 5.
- Migration order: let Drive Client finish and remove its task first, or the pairing produces the union of both trees plus `.sync-conflict-*` files.
- Closed 2026-11-21: the operator confirmed the Syncthing migration done, so the item left the README TODO.

**TrueNAS build + Synology DS418 migration**

- **TrueNAS build + Synology DS418 migration — IN FLIGHT 2026-08-25** — replacement Supermicro X11SCH-F landed (original X11SCA-F died 2026-07-30, VRM/power-sequencing, eBay-refunded); TrueNAS 25.10.8 Goldeye running since 2026-11-09 (25.10.7 from 2026-10-15; ECC kit installed, 31.3 GiB reported ECC). **On hand:** ECC kit, ConnectX-4 MRT0D + DAC, Lanberg 4U chassis, 6× HGST 4 TB.
- **Decided 2026-08-25:** vdev = 6× HGST (the ex-Ceph "age-cohort mix" branch was dead at the time because `osd.3–5` were live behind `cephfs-bulk-hdd` + the RGW-on-HDD pool — **that blocker is now GONE: the Ceph HDD teardown completed 2026-09-08 and the three HUS726040 drives are out of the nodes and on the shelf.** They are NOT candidates for `tank` (it is a fixed 6-wide RAIDZ2 and cannot absorb odd members), but they ARE cold spares for it — same model, same capacity. **Wipe the BlueStore signature before any reuse**, or Rook/ceph-volume will re-adopt them as phantom OSDs, exactly as `osd.3` was re-created 25 min after a clean purge on 2026-09-08); **no ZFS encryption** (one-way door; conflicts with unattended NUT import). Sequence: Phase A (pool → datasets → shares → snapshots/scrub/SMART → hardening → non-disruptive bulk pre-stage) proceeds now; `keepers` 50 Gi is the cutover rehearsal; Immich + media wait for the UPS (**both moved since without it: media before CephFS was retired on 2026-09-07, the Immich library on 2026-10-11 by the operator's decision**). **Pool `tank` CREATED 2026-08-28** — 6-wide RAIDZ2, `ashift=12`, **14.4 TiB avail**, ONLINE, no errors, via the gated `ansible/truenas/bootstrap-pool.sh` (member set re-derived at execution time; refuses to re-run once a pool exists). **dRAID2 evaluated and rejected the same day** — its distributed spare is worth **1.00×** at 6 children (speedup ≈ children/group-width, and a 5-wide group over 6 drives is one group), while costing 25% of usable capacity and foreclosing RAIDZ expansion into the 2 free bays; it would also have silently reversed the 2026-05-29 cold-spare-over-hot-spare decision.
- **Constraint found 2026-08-28: pod-network clients CANNOT reach `192.168.10.0/24`** — only hostNetwork/kernel paths can, so NFS is unaffected (kernel-mounted by the hostNetwork `csi-nfs-node`) but any POD talking to the NAS must use `192.168.1.25`. This is why the Velero BSL is on the frontnet. See CLAUDE.md and the vault's Storage data path note. **Burn-in COMPLETE 2026-08-28**: 4-pattern destructive `badblocks` on all 6 drives, 8 full-surface passes each (`rd=4.00 wr=4.00` from `/proc/diskstats`), ~87 TB written+verified, no throughput anomalies, zero failed units. **SMART attribute diff PASSED 2026-08-28** — zero Reallocated_Sector_Ct / Current_Pending_Sector / Offline_Uncorrectable on all six, `WORST=100`; gate cleared before pool creation. (The diff was moot in the strict sense: `Reallocated_Sector_Ct` is monotonic, so reading 0 today *requires* it to have been 0 at baseline.) **SMART is no longer a TrueNAS feature** — 25.10 Goldeye removed smartd, the `smart.*` API and the test scheduler; `truenas-tasks` now creates three **cron jobs** instead (short weekly / long monthly / a daily reader that mails only on trouble), since scheduling tests without a reader means silent failures. **Config-as-code SHIPPED 2026-08-25**: `ansible/truenas/` drives the box via **`midclt` over SSH**, not the REST API — REST is deprecated in 25.04 and **removed in TrueNAS 26** (already BETA.3), and `ansible.builtin.uri` cannot speak its JSON-RPC/WebSocket replacement, so a `uri`-based role would be a scheduled rewrite. `midclt` also needs no API key (SSH access *is* the credential) and gives honest `changed` reporting, which `uri` structurally cannot. Terraform rejected (eight single-maintainer providers, none with iX involvement, pool modelled as an opaque `topology_json` naming raw `sda`/`sdb`); `arensb.truenas` rejected (violates the all-builtin invariant, and has no pool or replication module).

**Time Machine on TrueNAS**

- **Time Machine on TrueNAS — APPLIED AND VERIFIED 2026-08-31; both Macs connected, first backups running.** Third of the four remaining TrueNAS moves; pulled to the front on 2026-08-29 on its own merits because it is the only one with a **closing window**: `casesensitivity` is a create-time ZFS property, `tank/timemachine` is still empty (191.81 KiB, 0 snapshots), and once data lands the fix is copy-out/destroy/re-create/copy-back. **What shipped:** new `ansible/truenas/roles/truenas-smb/` (global `aapl_extensions`, per-Mac users+groups, NFSv4 dataset ACLs, shares, service enablement); `casesensitivity`/`acltype`/`aclmode` added to the dataset declarations with a **fail-closed assert** in `truenas-storage` — never a reconcile, because `pool.dataset.update` accepts `casesensitivity`, silently does nothing, and returns success, which would report `ok` forever while the property stayed wrong; and `ansible/truenas/destroy-empty-dataset.sh`, a gated one-shot (dry-run default, refuses non-empty / snapshotted / child-bearing / shared / appliance-owned datasets; exercised against 5 datasets, refuses 4). **Shape:** two child datasets `tank/timemachine/{macmini,mba}` at **1000 GiB / 500 GiB**, one SMB share and one account each, parent quota raised **1 TiB → 1500 GiB** (the exact sum — the old 1 TiB would have left the MBA ~48 GiB once the mini filled, since a ZFS parent quota caps the whole subtree). `recordsize` 128K → **1M** to match the 8 MiB sparsebundle band files. Fresh backups by design (decided 2026-08-29): only version *depth* is lost, and macOS usually forces a new backup across a sparsebundle migration anyway.
- Still not a gate. **APPLIED:** `destroy-empty-dataset.sh timemachine --destroy` then `playbook.yml --ask-vault-pass` — 9 changed, 0 failed, convergence assert passed with every drift list empty. Verified live afterwards, not just from the recap: all 3 datasets `insensitive/nfsv4/restricted` at 1M recordsize with quotas 1.46T/1000G/500G; both ACLs `uid/gid 3001|3002, NFS4, trivial=False, single owner@ ALLOW FULL_CONTROL INHERIT`; both users `smb=True` + `nologin`; `aapl_extensions=True`; `cifs RUNNING enable=True`; and the generated `/etc/smb4.conf` carries `fruit:time machine = True` per share. **mDNS discovery confirmed empirically** — the MacBook Air found `mba-tm` on `truenas.local` unprompted. **The ZFS child quota propagates to the SMB client** (macOS reported `536,87 GB available` = exactly 500 GiB), which is what makes a client-side Disk Usage Limit unnecessary — macOS manages it like a dedicated disk, one ceiling, enforced where it is real. Backups are client-side ENCRYPTED (the pool is deliberately not ZFS-encrypted, and the 6 drives are ~43k-hour used pulls that will leave the building on failure).
- **SIDE EFFECT TO KNOW ABOUT: `vars/vault.yml` now exists**, so `--ask-vault-pass` is mandatory for `playbook.yml` from now on — `ansible/truenas` has lost the no-prompt property CLAUDE.md documented, and Claude can no longer run it. `check.yml` is still vault-free.
- **Still open: SMTP is unconfigured** (`alerting_unconfigured: true` every run), so nothing would tell you if a Mac silently stopped backing up.
- **Open sub-item with the same silent deadline: `tank/work` casesensitivity is undecided** — pure-SMB wants INSENSITIVE, multiprotocol wants SENSITIVE (as `tank/personal` correctly is, since immich will NFS-read it during the photo import). Deliberately not guessed; decide before anything mounts it, because the deadline is not a date, it is the first byte written.
- Full chronology + the three 25.10 schema traps found by introspection: `blog/blog-truenas-migration-draft.md` 2026-08-31.
- Re-scoped 2026-11-21 (operator): the README item keeps only the open `tank/work` casesensitivity decision. Both empty datasets, `tank/work` and `tank/personal`, were removed on 2026-09-12 (`ansible/truenas/README.md`), so the decision is due when `tank/work` is declared again.

**TrueNAS in Grafana**

- **TrueNAS in Grafana — single pane SHIPPED 2026-09-08 (phases 1 and 2; dashboard `TrueNAS — single pane` live).**
- Original framing (raised 2026-09-08, HIGH): The NAS now holds media, keepers, the pending Immich library, **Loki's chunks and Velero's backup target** (garage), and it is invisible in the cluster's Grafana. Every other subsystem — cluster, Ceph, switch, power — has a dashboard.
- **Surfaces re-surveyed on the box 2026-09-08 (this supersedes the first survey, which got netdata wrong):**
- **netdata IS running and DOES serve Prometheus — the earlier "nothing listens on :19999" was a wrong-port probe.**
- It is still the wrong source, for reasons that are durable rather than accidental: (a) localhost-bound, and un-binding it means editing `/etc/netdata/netdata.conf`, which middleware owns and rewrites — **not code-only, and it reverts on upgrade**; (b) it is **v1.37.1** (2022); (c) that same conf **deliberately disables `/proc/diskstats`, `/proc/meminfo` and `/proc/stat`**, so there is no disk IO, no memory and no CPU in it at all; (d) the naming is `netdata_<chart>_<dim>_average{chart=,family=,dimension=}` carrying **pre-averaged** values, so `rate()` is meaningless on them and no community dashboard matches. Do not reopen this without answering (c) and (d).
- Sub-item as it stood: * **`/proc/spl/kstat/zfs/` is present and rich** — `arcstats`, `abdstats`, **`zil`**, `zfetchstats`, per-pool (`tank`, `boot-pool`). That is exactly what node_exporter's `zfs` collector reads.
- Sub-item as it stood: * **`/proc/net/rpc/nfsd` is present** → node_exporter's `nfsd` collector gives NFS ops for free.
- Sub-item as it stood: * **`zpool list -H -o name,health,capacity,fragmentation` works** (`tank ONLINE 45% 1%`) — pool state needs a shell, not an API. **PHASE 1 SHIPPED AND VERIFIED LIVE 2026-09-08.** The playbook has run; `app.query` reports `node-exporter RUNNING custom=True`, it listens on `192.168.1.25:9100` (frontnet only, as designed), and the full path is proven end to end — `oc get --raw "/api/v1/namespaces/truenas-exporter/services/http:truenas-exporter:9100/proxy/metrics"` returns **683 metric families / 3,459 series**, with `node_zfs_arc_*` 147, `node_zfs_zil_*` 20, `node_nfsd_*` 90, `node_hwmon_temp_*` 112, and `node_textfile_scrape_error 0`. Counter values cross-check against direct reads on the box taken an hour earlier (ARC hits 526.9M → 529.8M, `zil_commit_count` 687,912 → 693,589), so these are live, not cached. **Prometheus ingestion confirmed too** (break-glass read, since the readonly SA has no path to the UWM Prometheus API): `up{job="truenas-exporter"} == 1`, `node_zfs_arc_size` = 25.0 GiB carrying labels `[__name__, endpoint, instance, job, namespace, service]` — i.e. the `pod`/`container` labeldrop worked and the series will not fork when the forwarder reschedules. **And the single pane is real:** a `count by (job) ({instance="truenas"})` returns **`shelly-exporter` 13** and **`truenas-exporter` 3504** — two jobs, one `instance`, so a single dashboard variable spans the box's power draw and its ZFS/NFS behaviour. Dashboard CR reports `DashboardSynchronized=True`. Mechanism, settled by reading the middleware rather than guessing: there is **no `node-exporter` in any TrueNAS catalog train** (430 apps; nearest are `netdata`, `prometheus`, `scrutiny`, `glances`, `beszel-hub`), so there is no `catalog_app` to name — but `app.create` takes `custom_app: true` + a compose payload, and the middleware's **only** validation of that payload is a literal `docker compose config` run (`middlewared/plugins/apps/custom_app_utils.py` → `compose_utils.validate_compose_config`). **No allowlist, no denylist** — `network_mode: host`, `pid: host` and the read-only rootfs bind all pass.
- Apps live on `tank/ix-apps` (data pool), so this survives OS upgrades. **Landed:** `truenas_node_exporter` in `group_vars/all.yml` + the custom-app tasks in `roles/truenas-apps/tasks/main.yml`; `components/cluster-config/truenas-exporter/` (socat forwarder + Service + ServiceMonitor, `instance="truenas"`); root-app entry at wave 5; grafana.com **1860** wired into `grafana-config`. **PHASE 2 SHIPPED 2026-09-08 — code in, playbook run is yours.**
- Plus **17 alerts** (`components/cluster-config/truenas-exporter/templates/prometheusrule.yaml`; 11 at phase 2, plus the backup and update groups since 2026-10-14) and a custom **TrueNAS — single pane** dashboard (35 panels including rows since 2026-10-14, 15 at phase 2) that puts `shelly_power_watts{instance="truenas"}` on the same page as ARC/ZIL/SMART. **Graphite/InfluxDB were evaluated and rejected, with evidence** — `reporting.exporters.exporter_schemas` offers exactly one type, `GRAPHITE` (there is no InfluxDB exporter on 25.10), and it is fed by netdata, whose shape cannot express these metrics: both pools' usage series carry **identical labels** (`chart="truenas_pool.usage"` for boot-pool AND tank, indistinguishable except by magnitude), disk temps are **one metric name per disk** with the serial baked into the name (so no `avg by (disk)`, no single alert rule), and scrub / fragmentation / snapshot age have **zero series**.
- **Two defects the collector's own test run caught, both now guarded:** (1) run as non-root, `smartctl` prints its permission error to **stdout** and exits non-zero, so the run looked clean while producing zero SMART series — hence `truenas_disk_smart_scanned` vs `truenas_disk_smart_read_ok` and the `TrueNASSmartUnreadable` alert; (2) `boot-pool`'s OS-image datasets and TrueNAS upgrade snapshots were being exported, and those snapshots are legitimately weeks old, so any "stale snapshot" alert would have fired forever on datasets that are supposed to look that way — `boot-pool` is now excluded wholesale from dataset/snapshot collection (its capacity still reaches Prometheus via `truenas_zpool_*`). **Dashboard gotcha found on first render, and it generalises to every dashboard in this repo:** Grafana's Prometheus datasource is **`thanos-querier`**, which merges PLATFORM metrics with user-workload ones — so a bare `node_*` query silently blends the three OKD nodes' node_exporter into a panel that claims to be about the NAS (the interface panel rendered `ceph-shim`, `ovs-system`, `genev_sys_6081` and `enp0s31f6` alongside TrueNAS's `eno1`/`eno2`).
- **Querying `prometheus-user-workload-0` directly does NOT reproduce this** — UWM alone returns only `job="truenas-exporter"` — so it is invisible unless you check through Grafana's own datasource. The power panel additionally needs `avg by (instance)` because the Shelly series forked before its labeldrop landed the same day.
- **CPU / load / RAM were always collected** — node_exporter ships them and grafana.com **1860** renders them in depth; they are now also on the single pane (System row) alongside scrub progress. One reading trap is documented in that panel: **ZFS ARC is not page cache**, so it counts as USED and `MemAvailable` excludes it — this box reads ~8.1 GiB available of 33.6 GiB while ~25 GiB of the gap is reclaimable ARC.
- **`autotrim` is now declared in `truenas_pool_properties` and converged by the storage role** (enabled by hand on the box 2026-09-08; code-only means it has to exist in git or the next rebuild loses it silently). **On `tank` it is a no-op** — `zpool status -t` reports `(trim unsupported)` for every vdev because all six members are spinning HUS726040ALA610s.
- **RESOLVED 2026-09-08: `tank` had NEVER been scrubbed; a manual scrub started 16:46 and finished 20:36 with 0 errors** (at 96.22% — a completed ZFS scrub does not report 100%; the gauge that parked there was fixed 2026-09-11). History of how it was missed: `pool.query` returns every `scan` field null, 11 days after the pool was created (2026-08-28). The monthly task is correct (1st, 03:00) but its 35-day threshold skipped the 09-01 run because the pool was 4 days old — and 10-01 is 34 days out, so it is likely to skip again, putting the first parity verification in **November**, ~2 months after the data landed, on a cohort of wear-matched 43k-hour drives. `TrueNASPoolNeverScrubbed` now catches this class; the one-off `midclt call pool.scrub <id> START` above was the right call. The 10-01 run was skipped too, so the threshold is now 25 days (`truenas_scrub_threshold`, 2026-10-11). The gap still makes `TrueNASPoolScrubOverdue` (45 days) fire from 2026-10-23 until the 11-01 scrub, or until a manual scrub completes.

**Three unused `nfs-truenas-*` StorageClasses + two stray PVCs (found 2026-09-09; LOW, tidy-up).**

- The other one, the Synology `keepers-data-pvc`, was removed from the keepers chart on 2026-10-11 when the operator deleted its directory; two more directories in `kubenfs` (`pvc-1e07045b-…`, `pvc-3099a28e-…`) have no PV in the cluster at all. **The bench half of this item is done (2026-09-12):** `nfs-truenas-bench`/`-bench16`, `tank/bench`/`tank/bench16` and their two NFS exports were removed on request — out of git, destroyed on the box and the classes pruned by ArgoCD, each side verified afterwards — and the harness's TrueNAS backends went with them.

**No SSH access to the OKD nodes from the workstation**

- **No SSH access to the OKD nodes from the workstation — a resilience gap, not just an inconvenience (found 2026-08-26)** — `ssh core@192.168.1.7/.8/.9` fails `Permission denied (publickey)`.
- It also removes the cheaper recovery option during the queued `node-dhcp` migration, leaving physical console (these are consumer SFF desktops, no BMC) as the sole fallback.
- That path is gone exactly when it is most needed: an API-down or kubelet-down outage, which is the documented shape of the 2026-05-12 and 2026-07-25 incidents.
- **Fix:** add `vadz_key.pub` to `spec.config.passwd.users[name=core].sshAuthorizedKeys` via a MachineConfig — note this is an MCO reroll, so **bundle it with the `node-dhcp` migration or the 4.21 upgrade**, both of which reboot the nodes anyway.

**NAS LACP / 802.3ad bonding (2× 1 Gbit)**

- **Now evidence-backed rather than speculative (2026-09-06):** the DS418 saturates one link with a single sequential client (109-113 MiB/s = 961-984 Mb/s measured on the switch), so the second link has somewhere to go for *concurrent* clients.
- Confirmed 2026-09-06 that only `ether`-named ports are free — `mktxp_interface_rate` shows `nas` at 1000 and `ether9`-`ether16` all at 0, so the second NIC is genuinely uncabled today.
- **Gate on the decision to keep or sell the DS418** — one PVC is still on `nfs-csi` (Synology `192.168.1.2:/volume1/kubenfs`): `immich/immich-library`, 500 Gi, whose TrueNAS cutover waits for the UPS (verified live 2026-09-14; media's `/data` already moved to `192.168.10.10:/mnt/tank/media`).
- That gate reason went stale on 2026-10-11, when the Immich library moved to TrueNAS (static PV `truenas-immich-library`); on 2026-11-21 the operator kept the LACP item, and the README item keeps only the keep-or-sell gate and says that the result, with its tests, goes to a blog draft.

## 2026-12-22 — 25.10.9 is out; what applies here

The TrueNAS exporter reports it offered and downloaded (`truenas_update_available{version="25.10.9"} 1`, `truenas_update_downloaded{version="25.10.9"} 1`). Released 2026-12-15. Release notes: "Pre-Update Actions: None required when updating from 25.10.8." Components: kernel 6.12.113 → 6.12.120; OpenZFS 2.3.9 and Docker 28.3.1 unchanged.

| change | applies? |
|---|---|
| CVE-2026-99362 "NFS2ROOT", heap overflow in the kernel NFS server, NFSv4.1 and 4.2 | yes: the cluster's three NFS PVs (immich library, media, keepers) are `nfsvers=4.1` |
| Samba CVE-2026-120972 (session re-auth as another user), -126983 (AES-128-GMAC nonce reuse on SMB3 multichannel binds), -120378 (winbindd crash) | the Time Machine shares, yes. GMAC signing is removed and the default becomes AES-128-CMAC / HMAC-SHA256. `ansible/truenas` sets no signing option (only `aapl_extensions`), so nothing to change in code |
| middlewared leaking pseudoterminal fds from Web Shell sessions (UI stuck at "Connecting to TrueNAS") | yes, harmless until it bites |

Forum thread (21 replies) is mostly clean upgrades. Reports worth knowing: one unexplained resilver after reboot that finished with 0 errors; a lower SMB throughput with CMAC than GMAC; one unconfirmed report of `crontab -e` entries lost on a point update. The cron jobs here are middleware `cronjob.create` entries from `roles/truenas-tasks`, which persist across updates.

Cluster-side pre-flight 2026-12-22 (readonly, exporter and Velero): pools `tank` and `boot-pool` ONLINE and healthy, `tank` 65 %, fragmentation 22 %, no scrub running (last ended 21 days ago, 0 errors); the four Cloud Sync tasks last succeeded 3.6 to 6.3 h earlier, none running; Velero BSL `truenas-garage` Available, no backup in progress, the `daily` schedule runs at 02:00 UTC.

From the workstation, SSH to the box failed: `sign_and_send_pubkey: signing failed for ECDSA-SK "…/id_yk5": invalid format`, then `Permission denied (publickey)`. Box-side reads go through the operator's terminal this time.

## 2026-12-22 — 25.10.8 → 25.10.9

Box-side pre-flight (operator's terminal): `TrueNAS-25.10.8`, 25.10.9 downloaded 100 %, no running jobs, alerts `AppUpdate` and `HasUpdate` only. The operator ran:

```bash
ssh truenas_admin@192.168.1.25 'midclt call -job update.run "{\"version\": \"25.10.9\", \"reboot\": true}"'
```

The cluster-side watcher (scratch `tn-watch.sh`, every ~17 s: the exporter through the apiserver proxy, the Velero BSL, restart counts in immich/media/keepers, Loki ingester `failed to flush` lines) recorded:

| time (UTC) | evidence |
|---|---|
| 10:10:54 | exporter unreachable |
| 10:11:11 | first Loki `failed to flush` (garage) |
| 10:11:55 | Velero BSL `Unavailable` |
| 10:13:51 | exporter answers again |
| 10:14:43 | last Loki flush errors |
| 10:15:35 | Velero BSL `Available` |

About 3 minutes from the box dropping to it answering, the same as 25.10.8. Restart counts in immich, media and keepers stayed at 0/102/51 throughout, and no NFS-consumer pod logged an I/O, stale-handle or timeout line in the 10 minutes around the window. The exporter's `truenas_update_available` still read 1 for a while afterwards: its collector had not run since the reboot.

After (operator's terminal):

```
TrueNAS-25.10.9, kernel 6.12.120-production+truenas
boot environments   25.10.5, 25.10.6, 25.10.7, 25.10.8, 25.10.9 (active)
update.status       new_version None
alert.list          AppUpdate
pool.query          tank ONLINE
apps                paperless, traefik, syncthing, garage, node-exporter RUNNING
services            cifs, nfs, ssh RUNNING
nfs.get_nfs4_clients 192.168.10.2, .3, .4
```

ArgoCD apps all Synced/Healthy and every certificate Ready afterwards. `AppUpdate` is a catalog app update offered and is unrelated to the OS update.

## 2026-12-22 — catalog app updates: syncthing, paperless, traefik, garage

After the OS update the Apps screen offered four app updates (`AppUpdate` alert). Versions from `app.query` and `app.upgrade_summary`:

| app | catalog | upstream |
|---|---|---|
| syncthing | 1.3.23 → 1.3.26 | 2.1.7 → 2.2.0 |
| paperless | 1.6.85 → 1.6.101 | paperless-ngx 3.5.1 → 3.6.2 |
| traefik | 1.0.41 → 1.0.48 | v3.7.19 → v3.8.3 |
| garage | 1.2.18 → 1.3.1 | v2.5.0 → v2.6.0 |

To see what each catalog bump changed, I diffed a sparse clone of `truenas/apps` between the commits that set each version (`git log` on each `app.yaml`):

- **syncthing, traefik:** their templates only gained `declare_risk` lines; the change is the upstream image. Syncthing 2.2.0 fixes a peer receiving block data sent to another peer and has no upgrade notes; TLS 1.3-only is in 2.2.1-rc, not here. Traefik 3.8 moves to lego v5 (v5.10.3 still reads `CF_DNS_API_TOKEN`), stops requiring recursive-nameserver propagation for DNS-01 by default, and changes TLS-options defaults, servers-transport fallback and basicAuth limits. Our routing file sets no TLS options, uses an `insecureSkipVerify` servers transport (no `tls:` block) and a non-empty htpasswd, so none of that applies.
- **paperless:** image 3.6.2, minor bumps of Postgres 18.7, Valkey 9.2.2 and Tika 3.4. The healthcheck now sends `Host: localhost`, which our `PAPERLESS_ALLOWED_HOSTS` already lists. 3.6.0 rebuilds the search index (tantivy 0.27) on first start.
- **garage:** catalog 1.3.x ("use the built in ui instead of 3rd party", truenas/apps#6763) drops the third-party web UI container on port 30186 and adds migration `remove_web`, which pops `network.web_port` and `garage.{enable_web_ui_auth,web_ui_username,web_ui_password}`. Garage v2.6.0 (57 commits since v2.5.0 on the `deuxfleurs-org/garage` mirror; the forge blocked automated reads) brings S3 fixes (ListObjects with StartAfter, ListMultipartUploads, PutObject cancellation, CopyObject quota), connection timeouts, a SQLite `journal_size_limit`, and a built-in web admin on the admin port: `/` redirects to `/ui/`, which serves embedded files, and the SPA calls `/v2/*` on the same origin with a Bearer token. No metadata migration.

The operator applied syncthing, paperless and traefik from the Apps screen. The Traefik restart cost about a minute of S3: Velero's BSL failed validation at 10:33:43Z with `dial tcp 192.168.1.25:443: connect: connection refused` and was Available again at 10:34:49Z; Loki logged one flush error at 10:33:39Z. Every `*.homelab.sudops.pl` name answered through the blackbox probe afterwards.

Garage needed code first, because our Traefik route `garage.homelab.sudops.pl` pointed at port 30186 and the role still sent the removed values. Commit `fe4aa69` (plan Opus-reviewed): the role stops generating `web_ui_password` and sending `web_ui_*` and `network.web_port`; group_vars drops `web_ui_username` and `ports.web` and points the `garage` route at the admin port 30190; the render test `tests/traefik-render.yml` expects 30190; all four catalog pins move to the new versions. `--syntax-check` and both vault-free render tests passed (`ok=21`, `ok=7`, `failed=0`).

Sequence, with the cluster-side watcher running from 10:42:48Z:

| time (UTC) | step |
|---|---|
| ~10:43 | operator: Apps → garage → Update |
| 10:43:56 | 3 Loki flush errors (garage restart); the BSL stayed Available |
| 10:44:32 | `s3` and `loki.s3` probes 403 again (anonymous, as before); `garage` 502, expected until the route moved |
| | box: garage RUNNING `v2.6.0_1.3.1`; `app.rollback_versions garage` lists `1.2.18` |
| ~10:46 | operator: `ansible-playbook -i inventory.yml playbook.yml --ask-vault-pass` → `ok=88 changed=2 failed=0` |
| 10:46:46 | `garage` probe 200 after one redirect (`/` → `/ui/`); BSL validated Available 10:46:10Z |

The new UI logs in with an admin token in the browser. The old UI sat behind htpasswd and kept the token server-side. This is not a network widening (port 30190 was already published on all interfaces, and Traefik puts TLS in front of it), but the master `admin_token` is now something a person types; a scoped token from `/v2/CreateAdminToken` is the alternative.

Rollback, if ever needed: Apps → garage → Roll Back to 1.2.18 (the stored 1.2.18 values still carry the web settings), then revert `fe4aa69` and re-run the playbook. A fresh create at 1.2.18 is impossible: the catalog keeps only its newest version.

## 2026-12-30 — 25.10.10 and four catalog app updates: what applies here

The exporter reports 25.10.10 offered and downloaded, with no Cloud Sync task running and all four last runs successful. Released 2026-12-22. The version notes list no pre-update actions and no known issues; the forum thread has 10 replies, two of them clean upgrades and no problem reports.

| change | applies? |
|---|---|
| Samba CVE-2026-125632, anonymous read of up to 8 KiB of server memory through the svcctl RPC service | yes, the Time Machine shares |
| Samba CVE-2026-135115, local unprivileged user to SYSTEM over local RPC sockets | needs a local user; the worst case is an AD domain controller, which this box is not |
| kernel 6.12.120 → 6.12.122, including CVE-2026-143152 (TCP segments coalesced after a FIN, reachable by any network peer) | yes |
| `txg_sync_thread` busy loop while a pool is suspended | only if `tank` suspends |
| Enterprise HA disk reservations, NVMe reservations, Failover form | no |

Catalog updates offered at the same time, read from the `truenas/apps` commits:

| app | catalog | upstream |
|---|---|---|
| garage | 1.3.1 → 1.3.3 | v2.6.0, unchanged |
| syncthing | 1.3.26 → 1.3.28 | 2.2.0, unchanged |
| traefik | 1.0.48 → 1.0.50 | v3.8.3, unchanged |
| paperless | 1.6.101 → 1.7.0 | 3.6.2 → 3.6.3 |

The first three only move to catalog library 2.4.0 and rename a list item in the form. Paperless also moves its Postgres and Redis settings, which needed a role change: `blog/blog-paperless-draft.md`, 2026-12-30.

## 2026-12-30 — 25.10.9 → 25.10.10

The operator ran the update with a reboot. The cluster-side watcher (exporter through the apiserver proxy, Velero BSL, restart counts, every ~15 s) started after the box had already gone down, so the start time comes from Loki:

| time (UTC) | evidence |
|---|---|
| 12:21:27 | first Loki `failed to flush` (garage) |
| 12:23:33 | watcher starts: exporter down, Velero BSL `Unavailable` |
| 12:24:36 | exporter answers again |
| 12:25:01 | last Loki flush error |
| 12:25:54 | Velero BSL `Available` |

About 3 minutes, the same as 25.10.8 and 25.10.9. Restart counts in immich, media and keepers did not move (0/2/1), no pod in the cluster was failing and every ArgoCD app stayed Synced/Healthy. The exporter's `truenas_update_available` went to 0.

After the app updates the operator ran the playbook with the new paperless role (commit `1603378`): `ok=87 changed=0 failed=0 skipped=79`, "Converged". That run also shows paperless is on catalog 1.7.0 or later, because the role stops on the older settings layout. At 12:32Z all six `*.homelab.sudops.pl` names answered with a valid certificate (paperless, garage and truenas 302, syncthing 200, s3 403 for an anonymous request, traefik 401) and the BSL had validated at 12:31:53Z.
