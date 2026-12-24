# CLAUDE.md

Guidance for Claude Code when working in this repository.

**What belongs in this file:** rules, guardrails and the current state a session needs to act safely, plus pointers to
where the detail lives. History (timelines, durations, incident narratives, retracted causes, finished PRs) goes to the
topic's `blog/*-draft.md`; long designs for unbuilt work go to `backlog/`. A dated operator decision keeps its date and
quote. When state changes, replace the old state here and record the change in the draft.

## Repository overview

Homelab GitOps repository for a **3-node bare-metal OKD 5.0 cluster** (OpenShift Kubernetes Distribution), managed declaratively by **ArgoCD** with an app-of-apps pattern and Helm templating.

- **Cluster domain:** `okd.sudops.pl`
- **Nodes:** 3 control-plane+worker; frontend `192.168.1.7–9`, storage backnet `192.168.10.2–4`. Frontend addresses come from MikroTik DHCP reservations (1-day lease, `node-dhcp` chart) — the IPs must never change (etcd and kubelet cert SANs); a router outage longer than a day would drop them
- **Failure domains** (`topology.kubernetes.io/zone`): `fd-a → node4`, `fd-b → node5`, `fd-c → node6`
- **Ingress:** `*.apps.okd.sudops.pl` (wildcard, cert-manager)
- **API:** `api.okd.sudops.pl`
- **Git:** `git@github.com:sudoom/homelab.git` — `master` = production (ArgoCD tracks). Commits go straight to `master`; there is no working branch (see "Commit and branch conventions").

## Stack and tool versions

Pin these when generating manifests or commands — mismatched versions are the single largest source of wrong suggestions.

