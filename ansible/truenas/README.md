# TrueNAS SCALE — Ansible-managed configuration

Configuration-as-code for the TrueNAS SCALE box that replaces the Synology
DS418. Applied manually from a workstation; **not** wired into ArgoCD (the NAS
must not depend on the cluster being up).

Hardware: Supermicro X11SCH-F / Xeon E-2146G / 32 GB DDR4 ECC / 6× HGST 4 TB
(`HUS726040ALA610`) + Intel DC S3510 boot. TrueNAS 25.10.10 "Goldeye" Community (upgraded from 25.10.9 on 2026-12-30; record and procedure in `blog/blog-truenas-migration-draft.md`).

## Why `midclt`, not the REST API

This is the load-bearing design decision, so it is stated here rather than
buried in a comment.

TrueNAS exposes two management APIs:

| | Status on 25.10 | Reachable from `ansible.builtin.uri`? |
|---|---|---|
| REST `/api/v2.0/` | **Deprecated in 25.04, REMOVED in TrueNAS 26** | Yes |
| JSON-RPC 2.0 over WebSocket | Current | **No** — `uri` is HTTP-only |

REST still answers on our box (verified: `GET /api/v2.0/system/info` → `401`,
i.e. present but unauthenticated; `/api/current` → `404`), and from 25.10.1
TrueNAS raises a **daily alert** every time it is used. TrueNAS 26 is already at
BETA.3. So an `ansible.builtin.uri`-against-REST role would work today and need
a full rewrite at the next major upgrade.

`midclt` is the middleware's local CLI — the same interface the web UI drives,
over a local UNIX socket. It is indifferent to the HTTP/WebSocket transition,
it keeps us inside the repo's **all-builtin invariant** (only
`ansible.builtin.command`/`assert`/`set_fact`/`debug` are used here), and it
needs no API key at all: **SSH access is the credential.**

Rejected alternatives:

- **`arensb.truenas` collection** — actively maintained, but a third-party
  collection violates the all-builtin invariant.
- **Terraform** (`PjSalty/truenas` is the only maintained JSON-RPC provider,
  and the only one covering NUT) — introduces a new tool and a state file to a
  repo with no Terraform, and models `zpool` only as a raw `topology_json`
  escape hatch. Not worth it for one appliance.

**A job method must be called with `--job`, or its failure is invisible
(found 2026-09-11).** Some middleware methods run as jobs, and
`core.get_methods` marks them `job: true`. Without `--job`, `midclt call`
returns the job id immediately with rc 0; the job then fails where nothing
reads it, and the task reports `changed` with no error. `pool.update` did
exactly that on every run — rejecting `{"autotrim": true}` in the middleware
job log while every play reported `failed=0`. Audited the same day against
`core.get_methods`: of the mutating methods this topic calls, it was the only
job method missing `--job`. Check the flag before adding a mutating call:

```bash
midclt call core.get_methods | python3 -c 'import sys,json; print(json.load(sys.stdin)["pool.update"]["job"])'
```

**Corollary for anything OUTSIDE this topic that wants to drive the box
(added 2026-09-09).** The same wall stops a cluster-side caller. A CronJob in
`components/` — the natural shape for a `truenas-cert-sync` ported from
`synology-cert-sync` — cannot speak JSON-RPC over websocket from a shell
script either, and its three exits are all worse than they look: the
deprecated REST is a rewrite scheduled for TrueNAS 26; SSH-plus-`midclt` from
a pod puts a private key in the cluster and makes the cluster an administrator
of the NAS, inverting the dependency direction this split exists to preserve;
and a websocket client is more machinery than the chart it would be copying.
So "just write a CronJob for it" is not the cheap option it appears to be —
check `blog/blog-truenas-migration-draft.md` (2026-09-09) before assuming it.

## What this manages

