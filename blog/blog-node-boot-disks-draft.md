# Node boot disks (etcd, mons, container storage)

Each node boots from one SATA SSD (`sda`, ata4). That disk carries the etcd member, the node's Ceph mon store,
container images and logs, so a stall there is a control-plane event, not just a slow node. The disks are not the
same model: node4 has an Intel 730 (firmware G2010140), node5 and node6 have Dell OEM drives (firmware DAC9).
These notes record what the disks did and how it was read.

## 2026-12-21 — node4: one 12 s SATA link stall at 03:52Z

**Symptom.** The session-start sweep found two restarts outside the 03:00 transmission ones, one second apart, on
different nodes:

```
2026-12-21T03:52:42Z exit 1  cnpg-system/barman-cloud-794c5cdfc-p5jbj                      (node6)
2026-12-21T03:52:43Z exit 1  openshift-operators/openshift-gitops-operator-controller-manager-…  (node4)
```

Both logged `leader election lost`. The gitops operator's previous log:

```
E1221 03:52:41.314722 leaderelection.go:497] "Failed to update lease" err="Put \"https://172.30.0.1:443/apis/coordination.k8s.io/v1/namespaces/openshift-operators/leases/2b63967d.openshift.io?timeout=5s\": context deadline exceeded"
```

**etcd.** No leader change on any member. node4's etcd (a follower) logged `waiting for ReadIndex response took too
long, retrying` every 500 ms from 03:52:31Z, read-only ranges of 9–12 s, and then:

```
"ts":"2026-12-21T03:52:43.222269Z" "msg":"slow fdatasync" "took":"12.684725826s"
```

node5 and node6 logged nothing in that window. Read with the readonly kubeconfig:

```bash
oc -n openshift-etcd logs etcd-node4.okd.sudops.pl -c etcd --since=80h | grep 'slow fdatasync'
```

Two smaller `slow fdatasync` lines on node4 (2.1 s at 2026-12-20 16:03Z, 2.2 s at 2026-12-21 00:20Z) had no
matching kernel event (below), so they are ordinary slow syncs, not link resets.

**Kernel.** Read by the operator through the MCD pod (exec is operator-run):

```bash
oc -n openshift-machine-config-operator exec <mcd-pod-on-node4> -c machine-config-daemon -- \
  chroot /rootfs journalctl --since "2026-12-21 03:45" --until "2026-12-21 03:56" --no-pager
```

```
ata4.00: failed command: WRITE FPDMA QUEUED
ata4.00: cmd 61/90:e8:98:76:ca/1b:00:11:00:00/40 tag 29 ncq dma 3612672 ou
         res 40/00:01:00:00:00/00:00:00:00:00/00 Emask 0x10 (ATA bus error)
ata4: hard resetting link
ata4: link is slow to respond, please be patient (ready=0)
ata4: hard resetting link
ata4: SATA link up 6.0 Gbps (SStatus 133 SControl 300)
ata4.00: configured for UDMA/133
ata4: EH complete
kubenswrapper: "Failed to update lease" … kube-node-lease/leases/node4.okd.sudops.pl … context deadline exceeded
```

`ata4` is `sda`, the boot disk (`/sys/block/sda -> …/ata4/host3/…`). It is the only ata4 reset since the node
booted on 2026-11-20. Link power management is `keep_firmware_settings` on every host adapter; the
`powersave-experimental` Tuned profile sets no `alpm`, so the power tuning is not what changed the link.

**SMART**, read without exec from the `smartctl-exporter` pod through the API proxy:

```bash
oc get --raw "/api/v1/namespaces/smartctl-exporter/pods/smartctl-exporter-n5sld:9633/proxy/metrics" | grep 'device="sda"'
```

| node4 `sda` (Intel 730) | value |
|---|---|
| Power_On_Hours | 40,848 |
| Media_Wearout_Indicator / Available_Reservd_Space (normalized) | 100 / 100 |
| Reallocated, Current_Pending, Reported_Uncorrect, Program/Erase_Fail | 0 |
| CRC_Error_Count | 0 |
| SMART error log entries | 0 |
| Host / NAND writes | ~40 TiB / ~67 TiB |
| Unsafe_Shutdown_Count | 50 |

For comparison, node5 and node6 (Dell OEM, ~72,750 h) read `UDMA_CRC_Error_Count` 25 and 29, no reallocations.

**Reading.** The drive stopped answering for about 12 s and the link reset recovered it. A cable or port fault
would show as CRC errors on the drive, and there are none; there is no media damage. One event in a month of
uptime. Not acted on.

**Side observation.** node4's etcd logs far more slow-request warnings than the others (about 1,600 on 2026-12-20,
in bursts at 16:00, 20:00, 21:00 and 00:00 Z; node5 and node6 log 20–45 a day). The slow reads are mostly large
ranges (`clusterserviceversions`, `customresourcedefinitions`). Its log only reaches back to 2026-12-20 09:13Z, so
when that started is unknown. The older, different boot SSD is the obvious candidate; not proven.

**If it recurs:** another `ata4` reset on node4, or `slow fdatasync` over a few seconds, means planning a boot-disk
replacement for node4, which is a node reinstall (etcd member and mon move with it).