| Tool            | Version        | Notes                                                                 |
|---|---|---|
| OKD             | **5.0.0-okd-scos.8** (since 2026-11-20) | Kube API **1.36**. **Update service:** Cincinnati `https://updates.okd.io/api/updates/graph`, channel `stable-5.0`. Updates use the runbook `tests/okd-5.0-upgrade/` (reused for 5.0.z, no minimum age); the cluster-health sweep reports running and offered versions. **etcd automatic defrag is OFF since 2026-11-10** (ConfigMap `openshift-etcd-operator/etcd-disable-defrag`, condition `DefragControllerDisabled=True`) because of okd#2384 (members diverge after the automatic defrag on 3-master 5.0). scos.8 does not carry the fix. Re-enable only once a build with the fix runs here: `oc -n openshift-etcd-operator delete configmap etcd-disable-defrag`. **Never run a manual `etcdctl defrag` on 5.0 while okd#2384 is open** (every 5.0 defrag takes the non-blocking path). Consequence: `etcdDatabaseHighFragmentationRatio` (warning) fires and is left firing on purpose, not silenced (operator) — known, not actionable while defrag is off; the 8 GiB backend quota is the limit that matters. The etcd consistency check `tests/okd-5.0-upgrade/etcd-consistency.sh` (operator-run) is not scheduled; re-run it after any etcd-operator restart. `Upgradeable` is True since 2026-12-14: no installed CSV caps below 5.1 (the descheduler, the last one, moved to the official okderators build capped at 5.1). 5.1 itself is not released yet; its open items are README TODO "OKD 5.0 follow-ups" (5). Logging and Loki stopped blocking on 2026-11-25 (the reworked 6.6.0 build caps at 5.1). Record: `blog/blog-okd-5.0-upgrade-draft.md` (and `blog/blog-okd-4.22-upgrade-draft.md` for the previous hop). |
| Helm            | local **v4.3.0**; ArgoCD uses its own bundled Helm (**4.2.4** since 2026-10-22) | GitOps 1.22 bundles Helm 4.2.4. A local `helm template` can still differ from what ArgoCD renders, so check a version-sensitive change with `oc diff` against live. Helm v2 syntax is invalid; no Tiller |
| ArgoCD          | **v3.5.5+a5038b0** (official okderators GitOps 1.22, CSV `gitops-operator.v1.22.0-2026-11-06-221018`) | The operator comes from `okderators` (Subscription `bootstrap/phase0/02_gitops_operator.yaml`, Manual). The Argo CD images are pinned by digest on quay; zot does not cache digest-only pulls, so they need quay.io reachable through the mirror fallback. Server-side apply + sync-wave annotations used throughout. **The ArgoCD CR carries a hand-applied CephCluster health override** (`bootstrap/phase0/06_argocd_cephcluster_health.yaml`, applied 2026-10-22): Argo CD 3.3+ maps Ceph `HEALTH_WARN` to Degraded, which would fail every `rook-ceph-cluster` multi-wave sync on this permanently-WARN Ceph. The CR is operator-defaulted, not in git, so re-apply the patch after any GitOps reinstall (`bootstrap/phase0/readme.md`, Step 8) |
| OLM             | OKD-bundled    | `okderators` + `operatorhubio-catalog` CatalogSources (both in `bootstrap/phase0/01_catalog_source.yaml`), plus the marketplace-managed `community-operators` (`community-operator-index:v5.0`) and two zot test catalogs (`okd-test-logging`, `okd-test-oadp`) |
| cert-manager    | **v1.21.3** (operator CSV `cert-manager-operator.v1.21.0-2026-11-24-165354`, official okderators build) | OLM from `okderators` (`alpha`, Manual) since 2026-12-15 (catalog-index #73; re-subscribe off our test build, which ran from 2026-11-22; soak passed 2026-12-16, test catalog and its zot images removed). 1.21 supports Kube 1.33–1.36; OKD 5.1 brings Kube 1.37, outside that matrix (README TODO "OKD 5.0 follow-ups" (5)). The 1.21 operator can create MachineConfigs (alpha HTTP01Proxy, off by default) and must never have that gate enabled. Rollback: `components/operators/cert-manager/README.md`; follow-ups in README TODO "OKD 5.0 follow-ups" (4)(d). The parked Helm fallback (branch `cert-manager-helm-fallback`) can be retired; deleting the branch is the operator's call. |
| oc / kubectl    | client **4.22.22** against a **5.0** cluster (one minor behind; a 5.0 client is a follow-up) | Prefer `oc` for OpenShift-only kinds (Route, SCC, ImageStream) |
| kubeconform     | latest         | Use with OpenShift CRD schema location (see Validation)               |
| Renovate        | GitHub App     | Handles image tag bumps; PRs labeled `dependencies`                   |

## Repository layout

Top-level directories are self-describing (`ls`). Not derivable: `docs/superpowers/` is GITIGNORED (local specs and plans while work is in flight; the design record goes to `blog/` afterwards), `data/storage-throughput.md` holds ALL measured throughput figures with their conditions, and `.claude/settings.json` is tracked while `settings.local.json` is not. Skills in `.claude/skills/`: cluster-health, network-change, rook-ceph (+ `teardown.md`, `disk-ops.md`), upstream-pr, olm-catalogs, obsidian-vault.

**Never write `$` followed by a digit in a `.claude/skills/*/SKILL.md`** (awk fields like `$2`, shell positional
args): Claude Code substitutes the skill's invocation arguments into `$1`, `$2`, … when it loads the skill, so the
command arrives mangled. Use jsonpath filters or `grep` instead. Reference files read directly (`teardown.md`,
`disk-ops.md`) are not substituted.

### Non-cluster infrastructure — `ansible/` vs `components/`

- `components/` + `bootstrap/` are what ArgoCD applies to the cluster. `ansible/` holds things outside the cluster
  that still need versioned, idempotent config — Technitium DNS (`dns-master` `.12` + `dns-slave` `.13`) and the
  TrueNAS NAS — kept off ArgoCD so DNS and the NAS never depend on the cluster being up.
- **Code-only: never propose a web-UI or manual fix for an Ansible-managed box.** Change the role, re-run the playbook.
- `ansible.builtin.*` modules only. Vault passwords are interactive, so **I can't run `ansible/technitium/playbook.yml`
  or `ansible/truenas/playbook.yml`**; `--syntax-check`, technitium `base-only.yml` and truenas `check.yml` I can.
- Full rules and the TrueNAS middleware traps: `ansible/CLAUDE.md`, which loads automatically when I read a file
  under `ansible/`.
- **The Immich photo library lives on TrueNAS since 2026-10-11** (`tank/immich`, static PV
  `truenas-immich-library`, PVC `immich-library-nfs`); its Postgres stays on Ceph.
  Two nightly TrueNAS Cloud Sync tasks copy the photos off that box, to the Synology (`COPY` on purpose, so a deletion in Immich never propagates there) and to a Hetzner Storage Box
  (`blog/blog-offsite-backup-draft.md`). Retiring the old Synology Hyper Backup-to-C2 task is the operator's step; until then it keeps
  reporting green against a frozen directory. Both tasks alert in the cluster when stale (`TrueNASCloudSyncStale`).
  **To stop `immich-server`, set `hpa.enabled: false` in git first** — ArgoCD ignores
  replicas and the HPA undoes `oc scale --replicas=0` within ~30 s. Runbook: `tests/immich-truenas-migration/`.
- **The TrueNAS apps answer at `https://<app>.homelab.sudops.pl` since 2026-11-06** (paperless, syncthing, garage, s3 +
  `*.s3`, truenas, traefik), through the catalog Traefik app: Let's Encrypt wildcard by Cloudflare DNS-01, renewed on
  the box, records in `ansible/technitium`. The TrueNAS UI moved to 8443 (`https://192.168.1.25:8443` is the direct
  fallback) and the plain app ports stay open. The cluster's S3 consumers (Velero BSL, Loki) use
  `https://s3.homelab.sudops.pl`, so they depend on the LAN DNS (Technitium). Probe and alerts: `homelab-tls-probe`.
  Record: `blog/blog-truenas-https-draft.md`.

## Architecture

### App-of-apps + sync waves

The root app at `bootstrap/root-app/` reads `values.yaml` and renders one `Application` per enabled entry; each entry's sync wave orders them (topology 0, operators 1, config that needs operator CRDs 2, TLS consumers and storage 3).
For operators bringing CRDs, use **intra-chart** sync-wave annotations: `Subscription` at wave 1, CR (`Certificate`, `NodeNetworkConfigurationPolicy`, …) at wave 5. This avoids CRD-not-yet-installed races on first sync.

Argo CD hooks are outside the app's diff, so a value used only by a hook needs a non-hook carrier (e.g. a hash annotation on a normal resource) or the change never syncs (logging-stack, 2026-11-06).

### OLM catalogs

Which operator comes from which catalog, the okderators build chain, OLM v1 and the image-build rules live in the `olm-catalogs` skill: **load it before any Subscription, CatalogSource, CSV or InstallPlan change, re-subscribe, operator-bump review or okderators pipeline work.**

- Catalogs: `okderators` (GitOps, Descheduler, cert-manager, NMState), the zot test catalogs `okd-test-logging` (Logging, Loki) and `okd-test-oadp` (OADP), `operatorhubio-catalog` (CNPG), `community-operators` (grafana-operator).
- **Every okderators and test-catalog Subscription is `installPlanApproval: Manual`; do not revert that.** On Automatic a catalog digest change upgrades all of them at once, including the operator running ArgoCD.
- **CNPG and grafana-operator are `Automatic` since 2026-12-15 (operator decision).** A CNPG minor can break restores without any alert (1.31.0 vs barman-cloud plugin v0.13.0, 2026-12-15 to 2026-12-21): **after any CNPG minor upgrade, re-run the R2 restore drill `tests/immich-postgres-restore-drill.yaml`.**
- OLM v1's three Red Hat `ClusterCatalog`s are held `Unavailable` on purpose (`components/cluster-config/olm-v1-catalogs/`); do not "fix" them back.

### Operator patterns

- Every operator component = `Namespace + OperatorGroup + Subscription` (+ CR in a later sync wave if needed).
- **Cluster-scoped** operators (cert-manager): `OperatorGroup` with `spec: {}`.
- **NMState**: `OperatorGroup` with `spec: {}` too (AllNamespaces), installed into `openshift-nmstate`. With the okderators build the operand lives there too (`HANDLER_NAMESPACE` from `metadata.namespace`). The handler DaemonSet runs on every node (CR `spec: {}`). The rollback to the community build re-adds a per-node gate in its own commit (`components/operators/nmstate/README.md`). An NNCP whose node has no handler reports `NoMatchingNode`/`Ignored` and `nmstate-nncp` reads `Suspended`; the node keeps its network config.

### TLS / cert-manager

- Let's Encrypt **production**, DNS-01 via **Cloudflare**.
- The DNS-01 resolver uses public nameservers (`1.1.1.1`, `8.8.8.8`) — cluster DNS can't resolve external domains, and without this override the challenge fails.
- Wildcard cert `*.apps.okd.sudops.pl` → `openshift-ingress`.
- API cert `api.okd.sudops.pl` → `openshift-config`.
- Cloudflare API token is provisioned via the SealedSecret in `components/cluster-config/cert-manager-config/templates/sealed-cloudflare-api-token.yaml`. Rotation = re-`kubeseal` + commit (one-liner in that chart's `values.yaml`).
- **sealed-secrets controller runs `--key-renew-period=720h` (auto-rotation) — NEVER set it to `0`.** `0` disables rotation, which once let the sealing key's cert expire and blocked ALL new sealing cluster-wide (decryption kept working; history in `components/operators/sealed-secrets/README.md`). The controller's **public sealing cert is committed at `components/operators/sealed-secrets/sealed-secrets-pub.pem`** for offline `kubeseal --cert` (public key = seal-only, safe to commit; refresh after a rotation via `kubeseal --fetch-cert`).

## Storage (Rook-Ceph)

Rook v1.21.1 (since 2026-11-06) managing Ceph Tentacle 20.2.5 (since 2026-11-09) on three NVMe OSDs (`osd.0-2`, one per node, failure domain `host`). Upgrade runbook `tests/rook-ceph-upgrade/README.md`, record `blog/blog-rook-ceph-draft.md`. Open items are in README TODO "OKD 5.0 follow-ups" (2). CSI keys stay `aes` by design; four `AUTH_INSECURE_*` health checks are muted (`muteHealthWarning` in the cluster chart's `values.yaml`) and still show as `(MUTED, STICKY)` in `ceph health detail`, the CephCluster status and the dashboard. **Standing health is Ceph HEALTH_WARN from `BLUESTORE_SLOW_OP_ALERT` only (known-benign); `AUTH_INSECURE_SERVICE_KEY_TYPE` / `AUTH_INSECURE_SERVICE_TICKETS` (HEALTH_ERR) would be new and real.** Two
pools: `nvme-replicated` (RBD, StorageClass `ceph-nvme-block`) and `.mgr`. There is no HDD tier, CephFS or in-cluster
object store: RWX is the NFS classes (`nfs-csi`, `nfs-truenas-*`), S3 is garage on TrueNAS.
Charts: operator `components/operators/rook-ceph/`, cluster `components/storage/rook-ceph-cluster/` (OSD devices,
pools and CRUSH live in its `values.yaml`).

**Load the `rook-ceph` skill (`.claude/skills/rook-ceph/SKILL.md`) before any Ceph, RBD or CSI diagnosis, any storage
change, and any Rook/Ceph PR review.** Teardown and drive-hardware procedures are reference files inside it.

Rules that hold even when the skill is not loaded:

- **No drain headroom** — 3 OSDs on 3 nodes, so any OSD-affecting change is a degraded window. Never run two
  OSD-impacting changes at once; never propose `oc cordon node{4,5,6}` without an explicit ask.
- **Rook and Ceph are bumped by hand, never by Renovate** — both Rook charts at the same version, Rook↔Ceph
  compatibility checked, Ceph only after Rook. Storage version PRs default to NOT-APPROVE.
- **No `network.provider` or Multus change without `kubectl-rook-ceph multus validation run` first**, and a
  30-minute cap on storage-mode debugging before tearing down.
- **Don't touch `enp1s0f0np0`, `ceph-shim` or `192.168.10.0/24` routing** without reading
  `blog/blog-multus-ceph-migration-draft.md` — those routes are load-bearing.
- **A pod that needs the NAS uses `192.168.1.25`** (S3 by name, `s3.homelab.sudops.pl`, which resolves to it) — pod-network → backnet (`192.168.10.x`) egress does not work.
- **Read per-pool `MAX AVAIL`, never cluster-level `avail`**, and re-measure hours after a snapshot deletion.
- **Every storage action goes in a blog draft** — no exception for small ones.
- Ceph-internal mutations (`ceph mgr fail`, `rbd trash purge schedule add`, …) may be appropriate — flag and confirm
  before running.

### Node drain and unplanned rerolls

- **Never run a 1-instance CNPG cluster on the master pool** — its primary PDB blocks every drain. media-postgres,
  immich-postgres and homebox-postgres run 2 instances.
- **Never delete the `powersave-experimental` Tuned CR by hand** — NTO drops `50-nto-master` and MCO rerolls a node.
  Change `bootArgs` in `components/cluster-config/power-tuning/values.yaml` instead.
  The way to take it off temporarily without the double reboot: switch off auto-sync on **both** `power-tuning` and
  `root-app` first, then delete the CR — one clean three-node reroll. While `root-app` auto-sync is off, a change to
  `bootstrap/root-app/values.yaml` does not reach the cluster. Switching `root-app` auto-sync back on restores
  `power-tuning`'s policy and the CR, which is a second clean reroll. The CR pins every core at its minimum frequency
  (passive driver + `powersave` governor); see `blog/blog-power-consumption-draft.md` 2026-10-16.
- The unblock recipe and the full history: `network-change` skill.

## Validation workflow

Every change to a chart must pass **lint → template → schema-validate → diff** before commit. Don't skip steps.

```bash
# 1. Lint the chart
helm lint components/<category>/<name>/

# 2. Render templates (catches missing values, bad Go templating)
helm template <release> components/<category>/<name>/ \
  -n <target-ns> -f components/<category>/<name>/values.yaml

# 3. Schema-validate (including CRDs) against upstream + OpenShift schemas
helm template <release> components/<category>/<name>/ | \
  kubeconform -strict -ignore-missing-schemas \
    -schema-location default \
    -schema-location 'https://raw.githubusercontent.com/datreeio/CRDs-catalog/main/{{.Group}}/{{.ResourceKind}}_{{.ResourceAPIVersion}}.json'

# 4. Read-only diff against the live cluster before committing
helm template ... | oc diff -f -
```

Render the root app itself to inspect generated `Application` resources:

```bash
helm template root-app bootstrap/root-app/ -f bootstrap/root-app/values.yaml
```

## Debugging order of operations

When an Application is `OutOfSync`, `Degraded`, or just "stuck", check in this order — don't skip ahead:

1. `oc -n openshift-gitops get application <name> -o jsonpath='{.status.sync.status} {.status.health.status}{"\n"}{.status.operationState.message}{"\n"}'` — sync status, health, last operation message. (The `argocd` CLI is installed but not logged in, and `argocd login` is denied.)
2. `oc get events -n <namespace> --sort-by=.lastTimestamp | tail -30` — admission/validation failures.
3. `oc describe <kind> <name> -n <ns>` — per-resource conditions.
4. For operator-managed resources: `oc get csv -n <operator-ns>` and `oc get subscription -n <operator-ns>` first — a stuck CSV blocks everything downstream.
5. For cert-manager: `oc describe certificate <name> -n <ns>` → `CertificateRequest` → `Order` → `Challenge`. DNS-01 failures are almost always Cloudflare token expired or wrong zone.

### Network-stack changes and pod-egress breaks

**Load the `network-change` skill before any NNCP, MachineConfig, `Network/cluster`, IPsec or MTU change, a planned
node reboot or 10G-switch firmware work — and when pods lose egress after a link event.** It holds the pre-flight
runbook, the node-drain blockers and the `br-ex.forwarding` mechanism. The one check to remember:
`net.ipv4.conf.br-ex.forwarding` must read `1` on every node; `0` means pod→remote-host egress is broken on that node,
and restarting its `ovnkube-node` fixes it.

## Guardrails — do not do these

Claude should refuse these actions and explain why briefly:

- **Mutating cluster commands only with the operator's explicit approval (operator, 2026-11-02).** `oc`/`kubectl` `apply`, `create`, `delete`, `patch`, `replace`, `edit`, `scale`, `rollout`, `label`, `annotate` and `set` are `ask` rules in `.claude/settings.json`, so each one prompts, in auto mode too. I say what I am about to run and why, and the operator's answer to that prompt is the approval. It covers that command only: not a later one, and approving a plan approves no command in it. Subagents never run these. `oc adm`, `oc cp`, `helm install/upgrade/uninstall/rollback` stay denied. ArgoCD still owns cluster state, so a change that belongs in git goes in git; a direct edit to an ArgoCD-managed resource drifts and is reverted.
- **No state mutation on external tools** (`terraform apply/destroy`, `terraform state mv/rm`, `argocd app sync --force` with prune).
- **No committed secrets.** No Cloudflare tokens, kubeconfigs, TLS private keys, OLM pull secrets. Reference secrets by name and assume they exist out-of-band.
- **No editing generated files**: `Chart.lock`, rendered manifest dumps, `*.orig`.
- **No OKD version bumps or cluster-wide CR changes** without an explicit ask — those are upgrade events, not routine edits.
- **Do not disable `automated.prune` or `selfHeal`** to "fix" a sync issue. Fix the manifest instead.

## Skills — the `superpowers` plugin

Not every skill fits this repo; some contradict rules stated elsewhere in this
file. **A skill never overrides a guardrail.** If a skill's instructions conflict with the Guardrails section or
with a rule below, the repo rule wins and I say which one I am following and why.

**Use these by default, without being asked:**

- **`systematic-debugging`** — before proposing a fix for any incident, failed sync, or unexpected output. It
  guards against exactly this repo's recurring failure: guessing a cause from a plausible-looking signal. Real example that would have been caught:
  reading `.gitmodules` instead of resolving the gitlinks (more in the vault note `_memory/chats/homelab/2026-11-20-claude-code-tooling-history.md`).
- **`verification-before-completion`** — before claiming anything is done, fixed, or passing, and before every
  commit. Pair it with the Validation workflow. This repo has repeatedly shipped a confident claim that was
  wrong, often from my own broken check or manual run.
- **`brainstorming`** — before designing something new: a new chart, a monitoring surface, a migration plan, an
  upstream contribution's shape. Not for routine edits, version bumps, or doc updates.
- **`writing-plans` / `executing-plans`** — multi-step supervised work with a degraded window or a rollback
  story: OKD minor upgrades, Rook/Ceph bumps, storage migrations, teardown+rebuild. These pair with the
  "no drain headroom" and "30-minute cap" rules rather than replacing them.
- **`requesting-code-review` / `receiving-code-review`** — upstream PR work, and any change to a chart that a
  degraded-window procedure depends on.
- **Agents — use them as much as possible (operator, 2026-10-14).**
  Execute a written plan with `subagent-driven-development`, and hand research, broad code search, reviews and
  other independent work to the Agent tool (`dispatching-parallel-agents` when several pieces are independent).
  Subagents work on `master` like I do, with no worktree and no branch (rule below), and never push. Every
  dispatch prompt repeats the rules its task touches: secrets, the commit message style, no `Co-Authored-By`
  trailer. The Workflow tool's multi-agent scripts are not covered by this and still need the operator's ask.
- **Every proposed plan gets an Opus review (operator, 2026-11-02; reviewer model changed from Fable to Opus on
  2026-11-20: "remove fable as mandatory reviewer (keep opus)").** Anything I ask the operator to approve as a plan (a
  plan, a design, a spec, a runbook), whether it sits in a file or in chat, gets one read-only review agent with
  `model: "opus"` before I ask for approval or start the work. Give it the plan, the spec and the facts it needs, not my
  conclusions. Fix the findings that hold up, then present the plan with what the review found, what I changed and what
  I rejected and why. A single-step suggestion is not a plan. Every other review keeps the skills' normal model choice:
  per-task reviews and scoped re-reviews in `subagent-driven-development`, final whole-branch reviews, and PR reviews.

**These conflict with existing rules — the repo rule wins:**

- **`using-git-worktrees`, `finishing-a-development-branch`** assume a feature-branch workflow. This repo commits
  **direct to `master`** (ArgoCD watches it) — no feature branches, no PRs, per the standing instruction. Do not
  create a branch or worktree for homelab changes. **Exception:** upstream contribution clones under the
  scratchpad (`okd-operator-pipeline`, etc.) are separate repos with their own conventions, and there branches
  are correct.
- **`test-driven-development`** assumes a unit-test suite. There isn't one. The analogue here is the
  **Validation workflow** (`helm lint` → `helm template` → `kubeconform` → `oc diff`) and, for upstream work,
  actually running `build_containers` / `make bundle` / `opm validate` before claiming a change works. Apply the
  spirit — demonstrate the failure, then demonstrate the fix — not the letter (e.g. `opm validate` failing on the
  unfixed graph *and* passing on the fixed one).
- **`brainstorming`, `writing-plans`** say to commit the spec and plan. In this repo they stay local
  (`docs/superpowers/` is gitignored; the repo is public). After implementation the design and its reasons go into
  the blog draft and both files are deleted (operator, 2026-10-14).

**`using-superpowers`** is the meta-index for finding the others. **`writing-skills`** only applies when
authoring a new skill.

## Upstream PRs and comments

Every upstream PR is opened with `--draft` and stays draft — marking it ready and merging are the user's calls.
Write the change plainly: what changed, why, how it was checked; no debugging narrative. **Load the `upstream-pr`
skill (`.claude/skills/upstream-pr/SKILL.md`) before drafting any upstream PR, issue or comment** — it holds the
full writing rules.

**Container image builds run on the cluster, not on the Mac (operator, 2026-10-20)**: a one-off Job in a throwaway namespace, images pushed to zot under `okd-test/` only, never under a path that matches a real upstream repository. **Load the `olm-catalogs` skill** for the full shape before any build.

## Commit and branch conventions

- Commit directly to `master` — ArgoCD watches it. No feature branches and no PRs for this repo; the only branches are upstream-contribution clones and the parked `cert-manager-helm-fallback`.
- **Commits and SSH pushes need the operator's YubiKey (since 2026-11-16).** Commits are SSH-signed with a hardware key, which needs a touch and sometimes a PIN, so I cannot commit or push. I stage as I go, and at each break point (always at "call it") I hand over one command for the operator's own terminal that chains the commits and the push. Not with `!`: that has no TTY, so the PIN prompt fails. Subagents stage and never commit. No commits through the GitHub API with a token (rejected 2026-11-17).
- Commit messages: `<scope>: <imperative summary>` — e.g. `cert-manager: bump to v1.16.2`, `root-app: add monitoring stack`, `storage: enable fd-b zone`.
- One logical change per commit. The rendered-manifest diff should be predictable from the message alone.
- Renovate PRs (label `dependencies`) are reviewed, not rewritten.

## Communication preferences

- Be concise and technically precise. Skip hedging, flattery, and recap of what I just said.
- Surface trade-offs honestly. If there's a simpler or more idiomatic approach than what I asked for, say so before implementing.
- When proposing a change, include the exact commands to validate it locally.
- Cite OKD, Helm, ArgoCD, or cert-manager docs by version when version-specific behavior matters.
- Prefer a short correct answer with one follow-up question over a long answer that guessed at my intent.
- **If something is unclear, ask — don't assume.** When a request, an unpicked option, or a fact I can't verify
  leaves more than one reasonable reading, stop and ask before acting on it. A "go ahead" covers what was
  actually decided, not a choice I left open.

## MCP servers

`.mcp.json` declares one project-scoped MCP server, launched via `npx` when Claude Code starts in this repo.

- **`kubernetes`** (`mcp-server-kubernetes@4.2.3`, pinned; Renovate tracks the pin through a custom manager on `.mcp.json`) — structured `kubectl_get` / `kubectl_describe` / `kubectl_logs` / `explain_resource` / `list_api_resources` tools. It runs as the **readonly `claude-reader` SA** (`KUBECONFIG_PATH=${HOME}/.kube/config-readonly`), so it keeps working when the operator's OAuth login expires. `ALLOW_ONLY_NON_DESTRUCTIVE_TOOLS=true` only removes the delete-type tools; `kubectl_apply`, `kubectl_patch` and `kubectl_scale` are still listed, and the SA's RBAC is what refuses them (the flag does hide `exec_in_pod`). That SA can read Secrets — never read a secret value through it either.
- **Only `kubernetes` is meant to load here (2026-10-14).** The operator's user-scope servers `azure`,
  `azure-devops` and `obsidian-vault` are disabled for this project with `/mcp disable <name>` (stored per project in
  `~/.claude.json` as `disabledMcpServers`). The claude.ai connectors are off via `"disableClaudeAiConnectors": true`
  and the claude.ai-synced `design` plugin via `"enabledPlugins": {"design@synced": false}`, both in
  `.claude/settings.local.json`. The two Azure servers run unpinned (`@latest`) with Azure CLI credentials. Re-enable one with
  `/mcp enable <name>` when a task needs it.
- **GitHub: use `gh`, not an MCP server.** `@modelcontextprotocol/server-github` is deprecated on npm. `gh` is not logged in on this workstation, so pass the token inline: `GH_TOKEN="$GITHUB_PERSONAL_ACCESS_TOKEN" gh …`. Upstream cross-referencing works the same way (`gh issue view -R <owner>/<repo> <n>`, `gh search issues …`).

Mutations against the cluster need the operator's explicit approval (Guardrails); the MCP server's readonly SA cannot do them at all.

Permissions: `.claude/settings.json` is tracked and holds the read-only allowlist, the **`ask` list** (`oc`/`kubectl` create, apply, patch, delete and the other mutating verbs in both `oc <verb>` and `oc -n <ns> <verb>` forms; since 2026-11-02 they prompt instead of being denied) and the **guardrail deny list** — `oc adm`/`cp`/`port-forward`, `kubectl cordon/drain/debug/exec/cp/port-forward`, `helm install/upgrade/uninstall/rollback`, `argocd app sync`, `gh pr merge/ready/review/close`, force-push/hard-reset, the token-printing `oc whoami -t` / `oc config view --raw`, and reads of kubeconfigs/`.env`/secrets. Deny beats ask, ask beats allow, and deny and ask rules match past a leading `KUBECONFIG=…` assignment and on any part of a compound command. "Don't ask again" on a prompt cannot override a project `ask` rule, so each command keeps prompting. `.claude/settings.local.json` stays untracked (git, gh reads, ssh, WebFetch domains, MCP tool approvals). Editing either file from a session is blocked by auto mode as self-modification — the user applies settings changes.

## Reviewing open PRs (`sudoom/homelab`)

Check open PRs at session start and whenever a dependency PR is relevant, and give **APPROVE / HOLD / NOT-APPROVE**
per PR with a one-line reason. Storage version bumps (Rook, Ceph) default to NOT-APPROVE. I advise; the user merges.
Verdict rules and the `gh` commands: `cluster-health` skill.

## Session hygiene

- **Minimize Bash output tokens.** Long sessions on this repo routinely eat 20%+ of context on diagnostic dumps. Pipe through `head`, `tail`, `grep`, `awk` to extract only the lines that drive a decision. For files, use `Read` with `offset`/`limit` instead of `cat`. Specifically avoid: `oc describe pod ...` without a grep filter (the events tail is what matters, the spec block isn't), `oc get xxx -o yaml` for anything bigger than a small CR (jsonpath-targeted reads instead), `oc adm top` or `ceph -s` dumps where a single-line jsonpath would do.
- Before the context window is compacted, run `/export` to preserve the full conversation.
- When diagnosing a live issue, paste real `oc` / `argocd` output into chat rather than describing it — diagnoses from raw output are much better than from paraphrase.
- **At session start and immediately after a context compaction**, re-read the markdown files that carry working state, in this order — don't rely on the post-compaction summary alone:
  1. `CLAUDE.md` (this file) — rules may have tightened since the snapshot.
  2. Any `blog/blog-*-draft.md` files relevant to the work in flight — these are the chronological notes for what was tried, what worked, and what's still open.
  3. The TODO list at the bottom of `README.md` — confirm what's still queued vs. shipped.
  4. Auto-memory `MEMORY.md` (loaded automatically) plus the linked memory files — re-skim before assuming a remembered fact still holds.

  Compaction summaries are lossy by design; the markdown is the source of truth.

- **Session start: run the `cluster-health` skill before the first real work** — health sweep (readonly
  kubeconfig), open-PR verdicts, firing-alert triage. A dirty sweep or an actionable alert blocks the requested work
  until it is surfaced.

- **Before proposing anything that might already exist, check the docs first.** Re-reading at session start (above) isn't enough — when you're about to suggest "we should ship X" or "let's add Y", grep `blog/`, `CLAUDE.md`, `README.md`, `MEMORY.md`, and the relevant `components/<area>/` first. The user shouldn't have to be the verifier-of-last-resort that I read what they already wrote down. Specifically: any "we should add Z" or "follow-up: ship Z" claim is a search trigger — `grep -ri "Z" blog/ CLAUDE.md README.md components/` before saying it. Same applies for "this isn't done yet" / "this is missing" / "we need to think about" — if the docs say it's done, it's done; trust the docs over your own model.

## Ending a session ("call it")

On "call it", "wrap up", "end of session" or similar, run the `cluster-health` skill's wrap-up before saying goodbye:
(1) docs drift — README TODO, CLAUDE.md, chart READMEs, blog drafts; (2) repo cleanup; (3) the cluster health sweep,
expected clean. Each pass is its own commit. End with a one-paragraph session ledger (commits + final state).

## Blog notes — keep them current

Every session that diagnoses an issue, changes infrastructure, or runs a non-trivial benchmark should be captured in a blog-style draft under `blog/`. These drafts are the working memory for future write-ups.

- **File naming:** `blog/blog-<topic>-draft.md` (e.g. `blog/blog-rook-ceph-draft.md`, `blog/blog-cert-manager-draft.md`). One file per topic, appended over time.
- **If a relevant draft exists:** update it. Add new sections rather than rewriting old ones, so the chronology survives.
- **If no relevant draft exists:** create one. Lead with a one-paragraph framing, then the technical content.
- **What to capture:**
  - Every meaningful command run (with the exact invocation, not paraphrased — `oc -n rook-ceph exec ...`, full `helm template` lines, etc.).
  - Raw output snippets that drove a decision (errors, `ceph -s`, `oc describe` excerpts).
  - The decision made and *why*, including alternatives ruled out.
  - Sequencing: a rolling restart, a network change, a PG bump — list the steps in order so it can be retraced.
- **Tone:** technical, first-person, no marketing fluff. These are notes that may become posts later, not the posts themselves.
- **Not to capture:** secrets, tokens, raw kubeconfigs, anything that would be a problem if the draft were committed publicly. Reference secrets by name.

Update the draft as you work, not at the end. If a session does something undocumented, that's a regression — flag it.

**Don't ask for permission to create or update blog drafts, READMEs, or any documentation that this CLAUDE.md says to keep current.** Just do it as part of the work, in the same commit/series as the change that prompted it. Asking "should I write this up?" is friction; the answer is always yes when the rule applies.

## TODO list lives at the bottom of README.md

The repo's TODO list is the structured section at the bottom of `README.md` (categories: In flight, Queued — observability, Queued — storage, Queued — platform plumbing, Queued — operators / catalog, Queued — platform expansion). Treat it as the single source of truth for tracked work.

- **When you suggest a new TODO** (e.g. you spot a gap during a session and the user agrees it should be tracked): add it to the appropriate category in `README.md`. Do not invent a separate TODO file. Match the existing item style — bold lead-in, then the *why* / *what* / *how to validate* in one or two sentences.
- **When the user gives input that refines an existing TODO** (more context, a chosen approach, a deadline, a reason it's deprioritized): update that item in place rather than appending a duplicate. Preserve chronology only when it matters; otherwise rewrite for clarity.
- **When a TODO ships:** remove it from the README in the same commit that lands the change. Don't leave checked-off items as historical record — the git log is the historical record.
- **Don't reorganize categories or split items into subsections without an explicit ask** — the existing structure is deliberate.
- **An item carries what is open, why, and how to validate.** Its history goes to its blog draft, with a link.
- **Long design or assessment of work not yet built lives in `backlog/<topic>.md`** (`backlog/README.md`): the TODO item
  keeps 1–2 lines and the link; delete the file when the item ships and move its record to the blog draft. This is the
  one exception to "Do not invent a separate TODO file": the README TODO stays the index.

## README files — keep them current

Whenever you change something that a `README.md` describes, update that README in the same change. READMEs that drift out of sync are worse than no README at all — readers trust them and end up running stale commands.

- **Scope:** every `README.md` in the repo (root, `components/<component>/README.md`, `bootstrap/<thing>/README.md`, etc.). Find them with `find . -name README.md -not -path './charts/*'` before assuming there's only one.
- **Triggers that require a README update:**
  - Bootstrap steps changed (commands, file paths, prerequisites).
  - A component's purpose, sync wave, or values surface changed.
  - Architecture diagram in the README no longer reflects what's deployed.
  - Repository layout changed (directory moved/renamed).
  - A new component was added that belongs in the top-level overview.
- **What good looks like:** the README's commands, paths, and version pins match `git ls-files` reality. Sync waves listed in the README match `bootstrap/root-app/values.yaml`. If you can't run a command from the README copy-paste and have it succeed, the README is broken.
- **If a README is wrong but unrelated to your change:** flag it, don't silently fix it in an unrelated commit. Open a separate `docs(readme): …` commit.

Treat outdated READMEs the same as undocumented sessions — a regression to flag.

## Companion knowledge base and the public blog

The Obsidian vault holds the decisions journal, the wiki and operating state the repo doesn't track (IP/VLAN/rack plan, drive serials); `blog/*-draft.md` feeds the public blog sudops.pl, so never put secrets in a draft. **Load the `obsidian-vault` skill** for the vault paths, when to read or write it, the cross-repo read permissions and the blog pipeline.