| Area | Role | Idempotency |
|---|---|---|
| Datasets + `recordsize` | `truenas-storage` | query → create missing → reconcile drift |
| Timezone, NTP, alert email | `truenas-system` | singletons (`.config`/`.update`) |
| NFS exports to the OKD nodes | `truenas-shares` | matched on export path |
| SMB Time Machine targets for the Macs | `truenas-smb` | global flag + groups/users/shares matched on name; dataset ACLs on owner/acltype/ACE drift |
| Scrub, SMART cron jobs, periodic snapshots | `truenas-tasks` | scrub/snapshots on pool+dataset, SMART on cron `description` |
| Cloud Sync backup tasks (Immich → Synology and → Hetzner Storage Box, both over SFTP) | `truenas-tasks` | credential matched on `name`, task on `description`; declared fields reconciled on drift; skipped, loudly, while the vault lacks the secret |
| garage S3 app (backs the Velero BSL) | `truenas-apps` | app name; ports/bindings and `additional_options` (`s3_api.root_domain` `.s3.homelab.sudops.pl`, virtual-host buckets) reconciled; layout+key+bucket bootstrapped over the admin API |
| node_exporter custom app | `truenas-apps` | app name; compose payload reconciled on image drift (nothing on the box flags a custom app as outdated — see below) |
| Syncthing catalog app (Mac ↔ Mac sync of the projects tree, plus the mini's `~/Documents` mirror) | `truenas-apps` | app name; declared values reconciled against `app.config`; the pre-catalog custom app is deleted once, only while it is still custom |
| paperless-ngx catalog app (freelance paperwork archive) and its `paperless/*` datasets | `truenas-apps`, `truenas-storage` | app name; declared values reconciled against `app.config` (generated secrets and the first-install admin fields never re-sent); skipped, loudly, while the vault lacks the admin password |
| Traefik catalog app (TLS by name for the apps above and the TrueNAS UI), its routing file and its `apps/traefik/*` datasets | `truenas-apps`, `truenas-storage` | app name; declared values reconciled against `app.config`; routing file templated on every run; skipped, loudly, while the vault lacks the Cloudflare token |

## What it deliberately does NOT manage

Declared explicitly, because once a box is under Ansible the "code-only" rule
applies — anything not listed here is a manual action that the playbook will
not fight, and anything **added** here must never again be changed in the UI.

- **`--check` is BLIND on `playbook.yml` — do not trust `changed=0`.** Every
  mutation here is an `ansible.builtin.command` (midclt) call, and the command
  module does not support check mode, so `--check` skips all of them regardless
  of their `when:`. A when-false skip and a check-mode skip render identically.
  Verified 2026-08-28: `--check` reported `changed=0` against a fresh pool that
  was missing 8 datasets, 3 NFS exports, 3 cron jobs and 3 snapshot tasks. The
  play's `post_tasks` drift report is the answer `--check` should have given —
  read that block, not the recap.
- **Pool / vdev creation.** `pool.create` is a one-shot destructive job: run
  twice it either errors, or — against wiped disks — silently builds a new
  empty pool where the old one was. The storage role **asserts** the pool
  exists and fails loudly if not. See bootstrap below.
- **`ashift`.** Create-time-only per vdev and immutable afterwards. Note it is
  **not a `pool.create` parameter at all** — the middleware derives it from the
  disks' reported sector size, so it can only be *verified* after creation, not
  requested. 12 is correct for these 512e drives; 9 would mean rebuilding the
  pool is the only fix.
- **Network interfaces, IP, MTU.** Automating the network config of a box you
  reach *over* that network is how you lock yourself out, and TrueNAS's
  commit-then-confirm rollback does not survive an Ansible run whose connection
  has already dropped.
- **SSH hardening / 2FA / root login.** 25.10 ships root login disabled and an
  admin account already; re-asserting risks locking out the account this
  playbook connects as. `check.yml` reports it instead.
- **SMB shares for humans.** The Time Machine half of SMB **is** managed
  (`truenas-smb`, 2026-08-31): the global `aapl_extensions` flag, per-Mac
  users/groups, NFSv4 dataset ACLs and the service. The *human* file shares were
  never built, and on 2026-09-12 their two empty datasets (`tank/personal`,
  `tank/work`) were removed rather than left declared. Reviving them means
  re-declaring the datasets — with `casesensitivity` decided up front this time,
  since it is fixed at create — plus a user and group model for people rather
  than machines.
- **Syncthing's folder and device pairing.** The app, its dataset, its
  ownership and its snapshot task are all converged; the *folder* definition
  and the two device pairings (mini ↔ MacBook, mini → this box) are not. Syncthing rewrites `config.xml` at
  runtime, so a templated file would fight the container. They are recorded as
  documented state under "Syncthing" below instead. Phase 2 could converge them
  over Syncthing's own REST API with `ansible.builtin.uri` — legitimate here
  even though this topic avoids `uri` for TrueNAS itself, because that
  avoidance was about TrueNAS's REST API being removed in 26, and Syncthing's
  is stable. It needs an API key in the vault.
- **`config.save`.** TrueNAS's config export is DR, not IaC: a SQLite DB inside
  a tar that cannot be diffed, reviewed, or partially applied, and restoring it
  reboots the box. With `secretseed: true` it decrypts every stored credential,
  so it can never live in this repo; without the seed it silently resets every
  password. It belongs as a scheduled **off-box** artifact — the complement to
  this topic for the things that cannot be expressed declaratively at all
  (`pwenc_secret`, API keys, SSH host keys). It does not carry the pool.
- **NUT / UPS.** Lands when the CyberPower CP1600 does. The tooling path is
  already reserved as the `apps` dataset — `/root` and `/etc` do **not** survive
  TrueNAS updates, so it has to live on the pool.

## Bootstrap (one-time)

0. **SMART is not a TrueNAS feature any more.** 25.10 "Goldeye" removed smartd,
   the `smart.*` API and the test scheduler. A fresh install tests nothing and
   reads nothing. `truenas-tasks` therefore creates three **cron jobs** (short
   weekly, long monthly, and a daily reader that mails only on trouble) — see
   `truenas_smart_cronjobs` in `group_vars/all.yml`. Do not go looking for the
   SMART page in the UI; it is gone.

1. **Burn in every drive before trusting it.** SMART baseline → destructive
   `badblocks -wsv -b 4096` → SMART long → diff against the baseline. Any growth
   in `Reallocated_Sector_Ct`, `Current_Pending_Sector` or
   `Offline_Uncorrectable` means the drive does not go in the pool. On used
   datacenter pulls also confirm no DDF firmware-RAID superblocks first
   (`wipefs -n /dev/sdX`, expect empty).

2. **Create the pool** — one 6-wide **RAIDZ2** vdev named `tank`, leaving 2
   bays free as `zfs send | recv` runway (a RAIDZ vdev's width can never
   shrink). Use the committed script, not the UI and not a pasted disk list:

   ```bash
   cd ansible/truenas
   ./bootstrap-pool.sh            # dry run: prints the gate result + payload
   ./bootstrap-pool.sh --create   # apply, then verify
   ```

   The member set is re-derived **at execution time** and gated on model, count,
   "not already in a pool", and "not in `boot.get_disks`" — because SATA
   enumeration is not stable across reboots and the boot device is also SATA, so
   a disk list captured today can name the boot disk tomorrow. Any mismatch
   aborts with exit 1 before `pool.create` is reached.

3. **Create the vault file** with SMTP credentials for alert email:
   ```bash
   cd ansible/truenas
   cp vars/vault.yml.example vars/vault.yml
   ansible-vault encrypt vars/vault.yml     # or: ansible-vault create vars/vault.yml
   ```

4. **Dry-run the read path** (no vault needed):
   ```bash
   ansible-playbook -i inventory.yml check.yml
   ```

5. **Converge:**
   ```bash
   ansible-playbook -i inventory.yml playbook.yml --ask-vault-pass
   ```

6. **Send a test alert email from the UI** and confirm it arrives. An unverified
   alert path is the same as no alert path — and on a drive cohort where all
   six disks are within 1% of the same power-on hours, alerting is the control.

## Create-time-only dataset properties

Three ZFS properties are fixed when a dataset is created and can never be
changed: **`casesensitivity`** above all, plus the practical starting state of
`acltype` / `aclmode`. There is no `zfs set`, no rename-in-place, no workaround.

Everything else in this repo reconciles. These cannot, and pretending otherwise
is the dangerous option: `pool.dataset.update` **accepts** `casesensitivity`,
silently does nothing, and returns success — so a "reconcile" task would report
`ok` forever while the property stayed wrong. `truenas-storage` therefore
**asserts** them and fails the run, naming the drifted datasets.

The only remedy is destroy + re-create, which is a separate gated one-shot
because it is irreversible:

```bash
cd ansible/truenas
./destroy-empty-dataset.sh timemachine              # dry run: prints the gate
./destroy-empty-dataset.sh timemachine --destroy    # actually destroy
ansible-playbook -i inventory.yml playbook.yml      # re-create from group_vars
```

The script only ever **destroys**; re-creation belongs to the playbook, which
already knows every declared property. A script that also created would be a
second definition of the same datasets, free to drift from `group_vars`.

Its gate is re-derived on the box at execution time and refuses a dataset that
is not empty, has any snapshot, has any child dataset, is referenced by an SMB
or NFS share, does not exist, or is appliance-owned (`.system`, `ix-apps`). It
reports *every* reason it refused, not just the first.

**The deadline is not a date, it is the first byte written.** While a dataset is
empty this costs nothing; once data lands the fix is copy-out / destroy /
re-create / copy-back. `tank/work` used to be the standing example — empty, with
`casesensitivity` never decided — until it was removed on 2026-09-12 along with
`tank/personal`. No dataset on the pool carries an undecided one today.

`tank/sync` (2026-09-09) is the counter-example: it was created `SENSITIVE`
deliberately, and it could be decided precisely because nothing will ever mount
it over SMB. Its only writer is Syncthing on the Linux side, receiving from the
Mac mini trees that live on case-**insensitive** APFS volumes (the MacBook's
too, since they reach here through the mini), so a pair of names differing only
by case cannot arrive and `SENSITIVE` has nothing to collide. Note what this did *not*
do: the Syncthing work deliberately landed on its own dataset rather than in
`tank/work`, so it never forced that dataset's open decision — which is also why
removing `tank/work` later cost nothing.

## Time Machine

Two Macs, one dataset each, one SMB share each, one account each:

| | `tank/timemachine/macmini` | `tank/timemachine/mba` |
|---|---|---|
| share | `macmini-tm` | `mba-tm` |
| account | `tm-macmini` (uid 3001) | `tm-mba` (uid 3002) |
| quota | 1000 GiB | 500 GiB |

with `tank/timemachine` itself carrying a 1500 GiB parent quota — the exact sum,
so it caps the tree without ever binding before a child's own quota does.

Three things about this that are not obvious:

- **`aapl_extensions` must be enabled globally before any share is created.**
  `sharing.smb.create` with `purpose: TIMEMACHINE_SHARE` is rejected while it is
  false, and the error names the share rather than the missing global. The role
  orders itself around this.
- **TrueNAS 25.10 replaced the per-share feature booleans** (`timemachine: true`,
  `vfsobjects`, …) with a single `purpose` enum plus a discriminated `options`
  object. Every pre-25.10 guide sets fields that no longer exist here. `purpose`
  must additionally appear *inside* `options` — it is the union discriminator
  and is `required` there, and the branch is `additionalProperties: false`.
- **`vuid` is pinned, not generated.** It is the Time Machine volume UUID
  advertised over mDNS; passing null makes the middleware mint a new one, which
  would hand the Mac a different volume identity after any future run and invite
  "Time Machine must create a new backup". The literal UUIDs in `group_vars` are
  identifiers, not secrets.

Deliberate non-defaults: `auto_snapshot: false` (Time Machine already keeps its
own version history, and snapshots would pin the rewritten 8 MiB bands against a
hard quota), `auto_dataset_creation: false` (auto-created children inherit no
quota, so one Mac could eat the other's space), `timemachine_quota: 0` (the ZFS
quota is the real ceiling; the SMB value only lies to the client about disk size,
and two ceilings that can disagree is worse than one).

## Syncthing

Replaces Synology Drive Client, which did two jobs here: mirror the Mac mini's
whole `~/Documents` to the NAS (`/mydrive`), and two-way sync the MacBook Air's
`~/projects` with the server subfolder `/mydrive/work/projects` — so a MacBook
change reached the mini at `~/Documents/work/projects` through the NAS. Drive
Client could map a server subfolder to a local folder; Syncthing has no subtree
mapping, a folder is a folder on every member. Hence **two Syncthing folders**:
`projects` (both Macs plus this box) nested inside `documents` (the mini plus
this box), with one ignore line that keeps the nest from being indexed twice.
**Two pairings, not three:** the mini pairs with the MacBook and with this box;
the MacBook and this box never pair with each other. The mini carries
`projects` between them (decided 2026-09-14).

| | |
|---|---|
| app | `syncthing` — **catalog** app, stable train, `1.3.23` (a custom compose app from 2026-09-09 to 09-11) |
| GUI | `http://192.168.1.25:8384/` — a password is required, set at first login |
| sync | `tcp://192.168.1.25:22000`, `quic://192.168.1.25:22000` |
| data | `tank/sync` → `/data` in the container; folder roots `/data/documents` and `/data/projects` (was `/data/projects` alone until 2026-09-14) |
| state | `tank/apps/syncthing` → `/var/syncthing` (Syncthing keeps it under `config/`) |
| snapshots | every 2 h, kept 30 days |
| this node's folder type | **Receive Only** |

**The two Macs peer directly; this box is not load-bearing for the sync
itself.** It is paired with the mini only, so it is the snapshot host and
nothing else: a MacBook change reaches it only once the mini has it, and while
the mini is asleep the MacBook's changes stay on the MacBook (and in `git
push`). That is the accepted cost of keeping the MacBook paired with a single
machine. Two-way sync propagates a deletion to every peer within seconds, so
the ZFS task on `tank/sync` is the entirety of the recycle bin Drive Client
used to provide. That is the reason this node exists in the mesh at all.

**Why a catalog app.** This topic's rule is custom only when no TrueNAS train
ships the app — node_exporter is custom for exactly that reason, garage is not.
Syncthing is in the stable train. It was first built as a custom compose app
without checking, and both defects its first run found came from that: pinning
the GUI inside Syncthing broke the image's own loopback healthcheck, and the
custom app only reconciled on image drift. iX now maintains the compose and the
healthcheck, and TrueNAS tracks upgrades. **The one cost:** iX's template
hardcodes `SYS_ADMIN` and sets `PCAP` so the syncthing binary holds
`cap_sys_admin`, for ownership-sync features this mirror does not use. No value
turns it off.

**Published ports on all interfaces, not host networking.** The template
publishes ports only when `host_network` is false. Binding them to the frontnet
alone is not possible: `app.ip_choices` here offers `0.0.0.0`, `::` and
`192.168.10.10` — the mgmt address `192.168.1.25` is not among them, the same
limit garage hit. So the GUI and sync port also answer on the storage backnet,
whose only members are the three OKD nodes' host stacks (pods cannot route
there); the GUI password is what closes that. And local discovery cannot find
this node — the broadcast does not cross the docker bridge and 21027 is not
published — so the mini adds it **by address** (the only Mac that adds it at all).

**Upgrades** work the way garage's do: TrueNAS shows `upgrade_available` and
the Apps screen applies it. `truenas_syncthing.version` is read only at create,
so after an upgrade the declaration goes stale until it is bumped by hand (all
four catalog pins were refreshed that way on 2026-12-22). Garage catalog 1.3.x
(v2.6.0) dropped the third-party web UI container (port 30186, `web_ui_*`
values) for garage's built-in web admin on the admin port, so the role no longer
sends those values. The built-in UI asks the browser for an admin token, where
the old one sat behind htpasswd and kept the token server-side; a scoped token
from the admin API's `/v2/CreateAdminToken` avoids typing the master
`admin_token`.

**The custom app was replaced in place** on the first playbook run after the
switch (2026-09-12): a one-shot task, since removed from the role, deleted the
app while it was still a custom app and the role then created the catalog one.
Nothing had been paired, so nothing was lost, and both datasets and their
snapshots were untouched. The device ID regenerated, because the catalog app
mounts the dataset at `/var/syncthing` and Syncthing keeps its state under
`config/`; the `config.xml`, keys and database at the dataset root are left over
from the custom app and unused.

### One-time pairing

Not converged by Ansible (see "What it deliberately does NOT manage"). Do this
once, then record the device IDs in the table below.

0. **Let Drive Client finish first, then stop it.** If the two Macs' trees are
   not already identical when Syncthing pairs them, you get the *union* of both
   plus a scattering of `.sync-conflict-*` files. Confirm Drive Client shows
   both Macs in sync, then remove its sync task before continuing.
1. **This box first**, at `http://192.168.1.25:8384/`: set a GUI user and
   password, then under Settings → Connections turn **off** global discovery,
   relaying and NAT traversal.
2. **Both Macs:** `brew install --cask syncthing-app` — the Syncthing project's
   macOS app, not the Homebrew formula. On 2026-09-11 this laptop blocked
   ad-hoc-signed binaries, which Homebrew-built formulae are, from every LAN
   address; a Syncthing that cannot reach `192.168.1.x` pairs with nothing. The
   app asks for local network access like any Mac app — allow it. If it came
   from the DMG rather than the cask, drag it to `/Applications` before the
   first launch: on 2026-09-14 the MacBook's copy was running from the mounted
   image at `/Volumes/Syncthing/`, which is gone after an eject or a reboot.
   Then turn the same three settings off in each Mac's GUI. Local discovery
   stays on — it is how the two Macs find each other. With global discovery
   and relays left on, the MacBook's first contact with this box on 2026-09-14
   went through a public relay (`relay-client`, `lan=false`) before the LAN
   path won; that is what the LAN-only rule exists to prevent.
3. **On the Mac mini only**, add this box as a device with addresses
   `tcp://192.168.1.25:22000, quic://192.168.1.25:22000`. Left as `dynamic` it
   is never found, because it cannot be discovered. The MacBook does not add
   this box and this box does not add the MacBook; the two Macs add each other
   (local discovery finds them). If a MacBook ↔ this-box pairing exists from an
   earlier attempt, remove the device on both sides — this box keeps dialling
   a paired MacBook otherwise.
4. **Ignore lists first, on every member, before any folder is added.** Copy
   `files/sync-stignore-shared` to `.stignore-shared` in each folder root —
   `~/Documents` and `~/Documents/work/projects` on the mini, `~/Projects` on
   the MacBook — and next to it a `.stignore` holding the single line
   `#include .stignore-shared`. Syncthing does not sync `.stignore` itself,
   which is exactly why the real list lives in an included file that *is*
   synced; otherwise the members drift on what they ignore. The shared list
   carries `/work/projects`, the nesting guard: it only matches inside
   `documents`, and without it the mini indexes the projects subtree twice.
   Order matters because Syncthing reads `.stignore` at add time and scans at
   once — add first and the first pass indexes every `node_modules` and `.venv`.
5. **`projects`, from the Mac mini:** add `~/Documents/work/projects` as a
   folder, ID `projects`, type **Send & Receive**, share it with the MacBook and
   with this box. On this box accept it at `/data/projects`, type
   **Receive Only** — the step that keeps the NAS from becoming a third writer;
   it is not a default. On the MacBook accept it at `~/Projects`, type
   **Send & Receive**. Both Mac paths are where Drive Client already had the
   tree, so nothing moves. The MacBook and this box are both members of the
   folder without being paired with each other: each sees only the mini, and
   the mini relays the folder between them. On this box the MacBook never
   appears in the device list, and that is correct. **Accept the mini's offer;
   do not create the folder here.** A folder added on this box gets a random
   ID (`wcphp-qgqsp` labelled "Projects" on 2026-09-14) and never syncs with
   the Macs' `projects`, however it is labelled — the Macs log it as
   `Unexpected folder ID in ClusterConfig` and ignore it.
6. **`documents`, from the Mac mini:** add `~/Documents` as a folder, ID
   `documents`, type **Send & Receive**, share it with this box only, accept
   here at `/data/documents`, **Receive Only**. The MacBook is not a member; it
   never had the whole tree. Two things on the mini before this one: iCloud's
   "Desktop & Documents Folders" must be **off** (Syncthing would sync evicted
   placeholders), and the Syncthing app needs the Files and Folders permission
   for Documents when macOS asks.
7. This box's GUI now shows both folders as Receive Only with their `.stfolder`
   markers created by Syncthing itself under `/data`; nothing else is created
   here by hand.

### Folder settings, per node

Only two rows are non-defaults; everything else is listed so the GUI is not
read as a list of things to tune. Drive Client's "two-way sync" is Send &
Receive on the Macs; its "advanced consistency check" is what Syncthing always
does (block hashing); its recycle bin is the ZFS snapshot task.

| setting | Macs | this box | why |
|---|---|---|---|
| Folder ID | set once on the mini, arrives with the share | accept, do not type | must be identical on all three |
| Folder path | `projects`: `~/Documents/work/projects` (mini), `~/Projects` (MacBook); `documents`: `~/Documents` (mini) | `/data/projects`, `/data/documents` | one dataset (`tank/sync`) with two folder roots under the `/data` mount; the 2-hourly snapshots and the 200 GiB quota cover both trees together, as the Synology recycle bin did |
| Folder type | Send & Receive | **Receive Only** | the NAS must never become a third writer |
| File versioning | none | none | Time Machine on the Macs; the 2-hourly/30-day snapshots here |
| Ignore patterns | `#include .stignore-shared` | same | see step 7 |
| Watch for changes | on | off | nothing legitimately changes here locally; inotify on a 200 GiB small-file tree hits the container's watch limit for no benefit. The hourly rescan still catches — and reverts — anything written by hand |
| Full rescan interval | 3600 | 3600 | default; the tree is metadata-bound, an hourly pass is cheap |
| Ignore permissions | off | **on** | the dataset is POSIX, written as uid 568; macOS modes mean nothing here and would only generate permission-change noise. Executable bits still travel Mac to Mac: the index entry carries the announcing Mac's mode, this box just stores the data |
| Sync / send ownership, xattrs | off | off | single user; the `SYS_ADMIN` the template grants exists for these and stays unused |
| Block indexing | on | on | default |
| Minimum free disk space | 1 % | 1 % | default; the dataset quota is the real ceiling |

A folder created here for testing (any path under `/data`) is removed
from the GUI, and its leftover directory then shows on the real Receive Only
folder as local changes — clear it with the folder's **Revert Local Changes**
button, not by hand.

| node | device ID |
|---|---|
| mac mini | _fill in once paired_ |
| macbook air | _fill in once paired_ |
| truenas | _fill in once paired_ |

### Rules nothing enforces

- **Never write into `/mnt/tank/sync` by hand.** Receive-only reverts it on the
  next scan. It is not a share and is deliberately not exported over NFS or SMB.
- **Do not have the same repo open and being written on both Macs at once.**
  Syncthing writes `.sync-conflict-*` files, and inside `.git` those are
  genuinely unpleasant to unpick. This is the same rule Drive Client silently
  needed; it is behavioural, and no setting substitutes for it.
- **`.git` is synced on purpose.** Ignoring it would leave the peers sharing a
  working tree with no branch and no history, and would make this node useless
  as a restore source.
- **The MacBook and this box are never paired.** Two pairings exist, both with
  the mini. Adding this box on the MacBook, or the MacBook here, makes a third
  path for the same folder and reintroduces exactly the mesh this decision
  removed. Consequence to accept: with the mini asleep, MacBook changes reach
  this box's snapshots only after the mini wakes.
- **LAN-only.** Global discovery and relays stay off: the MacBook does not sync
  while away, and `git push` covers tracked work in the meantime. Turning them
  on would route traffic through third-party relays; the alternative is a real
  overlay network, which the homelab does not have.
- **No offsite.** Tracked content is on GitHub; the untracked half lives on two
  Macs and this box, all one site.

## Paperless

paperless-ngx 3.6.3 as the community-train catalog app `paperless-ngx` (app `paperless`, catalog version `1.7.0`; the catalog offers only its newest version, so bump the pin before a fresh create),
declared in `truenas_paperless` (`group_vars/all.yml`) and deployed by `roles/truenas-apps`. Design record and
chronology: `blog/blog-paperless-draft.md`.

| What | Value |
|---|---|
| UI | `https://paperless.homelab.sudops.pl` (Traefik, below) and the plain fallback `http://192.168.1.25:30070/` (all interfaces, so also on the storage backnet, as garage and Syncthing). `PAPERLESS_URL` is the HTTPS name, `PAPERLESS_ALLOWED_HOSTS` lists it plus `192.168.1.25`, `127.0.0.1` and `localhost` (since paperless 3.5.0 a set URL alone narrows the allowed hosts to its name and `localhost`, which fails the catalog's `127.0.0.1` healthcheck and the plain port), and `PAPERLESS_PROXY_SSL_HEADER` is `["HTTP_X_FORWARDED_PROTO", "https"]`, without which login through the name fails with `403 CSRF verification failed`; the plain port still works (same-origin check). `bin/paperless-costs` defaults to the HTTPS name |
| Database | the app's own Postgres 18 container, never SQLite; Valkey broker; Tika/Gotenberg off; in-app trash off |
| Datasets | `tank/paperless` (parent) with `data`, `media`, `consume`, `postgres` (16K) and `export`; all `host_path`. `consume` exists only because the app requires it: documents go in through the UI |
| Run as | uid/gid **1000**, the image's own `paperless` user, not the `apps` account (568): any other value makes the image's init `usermod --uid` the whole home on every container recreate, over 30 minutes on this HDD-backed Docker storage (2026-11-06). `data`, `media`, `consume` and `export` are owned 1000:1000 |
| Ownership | the role chowns `data`, `media`, `consume`, `export` to 568:568; `postgres` is fixed by the catalog's `auto_permissions` |
| Export mount | `paperless/export` at `/paperless/export` in the container (`additional_storage`) |
| OCR / dates | `PAPERLESS_OCR_LANGUAGES=pol`, `PAPERLESS_OCR_LANGUAGE=pol+eng`; `PAPERLESS_OCR_USER_ARGS={"tesseract_thresholding": 2}` (Sauvola binarisation: the default global threshold lost almost all text on phone photos with uneven light, 48 words against 173 on the same page); `PAPERLESS_OCR_CLEAN=none`; OCR mode stays the default `auto`; `PAPERLESS_DATE_PARSER_LANGUAGES=pl+en`; Actions -> Reprocess re-OCRs documents consumed before; `PAPERLESS_SEARCH_LANGUAGE` stays unset (no Polish stemmer; a bad value fails startup) |
| File layout | `PAPERLESS_FILENAME_FORMAT` is `!unsafe` so Ansible does not render paperless's own `{{ ... }}` placeholders |

- **Secrets.** `postgres.password`, `redis.password` and `paperless.secret_key` are generated on the box at create time (garage
  pattern) and never stored. The admin password is the vault variable `truenas_paperless_admin_password`
  (`vars/vault.yml.example`). **It is first-install only**: `admin_user`, `admin_mail` and `admin_password` are
  immutable in the catalog schema, the update path never sends them, and a later password change happens in paperless.
  If the vault lacks the variable and the app is absent, the role skips the create and says so on every run.
- **Reconcile.** The role compares run_as, port, every storage path, the environment and the trash/Tika/Postgres
  values against `app.config`; on drift it sends `app.update` with the live `postgres` and `paperless` dicts merged
  with the declared ones, minus `secret_key` and the three admin keys, so the generated secrets survive. Catalog 1.7.0
  moved the Postgres and Redis settings into their own sections; against an older app the role stops at "Refuse to
  update a paperless app", so update the app from the Apps screen first. A failure shows its reason through `core.get_jobs`.
- **AI is environment-only.** `truenas_paperless_ai_enabled` (`true` since 2026-11-06) adds the seven `PAPERLESS_AI_*`
  settings (Ollama on `192.168.1.3`). Prerequisites on the Mac mini, by hand: `launchctl setenv OLLAMA_HOST
  0.0.0.0:11434` and an Ollama restart (it listens on localhost otherwise), `ollama pull gemma4:26b` and `ollama pull
  bge-m3`, the MikroTik DHCP reservation for `192.168.1.3`, and `macmini/ollama-think-proxy/install.sh`. Paperless
  talks to that proxy on `:11435`, not to Ollama: it sets `"think": false` on chat calls, which paperless 3.4.2 cannot
  do and which cuts a suggestion from ~20 s to ~5 s on gemma4 (`macmini/ollama-think-proxy/README.md`). Check from the
  box: `ssh truenas_admin@192.168.1.25 "curl -s http://192.168.1.3:11435/api/tags" | jq -r ".models[].name"` lists
  both (through the proxy, which passes `/api/tags` through).
  Never set the AI values in the paperless admin UI: a UI value silently overrides the
  environment. The render test is `ansible-playbook -i localhost, -c local tests/paperless-render.yml` (once more
  with `-e truenas_paperless_ai_enabled=true`).

### Document model

Paperless data, created by hand in the UI (no code path manages it); the export carries it, so a restore brings it
back and this list is for a rebuild from scratch. Decided 2026-11-05/06 (`blog/blog-paperless-draft.md`).

| Object | Values |
|---|---|
| Document types | Bill (household charge without your NIP, even when titled "Faktura"), Invoice (received) (your NIP as the buyer: what the accountant books), Invoice (issued) (you are the seller), Receipt (proof of purchase that is not an invoice), Tax document (tax office, ZUS, tax registers and returns, tax and ZUS payments). Decide in that reverse order: tax, issued, your NIP, household, anything else |
| Tags | `Category` with one child per cost category (exactly one on every expense; household ones too: electricity, water, mortgage, insurance, …; `taxes` and `zus` only on tax and ZUS payment confirmations); `Scope` with children `JDG` (the business) and `Home` (the household), exactly one on every expense; `Tax` with children `PIT` (income tax, ryczałt included), `VAT`, `ZUS`, `Other` (CEIDG, certificates, powers of attorney, local taxes), one per tax document; the inbox tag (assigned to every new document, removed at review). Parents match `None`, children `Automatic` |
| Custom fields | `Amount`: Monetary, default currency PLN; on expenses the amount paid, on issued invoices the gross amount in the invoice's currency, on tax and ZUS payment confirmations the amount paid (operator 2026-11-06: tax payments count in the totals); never on returns, UPOs, registers or letters, so nothing counts twice. `Period`: Date, the first day of the month the document belongs to (a January invoice dated in February, a January VAT return filed in February or its payment made in February; 01/01 of the tax year for an annual return) |
| Correspondents | who issued the document (the client, on issued invoices; the payee, `Urząd Skarbowy` or `ZUS`, on a payment confirmation); companies match "Exact" on their NIP; `Urząd Skarbowy` (one for every tax-office and Ministry of Finance document) matches "Exact" `Urząd Skarbowy`, `ZUS` matches "Exact" `Zakład Ubezpieczeń Społecznych`, both case-insensitive. Never match on your own NIP: it is on UPOs and on every invoice you issue or receive |
| Saved views | Inbox; Expenses by month; Issued invoices by month; No category; Expense without Amount; Tax documents by year |

`bin/paperless-costs` prints one month × category table per currency and scope (`JDG`, `Home`). The month is
`Period` when set, else the document's date; "Invoice (issued)" documents are never counted as costs; an expense
without exactly one `Category` and one `Scope` tag is listed as excluded.

### Restore

From the export, into a throwaway app next to the live one: `tests/paperless-restore/README.md` (`create-app.sh`
builds the `paperless-restore` app on port 30071 with the export mounted read-only at `/restore`,
`document_importer /restore` inside it, `compare.sh` checks document count and `original_checksum` sets against
the live API, then `app.delete … remove_ix_volumes`). A real restore uses the same importer against a fresh app; the
Synology and Storage Box copies hold the same files as `tank/paperless/export`.

### Nightly export

`paperless-export.py` (`roles/truenas-tasks/files/`, installed to `/mnt/tank/monitoring/bin/` next to the textfile
collector) is run by the root cron job `paperless export (managed by ansible/truenas)` at **04:15**
(`truenas_paperless_export`). It finds the one container labelled `com.docker.compose.project=ix-paperless` and
`com.docker.compose.service=paperless`, runs `document_exporter /paperless/export -d --no-progress-bar` in it (no
`-u`: the image drops to the run_as uid 1000 itself, so the files are owned like the dataset), counts the
`documents.document` records in `manifest.json` and writes `paperless-export.prom` into the textfile directory
(`truenas_paperless_export_last_success_timestamp_seconds`, `truenas_paperless_export_documents`) through a temp file
and `os.replace`. It is silent on success; on failure it prints one line to stderr, exits non-zero and leaves the
previous `.prom` file in place, and TrueNAS mails the stderr. `TrueNASPaperlessExportStale` (warning 36 h, critical
72 h, plus an absent-series rule) is in `components/cluster-config/truenas-exporter/templates/prometheusrule.yaml`.
Tests: `python3 -m unittest ansible/truenas/tests/test_paperless_export.py -v` (a fake `docker` on `--docker`; no
Docker needed). `tank/paperless` also has a recursive snapshot task (every 6 h, 90 days).

## Traefik

Traefik v3.7.19 as the community-train catalog app `traefik` (catalog version `1.0.41`; the catalog offers only its
newest version, so bump the pin before a fresh create), declared in `truenas_traefik` and the computed
`truenas_traefik_*` variables below it (`group_vars/all.yml`), deployed by `roles/truenas-apps`. It terminates TLS on
80/443 for the apps on this box with one Let's Encrypt wildcard that it orders and renews itself through Cloudflare
DNS-01. The names are A records on Technitium (`ansible/technitium`, `homelab_records`), LAN only. Design record and
chronology: `blog/blog-truenas-https-draft.md`.

| Name | Backend |
|---|---|
| `https://paperless.homelab.sudops.pl` | paperless `http://192.168.1.25:30070` |
| `https://syncthing.homelab.sudops.pl` | Syncthing UI `http://192.168.1.25:8384` |
| `https://garage.homelab.sudops.pl` | garage's built-in web admin on the admin port `http://192.168.1.25:30190` (`/` redirects to `/ui/`; log in with an admin token) |
| `https://s3.homelab.sudops.pl`, `https://<bucket>.s3.homelab.sudops.pl` | garage S3 `http://192.168.1.25:30188` (path style and virtual-host style) |
| `https://truenas.homelab.sudops.pl` | the TrueNAS UI `https://192.168.1.25:8443` (self-signed; verification is skipped for this backend only) |
| `https://traefik.homelab.sudops.pl` | Traefik's own dashboard (`api@internal`), basic auth |

- **The fallbacks stay.** The plain-HTTP app ports (`:30070`, `:8384`, `:30188`, `:30190`) stay published (operator
  decision), and the TrueNAS UI answers directly on `https://192.168.1.25:8443` (and `http://192.168.1.25:8080`):
  `truenas-system` moves it off 80/443 (`truenas_ui_ports`) before `truenas-apps` runs, so Traefik can bind them. The
  proxy is never the only way into the UI. If Traefik is down, use the ports.
- **Certificate.** `*.homelab.sudops.pl` with the SAN `*.s3.homelab.sudops.pl` (Loki's virtual-host buckets), declared
  once on the `websecure` entry point; the routers carry no `tls` key, so every name gets the wildcard by SNI. The
  resolver is `truenas_traefik_acme_resolver`: `le` (Let's Encrypt production) since run #2; `lestaging` (staging,
  browsers warn) was used for the first order and is the way back. Only the active
  resolver is declared, because a defined but unused one would still renew its stored certificate. DNS-01 uses the `cloudflare` provider with a token of its own (never cert-manager's), passed as
  the env var `CF_DNS_API_TOKEN`; the propagation check asks `1.1.1.1` and `8.8.8.8`, because `homelab.sudops.pl` is
  authoritative on Technitium inside the LAN.
- **Renewal.** Traefik renews by itself before expiry and keeps the ACME account key and the certificate in
  `/mnt/tank/apps/traefik/acme/<resolver>-acme.json` (the catalog sets `acme.storage` itself). No copy step exists,
  so none can break. That file holds private keys: list it (`ls -ln`), never read or copy it. Losing it means a fresh
  order at the next start, and production allows five duplicate certificates a week. **A failed order is quiet:**
  Traefik then serves its self-signed default certificate and every page still loads behind a browser warning. Check
  the issuer, not the page: `curl -sv https://paperless.homelab.sudops.pl -o /dev/null 2>&1 | grep -E 'issuer|subject:'`.
- **Routing file.** `roles/truenas-apps/templates/traefik-homelab.yml.j2` is written to
  `/mnt/tank/apps/traefik/config/homelab.yml` (mode 0644) as `truenas_admin`, which owns `tank/apps/traefik/config`,
  so no `become` (the `monitoring/bin` precedent). Traefik watches that directory, so a route change needs no app
  restart. One router and one service per name; the Host header goes to the backend unchanged (S3 SigV4 signs it);
  the `s3` router also matches `HostRegexp(^[a-z0-9-]+\.s3\.homelab\.sudops\.pl$)`. Never edit it on the box: the next
  run rewrites it.
- **Entry points.** `web` :80 redirects to `websecure` :443; both listen on all addresses (`app.ip_choices` offers no
  frontnet-only bind, as for every app here). The websecure read timeout is 300 s, because Traefik v3's 60 s default
  can cut off a large Velero upload over 1 GbE.
- **Dashboard.** `https://traefik.homelab.sudops.pl`, basic auth from the vault variable
  `truenas_traefik_dashboard_users` (one `htpasswd -nB admin` line, `vars/vault.yml.example`).
  `api_insecure` is false and the catalog's API port (30384) is neither published nor exposed, so this router is the
  only way to it. Without the vault line the router is not rendered and the play's last Traefik line says
  `dashboard NOT ROUTED`.
- **The Docker socket (accepted cost).** The catalog template mounts `/var/run/docker.sock` into the container, adds
  the container to the socket's group (999), and always passes `--providers.docker=true` (a reserved flag); none of
  that can be switched off through the app values. Access to that socket is root on this box. Accepted, like
  Syncthing's SYS_ADMIN. The Docker provider is neutralised with `providers.docker.exposedbydefault=false`: no
  container is routed unless it carries the label `traefik.enable=true`, none does, and every route is in the routing
  file.
- **Guards.** Without `truenas_traefik_cf_dns_api_token` in the vault (absent, empty or `CHANGEME`) the role neither
  creates nor updates the app and prints `traefik NOT CREATED: the Cloudflare DNS token is missing, empty or CHANGEME
  in vars/vault.yml ...` (`NOT UPDATED` for an existing app) on every run; the routing file is still written. A failed
  create or update fails the play with the job's error from `core.get_jobs`, never the payload. Every task that
  carries the token, the htpasswd line or the `app.config` read is `no_log`.
- **Reconcile.** The role compares run_as, TZ, both entry points, the API port, `api_insecure`/`dashboard`, both
  storage paths, the sorted additional args, the env names with a sha256 of the token, and the resource limits
  against `app.config`; on drift it sends `app.update` with all declared values (Traefik has no box-generated
  secrets). An update recreates the container: a few seconds without any of the names.
- **Datasets.** `tank/apps/traefik` (parent), `config` (owner 950, `truenas_admin`) and `acme` (owner 568, the uid
  Traefik runs as). Both are `host_path` mounts without `auto_permissions`, so the catalog's permissions container
  leaves those owners alone.
- **Render test** (no box): `ansible-playbook -i localhost, -c local tests/traefik-render.yml -e
  truenas_traefik_cf_dns_api_token=dummy -e "truenas_traefik_dashboard_users='admin:\$2y\$05\$dummy'"`, once more
  with `-e truenas_traefik_acme_resolver=lestaging` (the test asserts the committed default is `le`), and once
  without the dashboard users. It checks the flags against the catalog's reserved list, the routing file's routers, rules and backends, and `no_log` on every task that carries a
  Traefik secret.
- **Garage render test** (no box): `ansible-playbook -i localhost, -c local tests/garage-render.yml` checks the declared
  `additional_options` (`s3_api.root_domain`), that the reconcile task exists and that every task touching garage's
  config is `no_log`.

## Backup tasks (Cloud Sync)

`truenas_cloudsync_credentials` and `truenas_cloudsync_tasks` in `group_vars/all.yml` declare
rclone-based Cloud Sync tasks; the design notes are next to them. Two legs copy `tank/immich`
every night, and the two `paperless` rows carry `tank/paperless/export`, all over SFTP:

| Time | Target | Mode | Why |
|---|---|---|---|
| 05:00 | the Synology, `photo` share, `backups/immich` | `COPY` | In the house. A photo deleted in Immich stays there, so it only grows |
| 06:00 | a Hetzner Storage Box sub-account, folder `/immich` | `SYNC` | Offsite mirror. History comes from the box's weekly snapshots (10 kept), which the TrueNAS login cannot touch |
| 04:45 | the Synology, `photo` share, `backups/paperless` | `COPY` | `tank/paperless/export` (the nightly document export), in the house; deletions in paperless do not propagate |
| 07:30 | the Storage Box, folder `/paperless` | `SYNC`, `transfers: 2` | Offsite copy of the same export. After the 06:00 Immich leg: the box allows 10 connections per account |

Both legs run **from a snapshot**, so a file written mid-run is either wholly in or wholly out.

- **Without `thumbs/` and `encoded-video/`**, which Immich regenerates. `backups/` (the nightly
  database dump) is included and matters as much as the photos.
- **Contents and modification times only.** rclone over SFTP does not carry Unix ownership or
  mode, so a restore copies the files back and then chowns them to the immich namespace UID
  (`owner_uid` on the `immich` dataset).

`transfers` (optional, per task) is rclone's number of parallel file transfers. It is a top-level
task field, not an attribute, and the role reconciles it like the others. Left out, it is `null`,
which is rclone's default of 4.

What the Synology needs, by hand in DSM (it is not managed from this repo): the SFTP service
enabled (Control Panel → File Services → FTP → SFTP; it was off until 2026-10-11, and with it
off port 22 answers `Connection refused`), and an account with read/write on `photo` and the SFTP application
permission. That account's name and password go into `vars/vault.yml` as
`truenas_backup_synology_user` and `truenas_backup_synology_password`.

What the Storage Box needs, by hand in Hetzner's console (not managed from this repo; set up
2026-10-14 and recorded in `blog/blog-offsite-backup-draft.md`):
- a sub-account with base directory `truenas`, SSH and external reachability on, not read-only,
  SMB and WebDAV off;
- the automatic snapshot plan (weekly, Sunday 03:00, keep 10) and "Display snapshot directory" on.

The sub-account's server name, user and password go into `vars/vault.yml` as
`truenas_backup_hetzner_host`, `truenas_backup_hetzner_user` and
`truenas_backup_hetzner_password`. The server name carries the account number, so it is a
secret too. The offsite task sets `transfers: 2`, because the box allows 10 connections per
account and rclone opens up to 8 checkers on top of its transfers.

Until a leg's variables are in the vault the role creates neither its credential nor its
task, prints why on every run, and the convergence report lists the task under
`cloudsync_tasks_without_secrets`. Once they are there, a task that fails to appear fails the
run (`cloudsync_tasks_missing`).

First run and check, after converging:

```bash
ssh truenas_admin@192.168.1.25 "midclt call cloudsync.query" | jq '.[] | {id, description, enabled}'
ssh truenas_admin@192.168.1.25 "midclt call --job cloudsync.sync <id>" | sed -E 's/u[0-9]+(-sub[0-9]+)?(\.your-storagebox\.de)?/<box>/g'     # cloudsync.sync is a JOB method; errors can name the box host
ssh truenas_admin@192.168.1.25 "midclt call cloudsync.query" | jq '.[] | {description, state: .job.state, finished: .job.time_finished}'
```

The `sed` redacts the Storage Box host (`u<digits>.your-storagebox.de`), which rclone and middleware
errors can contain; add it to any command that prints a job's error or log.

A failed run raises a TrueNAS alert, which is mailed like every other alert. A task that stops
running is caught in the cluster: the textfile collector exports each task's last job
(`truenas_cloudsync_*`), and `TrueNASCloudSyncStale` fires 36 h (warning) and 72 h (critical)
after the last success, or when an enabled task has none in 7 days.
`TrueNASCloudSyncDisabled` covers a disabled task, and `TrueNASCloudSyncUnmonitored` fires when a task's
series vanish (a failing `cloudsync.query`, or a removed task). Rules:
`components/cluster-config/truenas-exporter/templates/prometheusrule.yaml`.

## Day-2

```bash
cd ansible/truenas
ansible-playbook -i inventory.yml check.yml                      # read-only, no vault
ansible-playbook -i inventory.yml playbook.yml --ask-vault-pass  # converge
ansible-playbook -i inventory.yml playbook.yml --syntax-check    # lint only
```

A converged box reports `ok` for every task and `changed=0`. Any `changed` on a
re-run is drift — investigate it rather than accepting it as noise.

`--check` is a partial dry run only: the `.query` tasks carry `check_mode: false`
so they still run and the conditionals still evaluate, but `ansible.builtin.command`
skips the mutating tasks, so you see *which* calls would fire without seeing their
effects. Useful for "is anything drifted"; not a substitute for reading the diff.

## Files

| Path | Purpose |
|---|---|
| `inventory.yml` | Single host `truenas`, mgmt address, `truenas_admin` + sudo |
| `group_vars/all.yml` | All declarative inputs: pool name, datasets, NFS clients, NTP, schedules |
| `vars/vault.yml.example` | Committed template (no secrets) |
| `vars/vault.yml` | **Gitignored**, vault-encrypted; SMTP credentials, the two SMB Time Machine passwords, the Synology account for the Cloud Sync backup, the Hetzner Storage Box sub-account for the offsite one, the paperless admin password (`truenas_paperless_admin_password`, first install only), and Traefik's Cloudflare token and dashboard basic-auth line (`truenas_traefik_cf_dns_api_token`, `truenas_traefik_dashboard_users`) |
| `playbook.yml` | Full convergence (needs `--ask-vault-pass` since 2026-08-31, when `vars/vault.yml` was created; seven things use it — SMTP, the two SMB Time Machine passwords, the Synology account, the Storage Box sub-account, the paperless admin password, Traefik's Cloudflare token and dashboard line — and each is skipped, not failed, if its variables are absent) |
| `check.yml` | Read-only state report (no vault) |
| `roles/truenas-storage/` | Assert pool, converge datasets |
| `roles/truenas-system/` | Timezone, NTP, alert email |
| `roles/truenas-shares/` | NFS exports + service enablement |
| `roles/truenas-smb/` | SMB Time Machine targets: `aapl_extensions`, per-Mac users/groups, dataset ACLs, shares, service |
| `roles/truenas-tasks/` | Scrub, SMART cron jobs, periodic snapshots, Cloud Sync backup tasks |
| `roles/truenas-apps/` | garage (Velero BSL), Syncthing, paperless-ngx and Traefik as catalog apps, node_exporter as a custom app: deploy/update, and garage's layout/key/bucket bootstrap; `templates/traefik-homelab.yml.j2` is Traefik's routing file |
| `files/sync-stignore-shared` | Syncthing ignore list for both folders (`projects`, `documents`). Copied to `<folder root>/.stignore-shared` on every member; not applied by Ansible |
| `bootstrap-pool.sh` | One-shot gated pool creation (deliberately NOT in the playbook) |
| `destroy-empty-dataset.sh` | One-shot gated destroy of an **empty** dataset — the only remedy for create-time-only property drift (deliberately NOT in the playbook) |

Full chronology, decisions and the gaps found in the original plan:
`blog/blog-truenas-migration-draft.md`.

## Updating a custom app (node_exporter)

`garage` is a **catalog** app: TrueNAS tracks the upstream version, sets
`upgrade_available`, and the UI offers a button.

`node-exporter` is a **custom (compose)** app, and that button will never
appear for it. (`syncthing` was one too, from 2026-09-09 to 09-11; it is now a
catalog app and upgrades the way garage does.) There is no catalog entry to compare against, so `app.query` reports
`upgrade_available: false` permanently and `version` is a synthetic `1.0.0` that
never moves. `app.outdated_docker_images` does not help either — it only detects
a **mutable** tag (`:latest`) whose digest changed upstream; against a pinned tag
it returns `[]` forever.

So nothing on the box will ever tell you the image is old. The update path is:

1. **Renovate opens a PR.** `renovate.json` has a `customManagers` entry
   watching every pinned `image:` line in `group_vars/all.yml`, using the
   `docker` datasource — the same treatment every other image in this repo
   gets. It matches on the field name rather than on a variable name, so a
   future custom app is covered without a second manager.
2. **Merge it.**
3. **Run the playbook.** `truenas-apps` compares the declared image against
   `app.query`'s `active_workloads.images` and calls `app.update` with the new
   compose when they differ.

```bash
cd ansible/truenas && ansible-playbook -i inventory.yml playbook.yml --ask-vault-pass
```

Step 3 is not optional and is easy to forget: the role was **create-only** when
first written, which meant editing the tag changed nothing on the box while the
play still reported converged — the same "declared but never applied" trap as the
auto-created scrub task and the un-applied dataset quota. The reconcile task now
closes it.

**On `node-exporter` that closes it for the image only.** Any other change to its
compose — an argument, a mount, a label — is still declared-but-never-applied.
`syncthing` hit exactly this on its first change (the healthcheck override,
2026-09-11); a hash of the whole compose stamped into a `pl.sudops.compose-sha`
label fixed it and was verified live before Syncthing moved to the catalog app.
`node-exporter` should get the same before its compose next changes for any
reason other than a tag bump.

**Proven end to end on 2026-09-08**: the customManagers entry was committed, Renovate opened
[#175](https://github.com/sudoom/homelab/pull/175) (`v1.9.1` -> `v1.12.1`) within minutes against that very commit,
and one playbook run moved the box. Verify with `node_exporter_build_info` rather than the tag — the tag proves
what was requested, `build_info` proves what is running.

To check what is actually running:

```bash
midclt call app.query | python3 -c "
import json,sys
for a in json.load(sys.stdin):
    print(a['name'], a.get('custom_app'), a.get('active_workloads',{}).get('images'))"
```
