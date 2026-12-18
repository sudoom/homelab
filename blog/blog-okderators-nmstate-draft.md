# okderators NMState: a bundle OKD's OLM accepts, and this cluster on it

I run NMState on this cluster from the OperatorHub.io catalog (v0.87.0). It needs three local RBAC workarounds and its
metrics have never reached Prometheus. okderators (okd-project) ships NMState for OKD, but every catalog bundle of it
is broken, so I am fixing the build chain upstream (okd-operator-pipeline plus okderators-catalog-index) and moving
this cluster onto the result, the same way as for logging 6.6 and GitOps 1.22: build on the cluster, install a test
build, soak, then draft PRs with that as proof. This file is the chronology.

## 2026-10-23: design decisions

Why, in the operator's words: "the RBAC workarounds and the broken metrics" and "my intention to improve okderators".
Scope: pipeline `main`, `release-4.22`, `release-4.21`, `release-4.20`; catalogs 4.20, 4.21, 4.22. The release-4.22 PR
is filed together with the rest although this cluster only uses it after the OKD 4.22 hop.
Testing: "yes, it should be tested on the cluster" - every branch is built and checked here, only the 4.21 build is
installed.
Downgrade: v0.87.0 to the okderators 4.21 code (about upstream v0.85.1) - "yes, ok with downgrade".
Backnet: the handler re-applies every NNCP on start, so a short blip on the Ceph storage network is possible, one node
at a time and watched - "yes its acceptable".
Method: "i want to use the same approach as for logging".
4.22 catalog route: keep the deploy workflow's bot catalog PR, pointed at catalog `release-4.22` (`catalog_branch:
release-4.22`), and follow up on the bot's PR with our entry change.
Later in-place handler changes (test build to official 4.21, 4.21 to 4.22 after the hop): a watched rolling update, not
gated per node; per-node gating applies to the initial switch only.

## 2026-10-23: recon summary (read-only; all of it re-derivable from the sources)

Why the okderators bundle fails: pipeline PR #19 was meant to drop the ImageStream from the bundle. Upstream
`hack/ocp-update-bundle-manifests.sh` (line 63) writes it as the extensionless `manifests/stable/manifests/image-references`;
#19's `find manifests/stable -name '*.yaml'` never matches it, so the bundle still ships `kind: ImageStream`, which
OKD's OLM rejects (`UnsupportedResource`, okderators-catalog-index#45). Also: the 4.22 catalog bundle is built from
4.20 code (pipeline `release-4.22` gitlinks are 4.20 commits, `.gitmodules` says release-4.21), and the 4.21 bundle
from a 4.20 gitlink that only supports OwnNamespace/SingleNamespace, while this cluster's OperatorGroup is
AllNamespaces. The 4.21 code at `3af39b8` does support AllNamespaces. Both "Deploy NMState" runs failed before the bundle
step (main 2026-09-23; release-4.21 2026-10-22 on a quay push permission only the maintainers can grant).

What the okderators code already fixes vs community v0.87.0 (source.md): handler SCC `use` in the ClusterRole
(`IsOpenShift` hardcoded true), the `apiservers` read (not needed on 4.21, granted on 4.22), the `prometheus-k8s`
RoleBinding subject (`MONITORING_NAMESPACE=openshift-monitoring`), and the metrics NetworkPolicies.

Metrics root cause on community v0.87.0: `allow-metrics-ingress-8443` / `-443` NetworkPolicies
(`deploy/handler/network_policy.yaml`, lines 37-77) allow ingress only `from` the namespace `{{ .MonitoringNamespace }}`,
and that is filled from `MONITORING_NAMESPACE`, which the community CSV sets to `monitoring` (upstream Makefile default).
On OKD Prometheus lives in `openshift-monitoring`, so the scrape is dropped by the NetworkPolicy. The restriction
arrived upstream in c9752755 (#1555, 2026-07-21), first in v0.87.0. The `TLS handshake error ... EOF` log lines are the
kubelet's `tcpSocket` probes on the TLS port, about 12/min, cosmetic, and stay on the okderators build too. An
untested alternative on the community build: Subscription `spec.config.env MONITORING_NAMESPACE=openshift-monitoring`.

Switch facts (switch.md): the NMState CR has no finalizer, every operand object (including the MWC, VAP, ClusterRoles,
ConsolePlugin) is garbage-collected through its ownerReference to the CR; CRDs, NNCP/NNCE/NNS and the `nmstate` namespace
survive a CR delete and nothing changes on the nodes. A fresh handler re-applies every NNCP and calls NetworkManager
`Reapply` on every listed interface. The okderators MWC has two webhooks with the default `failurePolicy: Fail`, so
dead webhook pods block NNCP create/update and ArgoCD's dry-run diff. The new operator force-applies PSA `privileged` on
its namespace, so the chart's `restricted` label would ping-pong under selfHeal. There is no OLM edge from v0.87.0
(skipRange `>=4.3.0 <4.21.0`), so the switch is a CSV removal and a resubscribe. Safe order: CR deleted, old operand
gone, old CSV removed, then the new operator sees a new CR. Never disable the root-app entries (`enabled: false`): the
resources-finalizer would cascade-delete the Namespace, the CR and the NNCPs.

## 2026-10-23: Task 1, pins and upstream state

Commands (GitHub reads with `GH_TOKEN="$GITHUB_PERSONAL_ACCESS_TOKEN" gh`, sandbox off; git reads in the existing clones
after `git fetch`):

    gh api repos/openshift/kubernetes-nmstate/branches/release-4.21 --jq .commit.sha
    gh api repos/openshift/kubernetes-nmstate/compare/release-4.21...<sha> --jq .status      # identical
    git -C pipeline ls-tree origin/<b> nmstate/operator nmstate/console-plugin
    git -C pipeline show origin/<b>:.gitmodules
    git -C catalog-index show upstream/<b>:catalog/kubernetes-nmstate-operator/kubernetes-nmstate-operator.yaml
    <bundle file> | python3 -I decode.py        # base64-decode every olm.bundle.object, list kinds

Upstream heads to pin (all six `compare ... = identical`):

| branch | kubernetes-nmstate | nmstate-console-plugin |
|---|---|---|
| release-4.20 | 6ecae5d514c0c1b76f452ec0af37c49d17b0c79e (2026-08-26) | 29b58cee99e828f4d87133125e2b901ddb0ad310 (2026-10-21) |
| release-4.21 | bc318d1723e2977b55007d84f877f97b2960709d (2026-10-12) | f280b31233a23be26f3f7aeede6b268b06d127ef (2026-10-21) |
| release-4.22 | 1d6d332026b97b6e48d1aff79ad442f9f0a86bd6 (2026-10-12) | 25b8f8153e3f32a913b809bf70a9cb03eb4c3bfa (2026-10-20) |

Pipeline gitlinks today (operator / plugin / `.gitmodules` branch):

| pipeline branch | operator | plugin | branch in .gitmodules |
|---|---|---|---|
| main | fffb76d | c5a1971 | release-5.0 |
| release-4.22 | b29ee7b | 0fd2bc0 | release-4.21 |
| release-4.21 | 3af39b8 | 3a7e261 | release-4.21 |
| release-4.20 | b29ee7b | 0fd2bc0 | release-4.20 |

release-4.22 carries release-4.20 commits (operator 8 behind release-4.20, plugin 47 behind); release-4.21's operator
is 2 commits and its plugin 30 commits behind the 4.21 heads. `nmstate/build.sh` is byte-identical on main, 4.21 and
4.22 (blob 42fe10c); release-4.20's is older (e2512c1), with no ImageStream line.

The failing state, decoded from the catalogs (`upstream/release-4.2x`, catalog/kubernetes-nmstate-operator/):

    release-4.20: kubernetes-nmstate-operator.v4.20.0-2025-12-27-212436  CRD nmstates.nmstate.io, ImageStream, CSV
    release-4.21: kubernetes-nmstate-operator.v4.21.0-2026-05-05-165851  CRD nmstates.nmstate.io, ImageStream, CSV
    release-4.22: kubernetes-nmstate-operator.v4.22.0-2025-12-14-152353  CRD nmstates.nmstate.io, ImageStream, CSV

All three CSVs carry skipRange `>=4.3.0 <4.20.0` and installModes OwnNamespace and SingleNamespace only. The 4.22 bundle's
CSV `createdAt` is 2026-06-23 (a 4.20-content build under a December name). Channel `alpha` entries: 4.20 has the one
bundle; 4.21 has its bundle skipping `...v4.20.0-2025-12-27-212436`; 4.22 has its bundle skipping
`...v4.21.0-2026-05-05-165851`.

Finding that changes the recon: anonymous pulls from `registry.ci.openshift.org` work, the earlier 401 was a missing
token step. `GET /v2/` returns `WWW-Authenticate: Bearer realm="https://registry.ci.openshift.org/openshift/token"`
(no service), `GET <realm>?scope=repository:origin/scos-<v>:pull` returns a token, and then the manifest GET returns
200 for `scos-4.20`, `4.21`, `4.22` and `5.0` `:base-stream9`. amd64 digests: 4.20 sha256:7e75ff82..., 4.22
sha256:b24cab40..., 5.0 sha256:651b9784...; 4.21 is a single schema2 manifest (sha256:d286077d...), architecture not
confirmed from here. `ubi9/go-toolset:1.25` is a manifest list with amd64 sha256:0706c592....

`release-4.20` has `.github/workflows/operator-deploy.yaml` (`workflow_call`, inputs `operator` and `base_registry`) and
no `nmstate-deploy.yaml`. `deploy/handler/namespace.yaml` at the release-4.21 head (identical to the current gitlink's):
annotation `openshift.io/node-selector: ""`; labels `name`, PSA `enforce`/`audit`/`warn` = `privileged`, and
`openshift.io/cluster-monitoring: "true"` (annotation and monitoring label are under `IsOpenShift`, hardcoded true).
Full table with every 40-character SHA: pins.md in the session scratchpad.

## 2026-10-23 — the ImageStream fix

`nmstate/build.sh` removes the ImageStream with `find manifests/stable -name '*.yaml' -exec grep -l 'kind: ImageStream' {} \; | xargs rm -f`. Upstream `hack/ocp-update-bundle-manifests.sh:63` writes it with `cat > ${BUNDLE_DIR}/manifests/image-references <<EOF` — no extension — so the find never matched. Wrote a fixture test (`imagestream-test.sh <build.sh>`) that builds `manifests/stable/manifests/{image-references, ...clusterserviceversion.yaml, nmstate.io_nmstates.yaml}`, extracts the removal line (between `# Remove ImageStream` and `podman build`), runs it, and asserts.

Failing, against origin/main:

    removal command under test: find manifests/stable -name '*.yaml' -exec grep -l 'kind: ImageStream' {} \; | xargs rm -f
    FAIL: image-references still present

New line (content match, `-delete` is in both GNU and BSD find, exits 0 on no match, no xargs):

    find manifests/stable/manifests -type f -exec grep -q '^kind: ImageStream' {} \; -delete

Passing:

    case with-ImageStream: exit=0
    case without-ImageStream: exit=0
    PASS

`bash -n nmstate/build.sh` clean. Against release-4.20's build.sh (no removal line) the test fails with "no ImageStream removal line". Commit on pipeline branch `nmstate-bundle-fix`: a005aed `[nmstate] Remove the ImageStream from the bundle` (not pushed).

## 2026-10-23 — release branches

The ImageStream fix lives on `nmstate-bundle-fix` (a005aed, from `origin/main`). Each release branch gets the same `nmstate/build.sh`, release-matched submodule pins, and (4.22, 4.20) workflow/builder changes. Local branches in the pipeline clone, from `origin/release-4.N` after `git fetch origin`; not pushed yet.

Heads were re-checked right before committing with `git ls-remote https://github.com/openshift/<repo>.git refs/heads/release-4.N` (the `gh api .../compare` call returned 404 with this token; ls-remote of the branch head is the same fact): all six equal the pins.md section 1 values, none moved.

Commands per branch (v = 4.22, 4.21, 4.20):

    git checkout -b nmstate-bundle-fix-$v origin/release-$v
    git checkout nmstate-bundle-fix -- nmstate/build.sh
    git config -f .gitmodules submodule.nmstate/operator.branch release-$v      # and console-plugin
    git update-index --add --cacheinfo 160000,<sha>,nmstate/operator            # and console-plugin

RED before (imagestream-test.sh on each branch's own build.sh): 4.22 and 4.21 `FAIL: image-references still present`; 4.20 `FAIL: no ImageStream removal line`. 4.22 `nmstate-deploy.yaml` pushed on `main`; gitlinks were the 4.20 commits (4.22) / 4.21 older commits.

| branch | commits |
|---|---|
| nmstate-bundle-fix-4.22 | dc9c983 Remove the ImageStream from the bundle; ba19f6c Update submodules to release-4.22; 1a8d210 Build release-4.22 with Go 1.25 and npm; 06ea056 Deploy from release-4.22 to catalog release-4.22 |
| nmstate-bundle-fix-4.21 | c3f65f4 Remove the ImageStream from the bundle; 4657706 Update submodules to release-4.21 |
| nmstate-bundle-fix-4.20 | 51319a5 Remove the ImageStream from the bundle; e4ce05d Update submodules to release-4.20; 7da874a Add deploy workflow |

Pins: 4.22 operator 1d6d332, plugin 25b8f81; 4.21 operator bc318d1, plugin f280b31; 4.20 operator 6ecae5d, plugin 29b58ce.

4.22 Containerfiles: operator and handler go-toolset 1.24 -> 1.25; console-plugin takes main's build steps (`ENV CYPRESS_INSTALL_BINARY=0`, `npm ci && npm run build`, no yarn install); final FROM stays `scos-$OCP_SHORT`. 4.22 workflow: push branch `release-4.22`, `with: catalog_branch: release-4.22` (release-4.22's operator-deploy.yaml declares `catalog_branch`). 4.20 workflow is release-4.21's file with `release-4.20`; release-4.20's operator-deploy.yaml declares only `operator` and `base_registry`, so only `operator` is passed.

GREEN after, per branch: `git diff nmstate-bundle-fix -- nmstate/build.sh` empty; gitlinks and `.gitmodules` branches as above; `imagestream-test.sh` PASS on all three.

release-4.20 `build.sh` vs the fixed file: the only difference is the ImageStream removal (the 4 added lines: two comments, the `find ... -delete` line, a blank). No other line changes, so nothing depends on 4.20's `common.sh`. (release-4.20's old blob e2512c1 had no ImageStream line.)

## 2026-10-23 — the nmstate build Job

`tests/okderators-nmstate-build/` is the GitOps build Job (`tests/okderators-gitops-build/`) copied and
pointed at the pipeline's `nmstate/build.sh`. The mechanics are unchanged and byte-compatible: the
`STEP … START|END`, `DISK`, `PUSHED <ref>@<digest> <bytes>`, `CHECK <name> PASS|FAIL <detail>` and
`RESULT PASS|FAIL` lines, the contract and log files on the PVC, the shared `flock` on `/work/.lock`,
the registry guard (nothing pushed outside `zot.apps.okd.sudops.pl/okd-test`, no tag pushed twice), the
unconditional `podman system prune -af` with `DISK` before and after at the start of a full run, and
the tool pins. It reuses the `okd-build` namespace, the `builder` SA and PVC `build-storage` that the
logging directory owns; its kustomization only generates ConfigMap `nmstate-build-scripts`. Job
`nmstate-build-<MODE>-<DATE>`, log files `nmstate-build-<MODE>-<DATE>.{log,contract}`, reader pod
`nmstate-log-reader`.

What differs, and why:

- Two modes, `full` and `catalog`. No `check`: every pipeline branch (`nmstate-bundle-fix` from
  `main`, `nmstate-bundle-fix-4.22`, `-4.21`, `-4.20`) pins different operator code, so each gets its
  own full run with its own `DATE`. `PIPELINE_BRANCH` has no default. Each branch builds with its own
  `common.sh` `OKD_VERSION`, and `csv-name` takes `MAJOR.MINOR` from it (the `main` branch builds
  `kubernetes-nmstate-operator.v5.0.0-<DATE>`). `OKD_VERSION` stays empty: an override that leaves the
  branch's release ends the run at `gitmodules-branch`, before anything is built.
- The only external image is `IMG_KUBE_RBAC_PROXY`, from the payload, by digest.
- `gettext` is gone from the tool list: nothing in `nmstate/build.sh` or kubernetes-nmstate's Makefile
  and `hack/` runs `envsubst`.
- The checks are new (below). The GitOps `csv`, `skip-range`, `no-replaces`, `branding` and `provider`
  checks are dropped; the upstream bundle script adds `operators.openshift.io/valid-subscription:
  "false"`, which the GitOps branding check would have failed.
- The bundle is checked twice: as `opm render` objects and as the pushed image's files. The bug is
  `hack/ocp-update-bundle-manifests.sh` writing `manifests/image-references` (a `kind: ImageStream`
  heredoc) without an extension, so `find manifests/stable -name '*.yaml'` never matched it. The Job
  copies the pushed bundle with `skopeo copy docker://<repo>@<digest> dir:...`, unpacks the layers and
  greps the files.
- `catalog-edit.sh` takes one bundle per catalog branch (`BUNDLES='release-4.21=<ref@digest> …'`) and
  reads the per-branch values from `catalog-branches.tsv` instead of constants: `REMOVE` (the channel
  entries before the edit, whose entries and bundle files go), `SKIPS` (the new entry's skips) and
  `INSTALLED` (CSVs the walker starts from; `{DATE-1d}` / `{DATE+1d}` are the new bundle's DATE shifted
  by a day). `release-4.21` and `release-4.22` hold the plan's values; `release-4.20` holds that
  branch's current head, `kubernetes-nmstate-operator.v4.20.0-2025-12-27-212436`, its only entry, as
  both `REMOVE` and `SKIPS`, with `INSTALLED` `kubernetes-nmstate-operator.v4.20.0-{DATE-1d}`. A row
  holding `TO-FILL` (how the 4.20 row started, before that head was read) stops a catalog run before
  any edit.
  The edit replaces the broken entry instead of appending: the bundle file is written the way
  `hack/add-bundle.sh` writes it (`echo "$(opm render <bundle>@<digest> -o yaml)"`, without running the
  script, whose `podman create` fails on a `FROM scratch` bundle), the old bundle files are `git rm`ed,
  and the `alpha` `entries:` block is replaced as text by one entry with `skips` and
  `skipRange: '>=4.3.0 <4.N.0-<DATE>'`. `yq` then proves the entries are exactly that one and that the
  rest of the package file is the same documents.
- `catalog-walk.py` is byte-identical to the GitOps copy.

MODE=full checks, in run order:

| check | asserts |
|---|---|
| `gitmodules-branch` | right after the clone: `.gitmodules` declares `branch = release-<OCP_SHORT>` for both nmstate submodules, `OCP_SHORT` being `MAJOR.MINOR` of the `OKD_VERSION` in effect (`main`: `5.0` and `release-5.0`); a FAIL ends the run there |
| `operator-commit` | after `build_containers`, `nmstate/operator` `HEAD` = the branch's recorded gitlink, clean tree, no patch. The operator Containerfile sets no commit label and the repository's `.dockerignore` drops `.git`, so the image cannot name its own commit; this proves the tree the pipeline's `init` checked out (a commit-like label appearing in the Containerfile fails the check until it compares that label) |
| `nmstate-rpm` | `rpm -q nmstate` in the built handler image, recorded |
| `bundle-objects` | exactly CRD `nmstates.nmstate.io` + one CSV, and two files in `manifests/` |
| `no-imagestream` | no `ImageStream` object, no `kind: ImageStream` in any bundle file, no `image-references` file |
| `no-redhat-registry` | no `registry.redhat.io` (or the engineering proxy, brew) in the CSV, the objects, the files or the labels |
| `csv-name` | `kubernetes-nmstate-operator.v<MAJOR>.<MINOR>.0-<DATE>`, `spec.version` and the `olm.package` version |
| `csv-code-release` | the release the operator code declares: `spec.labels.olm-status-descriptors` = `kubernetes-nmstate-operator.vX.Y.0` and the `olm.skipRange` upper bound `<X.Y.0`, X.Y from `OKD_VERSION`. Both come from kubernetes-nmstate's CSV base at the gitlink, untouched by the pipeline |
| `images-by-digest` | every relatedImage, container image, `*_IMAGE`/`RELATED_IMAGE_*` env value and `containerImage` is `@sha256:`; the built ones are this run's digests under `<BASE_REGISTRY>/nmstate/` and all three are referenced; kube-rbac-proxy exactly |
| `install-modes` | recorded; `AllNamespaces` required (the homelab OperatorGroup is `spec: {}`) except on a 4.20 build |
| `operator-sdk-validate` | `operator-sdk bundle validate <unpacked dir> -o json-alpha1` passes |

MODE=catalog checks per branch: `branch-data`, `bundle`, `no-imagestream` (all three before any clone),
`negative-control-imagestream` (the unedited head bundle, through the same ImageStream count, must have
one), `bundles`, `edit`, `opm-validate`, `walk`, `negative-control-skiprange` (the entry without
`skipRange` still passes `opm validate`, and the walker must report exactly the `INSTALLED` CSVs that
`SKIPS` does not name as stranded), then `opm-validate-image` and `catalog-image` for
`<BASE_REGISTRY>/nmstate-catalog:<DATE>` from the edited `release-4.21` tree, package
`kubernetes-nmstate-operator` only.

Checks before any cluster run (all on the Mac):

- `bash -n build.sh`, `bash -n catalog-edit.sh`: OK. `python3 -I -m py_compile catalog-walk.py`: OK.
- `kubectl kustomize tests/okderators-nmstate-build/ | kubeconform -strict -ignore-missing-schemas`:
  `Valid: 1` (ConfigMap `okd-build/nmstate-build-scripts`, keys `build.sh`, `catalog-branches.tsv`,
  `catalog-edit.sh`, `catalog-walk.py`). The same for the `oc process --local` Job and for
  `log-reader.yaml`. (kubeconform needed the sandbox off: its schema download failed TLS verification
  through the sandbox proxy.)
- `KUBECONFIG=~/.kube/config-readonly oc diff -k tests/okderators-nmstate-build/` fails as it did for
  GitOps: `configmaps is forbidden: User "system:serviceaccount:automation:claude-reader" cannot create
  resource "configmaps" in API group "" in the namespace "okd-build"` (the server-side dry-run counts as
  create). Instead: `oc -n okd-build get configmap nmstate-build-scripts` returns NotFound; the namespace,
  SA `builder`, RoleBinding `builder-scc-privileged` and PVC `build-storage` (Bound, 100Gi) exist; the
  ConfigMaps there are `build-scripts` and `gitops-build-scripts`; no Jobs or pods.
- Walker unit run on a hand-made two-entry FBC (old entry
  `kubernetes-nmstate-operator.v4.21.0-2026-05-05-165851`, head `v4.21.0-2026-10-23-120000` with `skips`
  and `skipRange: '>=4.3.0 <4.21.0-2026-10-23-120000'`), installed `v4.21.0-2026-10-22-120000` and
  `v4.20.0-2025-12-27-212436`:
  `PASS 2 entries + 2 CSVs absent from the channel reach kubernetes-nmstate-operator.v4.21.0-2026-10-23-120000`.
  The same file without `skipRange`: exit 1,
  `FAIL stranded: kubernetes-nmstate-operator.v4.21.0-2026-10-22-120000 (absent from the channel) dead ends: kubernetes-nmstate-operator.v4.21.0-2026-10-22-120000`.
- `catalog-edit.sh` in test mode against the real `release-4.20`/`-4.21`/`-4.22` catalog files
  (okderators-catalog-index upstream, via a local bare mirror) and test bundles made from each branch's
  broken head with the `ImageStream` object dropped and the CSV renamed to `…v4.N.0-2026-10-23-120000`:
  `release-4.21 release-4.22` with the committed data file, 19 checks PASS, 0 FAIL. The package-file diff
  is `+3 -1` per branch, for example on 4.21:

  ```
   entries:
  -  - name: kubernetes-nmstate-operator.v4.21.0-2026-05-05-165851
  +  - name: kubernetes-nmstate-operator.v4.21.0-2026-10-23-120000
       skips:
  +      - kubernetes-nmstate-operator.v4.21.0-2026-05-05-165851
         - kubernetes-nmstate-operator.v4.20.0-2025-12-27-212436
  +    skipRange: '>=4.3.0 <4.21.0-2026-10-23-120000'
  ```

  Both negative controls pass on both branches:
  `no-imagestream fails on the unedited head kubernetes-nmstate-operator.v4.21.0-2026-05-05-165851: 1 ImageStream object(s)`
  and `without skipRange opm validate passes and the walker reports stranded: kubernetes-nmstate-operator.v4.21.0-2026-10-22-120000`
  (4.22: both `v4.21.0-2026-10-22-120000` and `v4.21.0-2026-10-24-120000`). After the `release-4.20`
  row was filled, the committed data file on all three branches (`CATALOG_BRANCHES='release-4.21
  release-4.22 release-4.20'`, upstream heads release-4.20 `bfbb297`, release-4.21 `6c737c9`,
  release-4.22 `252d764`): exit 0, 28 PASS, 0 FAIL. On 4.20 the walk is
  `1 entries + 1 CSV absent from the channel reach kubernetes-nmstate-operator.v4.20.0-2026-10-23-120000`,
  the skipRange control reports `kubernetes-nmstate-operator.v4.20.0-2026-10-22-120000` stranded, and
  the package-file diff is `+4 -1` (the old entry had no `skips:` line):

  ```
   entries:
  -  - name: kubernetes-nmstate-operator.v4.20.0-2025-12-27-212436
  +  - name: kubernetes-nmstate-operator.v4.20.0-2026-10-23-120000
  +    skips:
  +      - kubernetes-nmstate-operator.v4.20.0-2025-12-27-212436
  +    skipRange: '>=4.3.0 <4.20.0-2026-10-23-120000'
  ```
- Failure paths: the data file while the `release-4.20` row was still `TO-FILL` →
  `branch-data-release-4.20 FAIL row incomplete`, stopped before any clone; a bundle that keeps the `ImageStream` → `bundle-… FAIL` and
  `no-imagestream-… FAIL`, stopped; a `REMOVE` that does not match the catalog → `edit-… FAIL channel alpha
  entries before the edit are […]`; a `BUNDLES` ref without a digest, a missing branch in `BUNDLES` and a
  push target outside zot `okd-test/` each stop the script with an `ERROR` line.
- The file-level checks of `build.sh` (`bundle-objects`, `no-imagestream`, `no-redhat-registry`,
  `operator-sdk-validate`; the functions sourced unchanged from `build.sh` under bash 3.2) on a directory
  shaped like an unpacked bundle: the broken 4.21 catalog bundle (with an extensionless
  `manifests/image-references`) fails three of them, and `operator-sdk` v1.36.1 itself rejects it with
  `Error: Value image.openshift.io/v1, Kind=ImageStream: unsupported media type registry+v1 for bundle object`;
  the fixed test bundle passes all four (operator-sdk: `passed: true`, one `minKubeVersion` warning).

Not run before the cluster: `build.sh` itself (it needs bash 4.3 namerefs and associative arrays, podman
and the registries), so `operator-commit`, `nmstate-rpm`, `csv-name`, `images-by-digest`,
`install-modes` and the `skopeo copy … dir:` unpack are exercised only by their jq filters and by the
first full run.

Review fix, same day. The first version could not catch code from the wrong release: `csv-name` takes
`MAJOR.MINOR`, `OCP_DATE` and the CSV name from the same sourced `common.sh`, and `operator-commit` only
proves `HEAD` is the gitlink. The 2026-05-05 4.21 bundle, 4.20 code named `v4.21.0`, would have passed both,
and only `install-modes` would have caught it, by accident. Two checks now close that.
`csv-code-release` reads the release the code itself declares. kubernetes-nmstate's CSV base at each gitlink
carries `spec.labels.olm-status-descriptors` and `olm.skipRange` for its own release, and the pipeline does not
touch either. `gitmodules-branch` stops a run whose `OKD_VERSION` contradicts the branch before anything is
built. Both were run under bash 3.2, sourced unchanged from `build.sh`:

```
nmstate-bundle-fix fffb76d: CHECK csv-code-release PASS release 5.0 code: olm-status-descriptors kubernetes-nmstate-operator.v5.0.0, olm.skipRange '>=4.3.0 <5.0.0'
nmstate-bundle-fix-4.22 1d6d332: CHECK csv-code-release PASS release 4.22 code: ... v4.22.0, '>=4.3.0 <4.22.0'
nmstate-bundle-fix-4.21 bc318d1: CHECK csv-code-release PASS release 4.21 code: ... v4.21.0, '>=4.3.0 <4.21.0'
nmstate-bundle-fix-4.20 6ecae5d: CHECK csv-code-release PASS release 4.20 code: ... v4.20.0, '>=4.3.0 <4.20.0'
release-4.21 head v4.21.0-2026-05-05-165851 as 4.21: CHECK csv-code-release FAIL olm-status-descriptors kubernetes-nmstate-operator.v4.20.0 (want kubernetes-nmstate-operator.v4.21.0), olm.skipRange '>=4.3.0 <4.20.0' upper bound '<4.20.0' (want <4.21.0)
release-4.22 head v4.22.0-2025-12-14-152353 as 4.22: CHECK csv-code-release FAIL ... v4.20.0 (want ...v4.22.0) ... (want <4.22.0)
4.21 code (bc318d1) as 4.22: CHECK csv-code-release FAIL ... v4.21.0 (want ...v4.22.0) ... (want <4.22.0)
nmstate-bundle-fix: CHECK gitmodules-branch PASS nmstate/operator=release-5.0 nmstate/console-plugin=release-5.0, the release of OCP_SHORT 5.0
nmstate-bundle-fix-4.22 / -4.21 / -4.20: CHECK gitmodules-branch PASS (release-4.22 / release-4.21 / release-4.20)
nmstate-bundle-fix-4.21 with OKD_VERSION 4.22: CHECK gitmodules-branch FAIL nmstate/operator=release-4.21 nmstate/console-plugin=release-4.21 in .gitmodules, want release-4.22
nmstate-bundle-fix (main) with OKD_VERSION 4.21: CHECK gitmodules-branch FAIL nmstate/operator=release-5.0 nmstate/console-plugin=release-5.0 in .gitmodules, want release-4.21
origin/release-4.22 today (.gitmodules says release-4.21): CHECK gitmodules-branch FAIL ... want release-4.22
```

The three built okderators catalog bundles behave as expected. The 4.20 head is 4.20 code named `v4.20.0` and
passes. The 4.21 head (2026-05-05) and the 4.22 head (2025-12-14) are both 4.20 code under a later name and
both fail. The README no longer suggests overriding `OKD_VERSION`.

## 2026-10-23, 16:50Z — paused before the first build

Tasks 1-4 are done and reviewed: the pins and recon, the ImageStream fix on `main`
(`nmstate-bundle-fix` a005aed), the three release branches (4.22 06ea056, 4.21 4657706, 4.20 7da874a, all on the fork),
and the build Job (`tests/okderators-nmstate-build/`, 6c4a41c). The Job's first review caught a gap: nothing proved
the operator code came from the release the branch claims, which is exactly the bug the current 4.21 and 4.22
catalog bundles have. Two checks close it: `csv-code-release` (the CSV base's `olm-status-descriptors` and
`olm.skipRange` upper bound must name the branch's release) and `gitmodules-branch` (both nmstate submodules must
declare `release-${OCP_SHORT}`, checked before anything builds).

The first run waits for me. Starting the Job is an `oc apply -k` plus an `oc process | oc create`; both are on the
repo's Claude deny list, and I was on a remote session with no shell to run them. Zot had 15.7 GiB free.

## 2026-10-23 evening — full builds: 4.21 and 4.22 pass, 4.20 stopped by CentOS metadata

Task 5 runs one `MODE=full` build per pipeline branch, 4.21 first, a new DATE each, deleting each finished Job before
the next. The operator ran each Job from the Mac:

```bash
oc apply -k tests/okderators-nmstate-build/                   # ConfigMap nmstate-build-scripts, once
oc -n okd-build delete job nmstate-build-full-<previous DATE> && {
  DATE=$(date -u +%Y-%m-%d-%H%M%S)
  oc process --local -f tests/okderators-nmstate-build/job-template.yaml \
    -p MODE=full -p PIPELINE_BRANCH=nmstate-bundle-fix-4.21 -p DATE=$DATE \
    | oc -n okd-build create -f - && echo DATE=$DATE; }
```

I followed each log read-only and collected the `STEP`/`CHECK`/`RESULT` lines.

| Branch | DATE | Result | Wall time | `build_containers` |
|---|---|---|---|---|
| `nmstate-bundle-fix-4.21` | 2026-10-23-181845 | `RESULT PASS full`, 11/11 CHECK | 59 min | 47 min 40 s |
| `nmstate-bundle-fix-4.22` | 2026-10-23-195655 | `RESULT PASS full`, 11/11 CHECK | 24 min | 14 min 24 s |
| `nmstate-bundle-fix-4.20` | 2026-10-23-202635 | `RESULT FAIL build_containers (exit 1)` | 10 min | failed in the handler image |

The 4.21 result is what the cluster will install:

```
CHECK gitmodules-branch PASS nmstate/operator=release-4.21 nmstate/console-plugin=release-4.21, the release of OCP_SHORT 4.21
CHECK operator-commit PASS nmstate/operator built from bc318d1723e2977b55007d84f877f97b2960709d = the recorded gitlink (.gitmodules branch release-4.21), clean tree, no patch; the Containerfile sets no commit label
CHECK nmstate-rpm PASS nmstate-2.2.62-3.el9.x86_64 in .../okd-test/nmstate/handler:4.21.0-2026-10-23-181845
CHECK bundle-objects PASS objects CustomResourceDefinition/nmstates.nmstate.io ClusterServiceVersion/kubernetes-nmstate-operator.v4.21.0-2026-10-23-181845
CHECK no-imagestream PASS no ImageStream object in opm render, no ImageStream in the bundle image's files, no image-references file
CHECK no-redhat-registry PASS ...
CHECK csv-name PASS kubernetes-nmstate-operator.v4.21.0-2026-10-23-181845 (OKD_VERSION 4.21.0-okd-scos.10)
CHECK csv-code-release PASS release 4.21 code: olm-status-descriptors kubernetes-nmstate-operator.v4.21.0, olm.skipRange '>=4.3.0 <4.21.0'
CHECK images-by-digest PASS 8 refs, all @sha256 ...
CHECK install-modes PASS OwnNamespace=true SingleNamespace=true MultiNamespace=false AllNamespaces=true
CHECK operator-sdk-validate PASS operator-sdk v1.36.1 bundle validate: passed, 1 warnings, 0 errors
RESULT PASS full 2026-10-23-181845
```

`no-imagestream` is the fix itself: the bundle has two objects and no `image-references` file. The `operator-sdk`
warning is `csv.Spec.minKubeVersion is not informed`. Bundles:

- 4.21: `okd-test/nmstate/bundle:4.21.0-2026-10-23-181845@sha256:753da256c9a3b17d10ecd158d7cfec5d6d6bbde49af7610eeaf729c66fef43cc`
- 4.22: `okd-test/nmstate/bundle:4.22.0-2026-10-23-195655@sha256:284ebfeaa858342c0768c850b84aee0c36adcfe3fa84560392af26882df8d724`

The repository is `bundle`, not `operator-bundle`.

4.22 is the retarget at work. Upstream `release-4.22` gitlinks are 4.20 commits; this build is
`kubernetes-nmstate-operator.v4.22.0-2026-10-23-195655` from `1d6d332`, with `csv-code-release` reading
`v4.22.0` / `<4.22.0`. It has 7 image refs to 4.21's 8. The 4.22 CSV no longer sets `KUBE_RBAC_PROXY_IMAGE`; 4.21
sets it to `quay.io/okd/scos-content@sha256:db030f09…`. That is upstream `release-4.22` commit `f1f0cda5`
"OCPBUGS-127277: operator: remove unused kube-rbac-proxy image plumbing (#1543)". I checked it by pulling both
bundle CSVs from zot. The 4.22 handler ships the same `nmstate-2.2.62-3.el9` as 4.21.

One wording bug in my own check. The `images-by-digest` PASS line ends with "external <scos-content ref>". That is the
external ref the check *allows* (from the payload), not one it found. On 4.22 the CSV has none. The verdict logic is
right; the wording gets fixed with the next `build.sh` change.

### 4.20: CentOS Stream 9 BaseOS metadata

The handler image's `RUN dnf -y update && dnf -y install nmstate iputils iproute` failed:

```
CentOS Stream 9 - BaseOS                        139  B/s | 2.1 kB     00:15
Errors during downloading metadata for repository 'baseos':
  - Downloading successful, but checksum doesn't match. Calculated: 2e8b57757552f85c…(sha512)  Expected: 6ff5c00467839a…
Error: Failed to download metadata for repo 'baseos': Cannot download repomd.xml: Cannot download repodata/repomd.xml: All mirrors were tried
```

The other repo error in that block, `rhel-9-server-ose` at `http://base-4-20-rhel9.ocp.svc/...`, is in all three
builds. It is a CI-internal repo in the `scos-*:base-stream9` images, and dnf skips it each time (`Ignoring repositories:
rhel-9-server-ose`). It is not the cause.

From the Mac, with `python3 -I` and urllib (read-only):

| Source | `repomd.xml` sha512 | Size |
|---|---|---|
| metalink `centos-baseos-9-stream` x86_64, timestamp 2026-10-23 17:48:56Z | expects `6ff5c00467839a…`, no alternates | 2142 |
| five mirrors from that metalink (20:4xZ) | `2e8b57757552f8…`, newest data 2026-10-21 20:59Z | 2142 |
| `mirror.stream.centos.org` (master), 20:4xZ | `2e8b57757552f8…` | 2142 |
| `mirror.stream.centos.org`, 21:02Z | `346a4df8ef6e4a…` | — |

The metalink expects a checksum that not even the master served. The master has since moved to another file, and the
metalink is still the 17:48Z one. That is CentOS infrastructure, not the pipeline or the fix. The 4.21 run (about
18:30Z) and the 4.22 run (about 20:05Z) passed the same `dnf` step. Building `main` now would hit the same step, so
4.20 and `main` wait until the metalink matches the master. Nothing was pushed for 4.20; the failed Job is deleted.

### Pod start on node5

The 4.21 and 4.22 pods each sat about 4.5 min in `CreateContainerError` on node5. 4.21 logged `stream terminated by
RST_STREAM with error code: CANCEL`, 4.22 `context deadline exceeded`. Each started on kubelet's retry. The GitOps
catalog run on 10-22 did the same. The 4.20 pod, also on node5, started in about a minute. The pod is `privileged`
SCC with no `seLinuxOptions`, so a volume relabel is unlikely. Without node-log access the cause stays open. It costs
minutes, not runs.

zot: 15.4 GiB free before, 16.1 GiB after both builds.

Stopped here for the night (operator, 21:05Z). Next: re-run 4.20 and `main` once CentOS has fixed its metadata. Then
one `MODE=catalog` run for release-4.20/4.21/4.22, Task 7, and the switch in a daytime window.

## 2026-10-26 — resuming 4.20: CentOS is fixed, the build image is gone

The CentOS check from the pause now matches:

```
$ python3 -I check-centos-metalink.py
MATCH master 346a4df8ef6e4a metalink expects ['346a4df8ef6e4a'] metalink timestamp 2026-10-23 20:06Z
```

`okd-build` was empty, the `nmstate-build-scripts` ConfigMap unchanged since it was applied, zot at 16.2 GiB free. The
operator started the 4.20 run (`nmstate-build-full-2026-10-26-112744`, 11:27:44Z). Its pod never started:

```
ErrImagePull: ... reading manifest sha256:dc02649067d5... in zot.apps.okd.sudops.pl/podman/stable:
  repository name not known to registry]): quay.io/podman/stable@sha256:dc02649067d5...:
  reading manifest sha256:dc02649067d5... in quay.io/podman/stable: manifest unknown
```

Every build Job here (logging, gitops, nmstate) and its log reader pinned
`quay.io/podman/stable:v5.8.9@sha256:dc02649067d5…`, the manifest list the tag pointed at on 2026-10-20. quay's tag
history shows why that stopped working:

```
sha256:2a53680d80c9 from 2026-10-26 03:46Z to -
sha256:55d98815a34b from 2026-10-23 03:43Z to 2026-10-26 03:46Z expired
sha256:4ed083a7631a from 2026-10-22 03:43Z to 2026-10-23 03:43Z expired
sha256:b1808d7a18da from 2026-10-21 03:41Z to 2026-10-22 03:43Z expired
sha256:dc02649067d5 from 2026-10-20 03:41Z to 2026-10-21 03:41Z expired
```

podman rebuilds `v5.8.9` every morning and quay expires the old manifest. The digest was the tag for one day, and five
days later quay no longer serves it. The 10-23 builds still ran because node5 had the image cached from the 10-20
logging build. The node5 image prune at 11:09Z the same morning (`blog-olmv1-catalog-cache-leak-draft.md`) removed
that cached copy, since no container was using it.

zot did not have it either. Its catalog holds images pulled by tag (14 tags of `immich-app/immich-server`) but no
repository that has only ever been pulled by digest: neither `podman/stable` nor `okd/scos-content` appears in it. So
a digest pin of a quay image that gets re-tagged lasts only as long as quay keeps the old digest, and re-pinning
to today's `2a53680d…` would have failed the same way within days.

Before fixing it I checked the prune had not exposed anything else the same way. Only one CronJob on the cluster
pins an image by digest, `openshift-image-registry/image-pruner` (`quay.io/okd/scos-content@sha256:24c90b37…`), and
quay still answers 200 for it.

The fix is our own copy in zot, which keeps what is pushed to it. linux/amd64 only, since all three nodes are amd64.
Today's index `2a53680d…` lists amd64 as `sha256:68e44184…`. Run by the operator on the Mac (`brew install skopeo`,
1.24.1):

```bash
skopeo copy --preserve-digests \
  docker://quay.io/podman/stable@sha256:68e4418474c7362e53000e1c6163bb4441c0ab15cf65d880cd6ffd2768143500 \
  docker://zot.apps.okd.sudops.pl/okd-test/podman/stable:v5.8.9-2026-10-26
```

`--preserve-digests` makes skopeo fail rather than rewrite the manifest. Read back from zot's registry API: the tag
resolves to `sha256:68e4418474c7…` (MATCH), a HEAD by digest returns 200, and the config says `linux amd64`, with
10 layers and 251 MB. All six manifests (`job-template.yaml` and `log-reader.yaml` in each of the three build directories)
now pin `zot.apps.okd.sudops.pl/okd-test/podman/stable:v5.8.9-2026-10-26@sha256:68e44184…`. Each rendered template
and each log reader passes `kubeconform -strict`. Cost: a build now needs zot up to start, which the push step
needed anyway.

## 2026-10-26 — 4.20 again: past CentOS, stopped by the console plugin's unlocked yarn install

With the build image fixed, the operator re-created the 4.20 run (`nmstate-build-full-2026-10-26-113855`). The pod
started 90 s after creation, with no `CreateContainerError` this time. The handler image's `dnf` step passed: the
CentOS metadata is fixed, and the `rhel-9-server-ose` `*.ocp.svc` lines are the same harmless error 4.21 and 4.22
print. The run then failed at 12:03:40Z in the console plugin image:

```
[1/2] STEP 4/4: RUN yarn install --frozen-lockfile && yarn build
yarn install v1.22.22
info No lockfile found.
...
/opt/app-root/src/node_modules/@openshift-console/dynamic-plugin-sdk-webpack/node_modules/webpack/lib/container/HoistContainerReferencesPlugin.js:224
					if (connection.module.is("external")) {
TypeError: connection.module.is is not a function
    ...
    at Compilation.seal (/opt/app-root/src/node_modules/webpack/lib/Compilation.js:3812:36)
```

Two webpacks in one process. The top-level copy (the one running `Compilation`) is pinned in the plugin's
`package.json` to `5.111.1`; `@openshift-console/dynamic-plugin-sdk-webpack` 4.20.0 depends on `webpack ^5.75.0`,
and yarn installed a newer copy under it. A plugin from that copy calls `Module.is()`, which `5.111.1` does not have.
I checked `lib/container/HoistContainerReferencesPlugin.js` at `v5.111.1`: it does not call `.is("external")`.

**Why yarn ran unlocked.** `info No lockfile found.` The pipeline's own `nmstate/images/console-plugin.Containerfile`
on `release-4.20` and `release-4.21` installs yarn and runs `yarn install --frozen-lockfile`, but
`openshift/nmstate-console-plugin` has no `yarn.lock` on those branches, only `package-lock.json`. Without a yarn
lockfile, `--frozen-lockfile` does not stop the install, so every build resolves fresh. Upstream's own `Dockerfile` on
the same commits runs `npm clean-install`. Upstream `main` of the pipeline already fixed this in `7c8e29f`
("[nmstate] Target OKD 5.0": "Build console-plugin with npm ci; upstream dropped yarn.lock"), and our 4.22 branch got
the same change on 10-23 (`1a8d210`), which is why 4.22 built. It never reached `release-4.20` or `release-4.21`.

Not explained: 4.21 built with the same yarn setup on 10-23 and passed. Its plugin pins the same webpack `5.111.1`,
and SDK 4.21.0 has the same `^5.75.0` range; webpack 5.112.2 was already published at 12:18Z that day. I have not
reproduced the 4.21 install to see how yarn laid it out, so "it got lucky" is a guess.

**Fix (operator's call: both branches).** Upstream's exact hunk from `7c8e29f`, applied in scratch worktrees
because the main clone's checked-out branch has unrelated deletions I did not want to carry:

```bash
git -C pipeline diff 7c8e29f5c~1 7c8e29f5c -- nmstate/images/console-plugin.Containerfile > npm-ci.patch
git -C wt/4.20 apply npm-ci.patch   # likewise wt/4.21
```

The resulting file is byte-identical to the 4.22 branch's. One commit per branch, `[nmstate] Build console-plugin
with npm ci`: `nmstate-bundle-fix-4.20` `7da874a..51ba5be`, `nmstate-bundle-fix-4.21` `4657706..6727222`, pushed to the
fork. The 4.20 and 4.21 PRs will each carry this commit. The 10-23 4.21 bundle came from the old Containerfile, so 4.21
is rebuilt too and the catalog run will use the new bundle.

### Do the logging and GitOps PRs have the same time bomb?

Both of today's failures were drift: a pin that quay expired, and an install with no lockfile. Neither needs a
rebuild to find, so instead of rebuilding eight branches I read the Containerfiles behind okd-operator-pipeline
#35-#42 for dependency installs and checked what each one locks against. None of those PRs has upstream CI checks;
upstream only builds after a merge.

- **Logging (#35-#38):** nine Containerfiles, identical on all four branches (same blob set). Go builds against
  `go.sum`; Vector runs upstream's `make build` with its committed `Cargo.lock` and a pinned Rust toolchain
  (`--default-toolchain 1.92.0`). No npm or yarn anywhere.
- **GitOps (#39-#42):** all four branches pin `rh-gitops-midstream/release` at `6c4a911`, whose Dockerfiles do the
  building. Every frontend install is locked: the console plugin and the Argo CD UI run `pnpm install
  --frozen-lockfile --offline` against committed `pnpm-lock.yaml`, and gitops-promoter's two UIs run `npm ci`.
- **cert-manager 1.20:** already built by upstream's own CI from `release-4.21` on 10-22; the catalog PRs (#60/#61)
  only add catalog entries.

So nmstate's yarn step was the only unlocked frontend install among our open PRs. What none of them can lock is the
environment: `dnf` against CentOS mirrors (the 10-23 failure) and `:latest` base images such as
`ubi9/nodejs-22:latest`. A rebuild today would not prove those for the day upstream builds after a merge either.
The one change that does touch the logging and GitOps Jobs is the podman image (`ae2fae9`), which only matters if we
build them again.

## 2026-10-26 — all four branches build

With the zot podman copy and `npm ci` on 4.20/4.21, the remaining runs went through one at a time (the operator
created and deleted each Job; I followed the logs read-only). 4.21 was rebuilt because its branch changed; the
10-23 4.21 bundle is superseded. 4.22 is unchanged since 10-23.

| Branch | Run (DATE) | Pipeline commit | Wall time | `build_containers` | Peak `DISK` after prune | Handler `nmstate` |
|---|---|---|---|---|---|---|
| release-4.21 | 2026-10-26-123722 | `6727222` | 17.5 min | 865 s | 12.2 GB | 2.2.62-3.el9 |
| release-4.20 | 2026-10-26-121658 | `51ba5be` | 18.0 min | 906 s | 13.2 GB | 2.2.62-3.el9 |
| main (OKD 5.0) | 2026-10-26-130048 | `a005aed` | 19.8 min | 991 s | 12.5 GB | 2.2.62-4.el10 |
| release-4.22 | 2026-10-23-195655 | (10-23) | — | — | — | (10-23 run) |

Every run ended `RESULT PASS` with all eleven checks PASS: gitmodules-branch, operator-commit, nmstate-rpm,
bundle-objects, no-imagestream, no-redhat-registry, csv-name, csv-code-release, images-by-digest, install-modes,
operator-sdk-validate. operator-sdk's one warning is the same on every branch and comes from upstream's CSV
(`csv.Spec.minKubeVersion is not informed`). Install modes: AllNamespaces=true on 4.21 and main, false on 4.20
(recorded; 4.20 does not need it). The handler `nmstate` RPM is 2.2.62 everywhere, newer than the 2.2.61 noted
before the switch planning (switch.md unknown 2).

The 10-23 runs took about an hour each; today's took 18-20 minutes. I did not measure why. One difference is that
the 10-23 pods waited ~4.5 min in `CreateContainerError` before starting and today's started in 60-90 s; the rest is
not explained by anything I checked.

Bundles (all `zot.apps.okd.sudops.pl/okd-test/nmstate/bundle`):

```
4.21.0-2026-10-26-123722@sha256:20131681a8c80b45996e097d79809a15861a09d9d920b47b161f866889295ad7
4.20.0-2026-10-26-121658@sha256:a3366cc773e41ee51f0e0df48c088b80d0f5b5af8e9db0e6878855d07c2e3023
5.0.0-2026-10-26-130048@sha256:290e248287ef8a708143056dec2fca0b777ca7c0ada83db57c487db651e31804
4.22.0-2026-10-23-195655@sha256:284ebfeaa858342c0768c850b84aee0c36adcfe3fa84560392af26882df8d724
```

CSV names: `kubernetes-nmstate-operator.v4.21.0-2026-10-26-123722` (OKD 4.21.0-okd-scos.10, skipRange
`>=4.3.0 <4.21.0`), `v4.20.0-2026-10-26-121658` (4.20.0-okd-scos.6), `v5.0.0-2026-10-26-130048` (5.0.0-okd-scos.0).
zot: 16.2 GiB free before today's runs, 15.7 GiB after 4.20.

## 2026-10-26 — test catalog live, pre-switch baseline

**Catalog run (Task 6).** One `MODE=catalog` run (`nmstate-build-catalog-2026-10-26-132334`, 13:23-13:27Z) with the three
bundles above. First I re-read the upstream catalog branches: `release-4.20/4.21/4.22` were last touched on 10-15 and
each still lists exactly the one broken entry `catalog-branches.tsv` expects (`v4.20.0-2025-12-27-212436`,
`v4.21.0-2026-05-05-165851`, `v4.22.0-2025-12-14-152353`). Per branch: branch-data, bundle, no-imagestream, edit,
`opm validate` and the walker all PASS; the negative controls behaved as designed (no-imagestream fails on the unedited
head with "1 ImageStream object(s)"; without `skipRange` `opm validate` still passes but the walker reports the
test-shaped installs as stranded). Pushed
`zot.apps.okd.sudops.pl/okd-test/nmstate-catalog:2026-10-26-132334@sha256:4433daca7a0dccc36b21e4c3f135f088189fa49b4412daffa01486f849774698`
(head `kubernetes-nmstate-operator.v4.21.0-2026-10-26-123722`).

**Test CatalogSource (Task 7 Step 1).** `components/operators/nmstate-test-catalog/` (CatalogSource `okd-test-nmstate`,
pinned by digest, no poll), root-app entry wave 1, commit `3f4c11e`. The operator had already switched `root-app`
auto-sync off (13:03Z, ahead of the runbook) and hand-synced it once without prune: `root-app` Synced at `e833596`,
53 apps Synced/Healthy, CatalogSource `READY` at 13:29:30Z, packagemanifest
`kubernetes-nmstate-operator alpha:kubernetes-nmstate-operator.v4.21.0-2026-10-26-123722`. The live Subscription did
not move: `operatorhubio-catalog`, `Automatic`, `AtLatestKnown`, `v0.87.0`.

**Runbook (Task 7 Steps 2-3).** `components/operators/nmstate/README.md` (`12187a7`, `d12f4ed`, `07ee58d`): switch Steps
1-8 and the rollback to v0.87.0, every mutation marked operator-run. Written by an implementer subagent, reviewed by a
second one (approved; one Important finding, a gate on `nmstate-nncp` Synced and NNCP generation before auto-sync comes
back on, because the 4.21 operator re-applies the NNCP CRDs and a selfHealed spec change would re-enact the backnet on
all three nodes at once), fixed and re-reviewed. The rollback is written as explicit edits, not `git revert`: a revert
would bring back `installPlanApproval: Automatic` and drop the `nodeSelector`, so v0.87.0 would start on all three
nodes at once. The switch change itself is a validated patch, not committed until Step 5.

**Baseline, 13:29:49Z (readonly SA; `br-ex.forwarding` read by the operator, since auto mode now refuses even a
read-only `oc exec`):**

```
nncp   storage-node4/5/6 gen=3 Available=True
nnce   node4.storage-node4 gen=3 Available since 2026-10-16T16:59:34Z
       node5.storage-node5 gen=3 Available since 2026-10-16T17:11:53Z
       node6.storage-node6 gen=3 Available since 2026-10-16T17:05:57Z
nns    node4 enp1s0f0np0 up mtu=9000 192.168.10.2/24   ceph-shim up mtu=9000 192.168.10.16/24
       node5 enp1s0f0np0 up mtu=9000 192.168.10.3/24   ceph-shim up mtu=9000 192.168.10.17/24
       node6 enp1s0f0np0 up mtu=9000 192.168.10.4/24   ceph-shim up mtu=9000 192.168.10.18/24
br-ex.forwarding  node4 1, node5 1, node6 1
ceph   HEALTH_WARN BLUESTORE_SLOW_OP_ALERT "3 OSD(s) experiencing slow operations in BlueStore" (known benign);
       osd.0-2 up; pool 1 128/128/128 and pool 3 1/1/1 total/active/clean
cnpg   homebox, immich, media: 2/2, archiving=True
nmstate (ns nmstate) handler node4 restarts=20, node5 9, node6 12 (cumulative); webhook, metrics, console-plugin 0
       operator (ns openshift-nmstate) restarts=0; CSV kubernetes-nmstate-operator.v0.87.0 Succeeded
admission  MWC nmstate, VAP nncp-validation-policy, ConsolePlugin nmstate-console-plugin
```

Metrics, read by the operator in the console (Observe → Targets): the community build's only ServiceMonitor in
`nmstate` is `controller-manager-metrics-monitor` (selector `prometheus.nmstate.io: "true"`, port `metrics`), target
`https://10.130.0.47:8443/metrics` = pod `nmstate-metrics-5fc4f8b44b-jgjt9` on node4: **Down**, scrape 10000.6 ms, i.e.
the 10 s timeout. That fits the NetworkPolicy finding (ingress to 8443 allowed only from a `monitoring` namespace).
After the switch this target should be up from `openshift-nmstate`.

## 2026-10-26 — the switch: operatorhubio v0.87.0 → okderators 4.21 test build, one node at a time

Run from the chart runbook (`components/operators/nmstate/README.md`); every mutation by the operator, every check by
me read-only (except `br-ex.forwarding`, which needs `exec` and which auto mode now refuses me even as a read).

| Step | Time (UTC) | What | Result |
|---|---|---|---|
| 1 gates | 13:29-13:33 | baseline above; `br-ex.forwarding` 1×3 | all green |
| 2 | ~13:33 | auto-sync off on `nmstate-operator`, `nmstate-nncp` (`root-app` already off since 13:03) | `root-app` OutOfSync on exactly those two Applications, as expected |
| 3 | ~13:34 | `oc delete nmstate nmstate` | by 13:35:15 `nmstate` empty; MWC/VAP/ConsolePlugin/ClusterRole `nmstate-handler` NotFound; NNCP/NNCE/NNS and 4 CRDs unchanged; OSDs up; `br-ex.forwarding` 1×3 |
| 4 | ~13:36 | delete Subscription + CSV `v0.87.0` | operator Deployment gone 13:36:37; CRDs stay, storedVersions v1/v1/v1beta1/v1beta1 |
| 5 | 13:37-13:39 | switch commit `c0252f5`; hand sync pinned to it, with prune; approve `install-xcm7k` | CSV `Succeeded` 13:39:14; new CR 13:39:17 with `nodeSelector`; DS desired 0; webhook/metrics/console-plugin/operator 1/1 in `openshift-nmstate`; MWC → `openshift-nmstate`; workaround CRBs pruned |
| 6 node4 | label 13:43:27 | `4dc6d04` | handler lock 13:43:35, NNCE Available 13:43:59, NNS = baseline, `br-ex.forwarding` 1 |
| 6 node5 | label 13:50:25 | `da7878f` | lock 13:50:21, NNCE 13:50:45, NNS = baseline, 1 |
| 6 node6 | label 13:54:46 | `93511d6` | lock 13:54:54, NNCE 13:55:38 (after ping, DNS, API-server and node-readiness probes), NNS = baseline, 1 |
| 7 | gate 13:56:07, on ~13:56:30 | auto-sync back on (`nmstate-nncp`, `nmstate-operator`, `root-app`) | NNCP generations still 3, NNCE times unchanged: nothing re-enacted |

The InstallPlan named only the 4.21 CSV, CRD `nmstates.nmstate.io`, the `nmstate-operator` ServiceAccount and one
Role/RoleBinding/ClusterRole/ClusterRoleBinding each. The sync's `operationState` showed `operation` and `result` at
`c0252f5` while `status.sync.revision` still read the previous commit (no refresh yet); the result revision is the one
that counts.

Things the runbook predicted, seen live:

- **PSA labels.** Argo CD applied `enforce/audit/warn: privileged` at 13:37:35; one second later OpenShift's
  `pod-security-admission-label-synchronization-controller` took `audit`/`warn` back to `restricted`
  (`MinimallySufficientPodSecurityStandard=restricted`: no handler ServiceAccount yet). `enforce`, the one that admits
  pods, stayed `privileged`. Once the operator created the handler SA the syncer computed `privileged` and all three
  agreed.
- **`nmstate-nncp` reads `Suspended` mid-switch.** The 4.21 controller counts only nodes running a handler, so the
  NNCPs for unlabelled nodes reported `NoMatchingNode` / `Ignored=True` until their node was labelled. Nothing changes on
  such a node; its old NNCE stays Available.
- **The handlers run the probes.** node6's enactment took 44 s instead of ~24 s, the time of the ping, DNS,
  API-server and node-readiness probes; the backnet itself never moved.

One false alarm: the console showed "Failed to load scripts of plugin nmstate-console-plugin". The plugin was
registered at 13:39:23, before its pod was Ready, and the open tab kept that state. The manifest and the entry script
(`plugin-entry.e950befdc5fa13f0c22d.min.js`, 33 KB) were served correctly through the Service, the serving cert came
from the service CA with the right SANs, and a browser refresh loaded it; its topology view shows all three nodes.

**Pass criteria (Step 8):** all operand pods 0 restarts; the five workaround objects NotFound; namespace `nmstate`
empty, and the old InstallPlans already gone with their Subscription; the metrics target
`controller-manager-metrics-monitor` **Up in `openshift-nmstate`** (10.2 ms; it was Down on a 10 s timeout in
`nmstate` this morning); `PrometheusKubernetesListWatchFailures` no datapoints in the last hour (both read by the
operator in the console).

**Stability, 13:57-14:07Z** (six samples, two minutes apart, readonly): every app Synced/Healthy except one sample at
14:07:16 with `rook-ceph-cluster` OutOfSync, which was its four bootstrap Jobs being recreated after their 1 h TTL in
that same second (Synced/Healthy again at 14:07:51); PSA `privileged/privileged/privileged` throughout; NNCP generations
3/3/3; the `openshift-nmstate` managedFields times unchanged since 13:38:49 (argocd-controller 13:37:35, olm 13:37:53,
the PSA syncer 13:38:49), so no manager is fighting another over the labels.

Afterwards: the finished catalog Job deleted (operator), the scratch worktrees for the `npm ci` commits removed. Left
for after the soak: namespace `nmstate` (only the old `nmstate-ca` secret in it). The superseded 10-23 4.21 images in zot
(`4.21.0-2026-10-23-181845`) can go any time. The node label `sudops.pl/nmstate-handler` and the CR `nodeSelector` stay:
the rollback needs them, and they are a per-node off switch for the handler.

## 2026-10-27 — 24 h soak passed, namespace `nmstate` deleted

The check started at 15:13Z, 25 h after the third node's handler. These are the Task 8 Step 8 checks plus the soak
list, read under the readonly SA (`ocr`, the runbook's helper functions in `components/operators/nmstate/README.md`):

```
nnce   storage-node4 gen=3 Available=True since=2026-10-26T13:43:59Z
       storage-node5 gen=3 Available=True since=2026-10-26T13:50:45Z
       storage-node6 gen=3 Available=True since=2026-10-26T13:55:38Z
nns    node4 enp1s0f0np0 up mtu=9000 192.168.10.2/24   ceph-shim up mtu=9000 192.168.10.16/24
       node5 enp1s0f0np0 up mtu=9000 192.168.10.3/24   ceph-shim up mtu=9000 192.168.10.17/24
       node6 enp1s0f0np0 up mtu=9000 192.168.10.4/24   ceph-shim up mtu=9000 192.168.10.18/24
ceph   HEALTH_WARN BLUESTORE_SLOW_OP_ALERT only; osd.0-2 up; pool 1 128/128 and pool 3 1/1 active+clean
cnpg   media-postgres, immich-postgres, homebox-postgres 2/2, ContinuousArchiving=True
pods   7 operand pods in openshift-nmstate, 0 restarts each, all started 2026-10-26 13:38-13:54Z
mwc    5 webhooks -> openshift-nmstate/nmstate-webhook (3 Ignore, 2 Fail), endpoint 10.129.0.92 ready
ip     install-xcm7k (the 4.21 CSV) Complete; the two v0.86.0/v0.87.0 InstallPlans already gone
apps   root-app, nmstate-operator, nmstate-nncp, node-labels, nmstate-test-catalog: Synced Healthy, auto-sync on
```

The five workaround objects were still NotFound, and the NNS backnet lines match the pre-switch baseline exactly. The
checks that need `exec` were run by the operator:

```
br-ex.forwarding   node5 1, node4 1, node6 1
up{service="nmstate-monitor"}   openshift-nmstate up=1
alerts   CephHealthWarning, InsightsRecommendationActive, KubeCPUOvercommit, PodDisruptionBudgetAtLimit x3,
         TrueNASPoolScrubOverdue, UpdateAvailable, Watchdog
```

Those are the nine alerts that were firing before the switch. `PrometheusKubernetesListWatchFailures` is not among
them. The only container restarts on the cluster since the switch were the three `transmission` containers at
03:00Z, which is their scheduled daily restart. **Task 9 PASS.**

Then the operator deleted the old operand namespace, which held only the `nmstate-ca` secret and the two default
ConfigMaps:

```bash
oc delete namespace nmstate          # OPERATOR
ocr get namespace nmstate            # NotFound
```

Both nmstate apps stayed Synced/Healthy. If we ever roll back, v0.87.0 recreates this namespace (rollback step 5).

The same morning the operator decided to drop the handler gating, overruling the 10-26 note above that the label and
`nodeSelector` stay. The rollback does not need them in place: it deletes the CR first, so its own commit can put the
`nodeSelector` back and label node4 alone without restarting a handler. Removing the gating does restart every
handler once, in a DaemonSet rolling update with no pause between nodes, so it is done in two pushes. The next
section records them.

## 2026-10-27 — the handler gate removed

There were two pushes, in this order. Removing the labels first would have stopped every handler: an NNCP on a
node with no handler reads `NoMatchingNode`, and `nmstate-nncp` goes `Suspended`. Pushing both at once could have
started all three handlers together, because `node-labels` and `nmstate-operator` are separate Applications that
sync independently. Before the first push I checked who owns the fields:

```
NMState/nmstate spec.nodeSelector             argocd-controller/Apply only (nmstate-operator owns only status)
Node node4/5/6 labels.sudops.pl/nmstate-handler   argocd-controller/Apply only
```

Each field had only Argo CD's server-side apply as its manager, so dropping a field from git removes it from the
cluster. No other manager keeps it alive.

**Push 1, `5ac9f46` `nmstate: drop the handler nodeSelector`** (15:17:14Z). The CR went back to `spec: {}`, its
pre-switch form, and the chart README's rollback step 5 now re-adds the gate inside the rollback commit. Validation:
`helm lint` clean and kubeconform 3 valid / 1 skipped (the NMState CR). `oc diff` is refused under the readonly SA,
which cannot `patch` even in a dry-run. The handler DaemonSet's strategy is `maxUnavailable: 10%`, `maxSurge: 0`,
which is one pod at a time on three nodes, with no pause between nodes. A background readonly watcher logged the
rollout:

```
15:20:41Z  CR spec without nodeSelector; DS nodeSelector -> {"kubernetes.io/os":"linux"}; node6 4d8f6 terminating, 5hj8f creating
15:20:52Z  node6 5hj8f ready; node5 b6nrn starting
15:21:03Z  node5 b6nrn ready; node4 8qj2v starting; NNCE node5, node6 Progressing
15:21:13Z  3/3 new handlers ready, 0 restarts; NNCE x3 Progressing (probes)
15:21:14Z / 15:21:24Z / 15:21:30Z  NNCE node5 / node4 / node6 Available, generation 3
```

The rollout took 53 s from the first pod terminating to the last NNCE turning Available. The NNS backnet lines
matched the baseline. Ceph showed only `BLUESTORE_SLOW_OP_ALERT`, with all three OSDs up and pool 1 at 128/128
active+clean. The operator ran `br-ex.forwarding` and got 1 on all three nodes. That is now four handler starts
per node since the switch without zeroing it.

**Push 2, `nodes: drop the nmstate handler label`.** This removes the three `sudops.pl/nmstate-handler` lines from
`components/cluster-config/node-labels/values.yaml`. The render still has three Node objects, each with its
`topology.kubernetes.io/zone`, so Argo CD changes the labels and never prunes a Node. The label no longer selects
anything, so removing it touches no pod.

**What push 2 actually did.** The prediction above was wrong. Pushing `af6aff7` at 15:56:54Z touched no pod, but it
did re-apply every node's NNCP. Argo CD removed the label from all three nodes between 15:59:00 and 15:59:05Z, and
each handler reacted to its own Node being updated. node4's log shows the chain:

```
15:59:05.178Z  controllers.Node                 Creating/updating NodeNetworkState
15:59:05.693Z  enactmentconditions              NotifyProgressing   node4.okd.sudops.pl.storage-node4
15:59:23.188Z  enactmentconditions              NotifySuccess       node4.okd.sudops.pl.storage-node4
```

The three enactments overlapped, and the NNCEs went Available again at 15:59:17 (node5), 15:59:23 (node4) and
15:59:36Z (node6), all still at generation 3. That is the all-three-at-once re-apply the two-push order was meant to
avoid. The order only accounted for handler starts, and a label update on the Node is a second trigger. It never
showed during the switch, because adding the label is also what started each handler. The outcome was harmless:
the NNS backnet lines matched the baseline, Ceph showed only `BLUESTORE_SLOW_OP_ALERT` with all three OSDs up and
128/128 active+clean, no handler restarted, and the operator's `br-ex.forwarding` check read 1 on all three nodes.
The chart README's Rules section now says it: a node label change re-applies that node's NNCPs, so labels change
one node per push when that matters.

## 2026-10-27 — pipeline PRs filed

I filed four drafts against `okd-project/okd-operator-pipeline` from the fork branches, after checking that each was
still `behind=0` against its base (`gh api repos/okd-project/okd-operator-pipeline/compare/<base>...sudoom:<branch>`):

| PR | base ← head | commits |
|---|---|---|
| [#43](https://github.com/okd-project/okd-operator-pipeline/pull/43) | `main` ← `nmstate-bundle-fix` | `a005aed` ImageStream removal by content |
| [#44](https://github.com/okd-project/okd-operator-pipeline/pull/44) | `release-4.22` ← `nmstate-bundle-fix-4.22` | removal, submodules to `release-4.22`, go-toolset 1.25 + `npm ci`, deploy workflow on `release-4.22` with `catalog_branch` |
| [#45](https://github.com/okd-project/okd-operator-pipeline/pull/45) | `release-4.21` ← `nmstate-bundle-fix-4.21` | removal, submodules to the `release-4.21` heads, `npm ci` |
| [#46](https://github.com/okd-project/okd-operator-pipeline/pull/46) | `release-4.20` ← `nmstate-bundle-fix-4.20` | removal (this branch had none), submodules to the `release-4.20` heads, deploy workflow, `npm ci` |

`main` carries the argument: why #19's `-name '*.yaml'` never matched, the `operator-sdk` rejection of the current
catalog bundle, and the build results. The backports are a few lines each and link #43. Two facts went in that I
re-checked while writing. `go.mod` at the `release-4.22` operator head `1d6d332` says `go 1.25.0`, while `release-4.21`
`bc318d1` says `go 1.24.0`; that is the reason for go-toolset 1.25 on 4.22 only. The last `Deploy NMState` run on
`release-4.21` (39841564719) ended with `Error: writing blob: initiating layer upload to
/v2/okderators/nmstate/console-plugin/blobs/uploads/ in quay.io: unauthorized`, so #45 says that the CI robot needs
write access to `quay.io/okderators/nmstate/*` before a merge can publish anything.

Next (Task 11): once the maintainers merge and CI publishes official bundles, the catalog PRs, then moving this
cluster from `okd-test-nmstate` to `okderators`.

## 2026-10-27 — on the 4.22 build after the OKD 4.22 hop

The cluster moved to OKD 4.22.0-okd-scos.10 at 18:10Z (`blog/blog-okd-4.22-upgrade-draft.md`). During the hop the 4.21
test build kept running: each node reboot restarted its handler, every NNCE was Available again within seconds of its
node's handler starting, and the backnet came back as the baseline each time. Then NMState moved to the
`release-4.22` build from 10-23, `kubernetes-nmstate-operator.v4.22.0-2026-10-23-195655`.

**Test catalog.** `catalog-edit.sh` built the test catalog image from `release-4.21` only, a hardcoded
`IMAGE_BRANCH`. `d84d388` made that a Job parameter (default `release-4.21`), and added this cluster's installed CSV
`v4.21.0-2026-10-26-123722` to the `release-4.22` INSTALLED list in `catalog-branches.tsv`, so the walk has to prove
that this exact install reaches the new head. Run `nmstate-build-catalog-2026-10-27-181517` (operator-created, 3 min):

```
oc process --local -f tests/okderators-nmstate-build/job-template.yaml -p MODE=catalog -p DATE=$DATE \
  -p CATALOG_BRANCHES=release-4.22 -p IMAGE_BRANCH=release-4.22 \
  -p BUNDLES='release-4.22=zot.apps.okd.sudops.pl/okd-test/nmstate/bundle:4.22.0-2026-10-23-195655@sha256:284ebfea...'

CHECK walk-release-4.22 PASS 1 entries + 3 CSVs absent from the channel reach kubernetes-nmstate-operator.v4.22.0-2026-10-23-195655;
      installed: ...v4.21.0-2026-10-22-195655, ...v4.21.0-2026-10-24-195655, ...v4.21.0-2026-10-26-123722
CHECK catalog-image PASS zot.apps.okd.sudops.pl/okd-test/nmstate-catalog:2026-10-27-181517: ... head kubernetes-nmstate-operator.v4.22.0-2026-10-23-195655
PUSHED zot.apps.okd.sudops.pl/okd-test/nmstate-catalog:2026-10-27-181517@sha256:75417f715fd174c61c1ec545e3b5ad5fce3274c8c4b29fd9eb2876ade6c7cab7 31367190
RESULT PASS catalog 2026-10-27-181517
```

All the other per-branch checks passed as well: branch data, bundle, no-imagestream with its negative control, edit,
`opm validate`, and the skipRange negative control. The 4.22 bundle itself was checked on 10-23: `AllNamespaces=true`,
CSV `olm.skipRange '>=4.3.0 <4.22.0'`, 7 image refs, all by digest in zot.

**Upgrade.** `0f034bb` (18:19Z) pointed `nmstate-test-catalog` at the new digest and moved `startingCSV` to the 4.22 CSV.
A reinstall from the new catalog would no longer find the 4.21 CSV; for the running Subscription `startingCSV` changes
nothing. OLM produced `install-565gh` (4.21 → 4.22, `UpgradePending`). Its steps were the CSV, CRD `nmstates.nmstate.io`,
the operator ServiceAccount and its RBAC. The operator approved it at 18:24Z:

```
18:24:32  4.21 Replacing, 4.22 Pending
18:24:43  4.22 Installing; new operator pod; handler DaemonSet rolling (maxUnavailable 10% = one node)
18:25:04  4.22 Succeeded; one operator pod (nmstate-operator-75678d849-kfqlx), 4.22 handler image
18:25:38 / 18:26:08 / 18:26:27  NNCE node6 / node5 / node4 Available again (generation 3)
18:26:29  handlers 3/3 updated and ready, 0 restarts
```

The console-plugin Deployment went through two new ReplicaSets two seconds apart (revisions 11 and 12). That was the
new operator applying the Deployment twice, not two operators fighting: only one operator pod existed by then.
node5's first new handler (`dh2x8`) was replaced by a second (`dnfvp`) before it became ready, for the same reason.
Catalog-operator logged `ResolutionFailed ... constraints not satisfiable: @existing/...v4.21.0-2026-10-26-123722` events
while both CSVs existed; the Subscription ended `AtLatestKnown` with no condition set.

**Checks, 18:26-18:28Z:** CRD storedVersions unchanged (NMState `v1`, NNCP `v1`, NNCE and NNS `v1beta1`); NNS backnet =
baseline on all three nodes; Ceph `BLUESTORE_SLOW_OP_ALERT` only, 3/3 OSDs up, 128/128 PGs clean; 53/53 apps
Synced/Healthy; DaemonSet nodeSelector `kubernetes.io/os: linux` (no gate, as since this afternoon). The operator ran
`br-ex.forwarding` (1 on all three nodes) and `up{service="nmstate-monitor"}`: `openshift-nmstate up=1`.

This is the first install of the `release-4.22` pipeline build anywhere (draft PR #44), and it ran as an in-place
upgrade from the `release-4.21` build (#45).

## 2026-10-29 — the 4.22 build passed its 24 h soak; #44 updated

Checked at 11:55-12:00Z, 41 h after the in-place upgrade (the window opened 2026-10-28 18:26Z):

- All seven `openshift-nmstate` pods have 0 restarts and are the same pods as at 18:24-18:25Z on 10-27; CSV
  `kubernetes-nmstate-operator.v4.22.0-2026-10-23-195655` `Succeeded`.
- NNCE ×3 `Available/SuccessfullyConfigured`, NNCP `storage-node4/5/6` generation 3, last transition still
  2026-10-27 18:25:47-18:26:27Z, so nothing re-enacted after the upgrade.
- The operator ran the exec checks: `br-ex.forwarding` 1 on node4, node5 and node6; `up{service="nmstate-monitor"}` = 1.
- Alertmanager: nothing nmstate-related. The board was the standing set (`CephHealthWarning` slow-op,
  `PodDisruptionBudgetAtLimit` ×3 CNPG primaries, `KubeCPUOvercommit`, `TrueNASPoolScrubOverdue`,
  `ClusterNotUpgradeable`, `InsightsRecommendationActive`, `Watchdog`). The `CephNodeDiskspaceWarning` ×8 from the hop
  had cleared.

Then, as the operator approved on 10-27, the "Checked with a full `build.sh` run …" paragraph of
okd-operator-pipeline#44 (`release-4.22`) was replaced by a body edit (`gh pr edit 44 --body-file`), not a comment.
It now also says the bundle is installed on OKD 4.22.0-okd-scos.10 as an in-place OLM upgrade from the `release-4.21`
build (#45), and that after 24 h there were 0 restarts and the NNCPs were unchanged. #40 and #36 were left alone. #43-#46
are out of draft (the operator's step) with no review yet.

## 2026-11-10 — toward the 5.0 build: baseline

The cluster went to OKD 5.0.0-okd-scos.5 this morning (`blog/blog-okd-5.0-upgrade-draft.md`) and NMState still runs
our 4.22 test build, `kubernetes-nmstate-operator.v4.22.0-2026-10-23-195655` from `okd-test-nmstate`. That build does
not block 5.1 (its CSV carries no `olm.maxOpenShiftVersion`; `Upgradeable=False` names only Loki, cluster-logging and
the descheduler), but its handler userland is el9 (`nmstate-2.2.62-3.el9`) on SCOS 10 hosts, and its code is the
`release-4.22` line. The next step is a build from pipeline `main` (which builds 5.0), through #43.

Decisions taken before starting:

- The build runs from #43's own branch, `sudoom:nmstate-bundle-fix`, with one commit added: the `nmstate/operator`
  gitlink moves from `main`'s `fffb76de` to `openshift/kubernetes-nmstate` `release-5.0` head `96778808` (2026-09-25).
  `main`'s pin is 4 commits behind and lacks OCPBUGS-94072 (DNS egress on 5353 in the three `allow-*-egress-dns`
  NetworkPolicies), which the installed 4.22 build has. #43's branch is 7 commits behind upstream `main`; none of those
  touches `nmstate/` or `common.sh` (`git diff --stat <merge-base> upstream/main -- nmstate common.sh` is empty), so no
  rebase.
- One accepted step back: `release-5.0` has `golang.org/x/net v0.56.0` (indirect); `release-4.22` has v0.57.0
  (OCPBUGS-101979/-101843). Upstream's own 5.0 line, taken as is.
- Console-plugin pin stays `c5a19713` (built with `npm ci` on 10-26).
- In-place OLM upgrade, as on 10-27. It cannot pause between nodes: the DaemonSet advances when the new handler is
  Ready, and each handler start re-applies that node's NNCPs (the backnet).

Baseline, read-only (`ocr` = the readonly kubeconfig):

```
5.0.0-okd-scos.5 ... Available=True Failing=False Progressing=False ... Upgradeable=False
mcp master 3/3/0
sub: AtLatestKnown kubernetes-nmstate-operator.v4.22.0-2026-10-23-195655
nncp storage-node4/5/6 gen=3 True
nnce node4 gen=3 Available since=2026-11-10T13:08:45Z / node5 13:30:17Z / node6 13:19:18Z   (the hop's reboots)
backnet  node4 enp1s0f0np0 up mtu=9000 192.168.10.2/24, ceph-shim 192.168.10.16/24
         node5 .3 / .17, node6 .4 / .18, all up, mtu 9000
ceph     HEALTH_WARN = BLUESTORE_SLOW_OP_ALERT + the three muted AUTH_INSECURE_*; osd.0-2 up; PGs 128/128 + 1/1 active+clean
cnpg     media/immich/homebox 2/2 archiving=True
br-ex.forwarding  node4 1, node5 1, node6 1
zot      14.80 GiB free on data-zot-0 (gate: >= 8 GiB, and >= 5 GiB after this plan's ~0.5 GiB push)
okd-build  no PVC, no Job; sa builder and rolebinding builder-scc-privileged present
base image registry.ci.openshift.org/origin/scos-5.0:base-stream9 resolves (sha256:141d2cdc..., created 2026-07-25)
```

The node4 handler had restarted twice. Its previous container exited 1 at 13:08:30Z during the hop:

```
ocr -n openshift-nmstate logs nmstate-handler-9njgp --previous
... "Successfully took nmstate exclusive lock"
... "unable to fetch TLS configuration" error: unable to get TLS profile from API server: failed to get APIServer "/cluster":
    failed to get server groups: Get "https://172.30.0.1:443/api": dial tcp 172.30.0.1:443: connect: network is unreachable
```

It started before the node's pod network was up during the reboot; node4 went Ready at 13:08:40Z and the next container
(started 13:08:30Z) has run since. The node5/node6 restarts are exit 137 from the hop's reboots. Benign.

## 2026-11-10 — the 5.0 build

#43's branch now carries two commits (`a005aed` ImageStream removal, `199fa04` the `release-5.0` gitlink), pushed to
the fork on the operator's yes. The build scripts accept `release-5.0` since `84974e7`, and this run has its own PVC
(`tests/okderators-nmstate-build/pvc.yaml`, `nmstate-build-storage`), because `okd-build` is a shared, persistent
namespace for every okderators build.

```
oc apply -f tests/okderators-nmstate-build/pvc.yaml     # persistentvolumeclaim/nmstate-build-storage created
oc apply -k tests/okderators-nmstate-build/             # configmap/nmstate-build-scripts configured
DATE=2026-11-10-154454
oc process --local -f tests/okderators-nmstate-build/job-template.yaml -p MODE=full -p PIPELINE_BRANCH=nmstate-bundle-fix -p DATE=$DATE | oc -n okd-build create -f -
```

Pod started 15:45:54Z, Job Complete 16:06:56Z (21 min, the same as the 10-26 `main` run). Contract:

```
CHECK gitmodules-branch PASS nmstate/operator=release-5.0 nmstate/console-plugin=release-5.0, the release of OCP_SHORT 5.0
CHECK operator-commit PASS nmstate/operator built from 9677880835149f6830f7be8b3af640aebc2c65ff = the recorded gitlink (.gitmodules branch release-5.0), clean tree, no patch
CHECK nmstate-rpm PASS nmstate-2.2.62-4.el10.x86_64 in zot.apps.okd.sudops.pl/okd-test/nmstate/handler:5.0.0-2026-11-10-154454
CHECK bundle-objects PASS objects CustomResourceDefinition/nmstates.nmstate.io ClusterServiceVersion/kubernetes-nmstate-operator.v5.0.0-2026-11-10-154454
CHECK no-imagestream PASS no ImageStream object in opm render, no ImageStream in the bundle image's files, no image-references file
CHECK csv-code-release PASS release 5.0 code: olm-status-descriptors kubernetes-nmstate-operator.v5.0.0, olm.skipRange '>=4.3.0 <5.0.0'
CHECK install-modes PASS OwnNamespace=true SingleNamespace=true MultiNamespace=false AllNamespaces=true
CHECK operator-sdk-validate PASS operator-sdk v1.36.1 bundle validate: passed, 1 warnings, 0 errors
PUSHED .../okd-test/nmstate/console-plugin:5.0.0-2026-11-10-154454@sha256:60a41db0...   137849582
PUSHED .../okd-test/nmstate/handler:5.0.0-2026-11-10-154454@sha256:d61c1d56...          245873667
PUSHED .../okd-test/nmstate/operator:5.0.0-2026-11-10-154454@sha256:98977304...         154656585
PUSHED .../okd-test/nmstate/bundle:5.0.0-2026-11-10-154454@sha256:cc4de1df...           25871
RESULT PASS full 2026-11-10-154454
```

The handler userland is el10 now (`nmstate-2.2.62-4.el10`, was `-3.el9`), although the base tag is still called
`scos-5.0:base-stream9`. The bundle CSV, read back from zot (`skopeo copy` + `tar`), has no `olm.properties`, no
`operatorframework.io/properties` and no `minKubeVersion`: no `maxOpenShiftVersion`, so NMState stays out of the
`Upgradeable=False` list. zot went from 14.80 to 14.54 GiB free (0.26 GiB, against a 0.5 GiB estimate). The full Job
was deleted after its log was saved; the PVC stays for the catalog run.

## 2026-11-10 — the 5.0 test catalog

```
oc process --local -f tests/okderators-nmstate-build/job-template.yaml -p MODE=catalog -p DATE=2026-11-10-160833 \
  -p CATALOG_BRANCHES=release-5.0 -p IMAGE_BRANCH=release-5.0 \
  -p BUNDLES='release-5.0=zot.apps.okd.sudops.pl/okd-test/nmstate/bundle:5.0.0-2026-11-10-154454@sha256:cc4de1df...' | oc -n okd-build create -f -
```

1 min 26 s. `okderators-catalog-index` `release-5.0` carries one nmstate entry, the broken
`v4.22.0-2025-12-14-152353` (with its ImageStream); the edit replaces it with our bundle, keeps its `skips` and adds
`skipRange: '>=4.3.0 <5.0.0-2026-11-10-154454'`:

```
CHECK edit-release-5.0 PASS entries [kubernetes-nmstate-operator.v4.22.0-2025-12-14-152353] -> kubernetes-nmstate-operator.v5.0.0-2026-11-10-154454 skips [...v4.22.0-2025-12-14-152353, ...v4.21.0-2026-05-05-165851] ...
CHECK walk-release-5.0 PASS 1 entries + 3 CSVs absent from the channel reach kubernetes-nmstate-operator.v5.0.0-2026-11-10-154454; installed: kubernetes-nmstate-operator.v4.22.0-2026-10-23-195655, ...
CHECK negative-control-skiprange-release-5.0 PASS without skipRange opm validate passes and the walker reports stranded: kubernetes-nmstate-operator.v4.22.0-2026-10-23-195655 ...
CHECK catalog-image PASS zot.apps.okd.sudops.pl/okd-test/nmstate-catalog:2026-11-10-160833: package kubernetes-nmstate-operator; head kubernetes-nmstate-operator.v5.0.0-2026-11-10-154454 ...
PUSHED zot.apps.okd.sudops.pl/okd-test/nmstate-catalog:2026-11-10-160833@sha256:4d5b40432b8dc79fa2c56807cc9e843588da49aaee0917466c74b01650741b81 31367382
RESULT PASS catalog 2026-11-10-160833
```

The installed CSV reaches the new head only through the `skipRange` (the negative control strands it without one).
The diff for the later upstream catalog PR and both contracts were copied off the PVC with the log-reader pod, then
the build phase was closed by name: `oc -n okd-build delete pod/nmstate-log-reader`, then
`oc -n okd-build delete job/nmstate-build-catalog-2026-11-10-160833 pvc/nmstate-build-storage`. `okd-build` is back to
no PVC and no Job; zot 14.54 GiB free.

## 2026-11-10 — on the 5.0 build, and the missing `tls_config.yaml`

**First switch.** `c85e220` moved the catalog digest to `sha256:4d5b4043…` and `startingCSV` to
`v5.0.0-2026-11-10-154454`. `oc diff` is refused for the readonly SA (it needs a dry-run patch), so the check was a
rendered-vs-live spec comparison: CatalogSource `image` and Subscription `startingCSV`, nothing else. Argo CD put the new
digest on the CatalogSource at 16:16:46Z and OLM created `install-jkb8f` (only the 5.0 CSV; kinds ClusterRole,
ClusterRoleBinding, CSV, CRD `nmstates.nmstate.io`, ServiceAccount). One difference from 10-27's InstallPlan: no
namespaced Role/RoleBinding in the plan, because the 5.0 CSV has no namespaced `permissions` (upstream moved them into
`clusterPermissions` and replaced every `*` verb with explicit verbs: Secrets read/delete only, pods read-only, plus
`config.openshift.io/apiservers get` for the TLS profile). OLM still created a Role/RoleBinding for the CSV. Approved by
the operator at 16:18:44Z.

The handler roll, sampled every 5 s: node6 16:19:13Z, node5 16:20:00Z, node4 16:20:22Z, DaemonSet 3/3/3 on the new
handler at 16:20:56Z. Ceph read `osd_up=3`, PGs 128/128 active+clean on every pass; each NNCE went Progressing and back
to Available at generation 3. `br-ex.forwarding` 1/1/1 afterwards.

**The defect.** The new `nmstate-webhook` and `nmstate-metrics` pods never started:

```
Warning FailedMount pod/nmstate-webhook-59788858d8-7mc5v  MountVolume.SetUp failed for volume "tls-config" : configmap "nmstate-tls-config" not found
Warning FailedMount pod/nmstate-metrics-585d468674-jtsmt  MountVolume.SetUp failed for volume "tls-config" : configmap "nmstate-tls-config" not found
```

Both Deployments use `strategy: Recreate`, so the old pods were already gone. `release-5.0`'s
`deploy/handler/operator.yaml` mounts ConfigMap `nmstate-tls-config` on OpenShift, and the operator renders it from
`deploy/handler/tls_config.yaml` (`profile.json: '{{ .TLSProfileJSON }}'`, the cluster's APIServer TLS profile).
Upstream's `build/Dockerfile.operator` and `Dockerfile.operator.openshift` copy that file into the image:

```
COPY deploy/handler/tls_config.yaml /bindata/kubernetes-nmstate/handler/tls_config.yaml
```

The pipeline's `nmstate/images/operator.Containerfile` copies an explicit list of `deploy/` files and that line was not
in it, so the operator never rendered the ConfigMap. None of the build's checks compares the image's bindata with
upstream's Dockerfile, which is why the build passed. Impact while it lasted: the handlers (the network) were fine; the
NMState webhooks are `failurePolicy: Ignore`, so NNCP writes were not blocked, only unmutated; the `nmstate-monitor`
target was down.

**Fix forward** (operator's choice over a hand-made ConfigMap or a rollback to 4.22): one line added to the
Containerfile on #43's branch (`173a239` "[nmstate] Copy tls_config.yaml into the operator image"), after which the
operator image's COPY list matches upstream's line for line (the handler image copies no manifests). Rebuilt as
`2026-11-10-162515` (16:25:42Z-16:45:07Z, all checks PASS, `COPY deploy/handler/tls_config.yaml ...` at step 6/16, and
the pushed image's layers list `bindata/kubernetes-nmstate/handler/tls_config.yaml`); test catalog `2026-11-10-165132`
(`sha256:7c3867a3…`), whose walk shows the installed `v5.0.0-2026-11-10-154454` reaching `v5.0.0-2026-11-10-162515`
(`882c700` added the installed 5.0 CSV to the tsv row). `6133c31` moved the charts; `install-7brpp` approved at
16:57:06Z:

```
16:57:20Z  ConfigMap nmstate-tls-config created (owner NMState/nmstate)
16:58:02Z  handler node4 f2ae21   16:58:25Z node6   16:58:31Z node5
16:58:31Z  DaemonSet 3/3/3, webhook and metrics Ready
```

About 1.5 minutes; Ceph `osd_up=3`, 128/128 on all 14 recorded passes; NNCEs Available at generation 3 by 16:58:57Z.
The console-plugin's new ReplicaSet scaled 1→0→1 twice during the operator's first reconcile, then settled.

Post-roll, 16:59Z: the three `allow-*-egress-dns` policies carry 53 and 5353; backnet NNS as in the baseline; Ceph
known warnings only; CNPG ×3 archiving; Argo CD all Synced/Healthy; CRD storedVersions unchanged; seven pods 1/1 with
0 restarts; operator log 0 `forbidden` (the tightened RBAC holds), only "object has been modified" conflicts during
start-up; `up{service="nmstate-monitor"}` = 1 (operator, console). The metrics pod logs
`http: TLS handshake error from 10.129.0.2:…: EOF` twice every 10 s: its liveness and readiness probes are plain
`tcpSocket` probes on the TLS port 8443, and `10.129.0.2` is node5's OVN management port, where kubelet probes come
from. Noise, new with the 5.0 code's probes. Soak started 16:58:31Z.

## 2026-11-11 — the 5.0 build soak passed

Read at 17:30:33Z, 24 h 32 min after the fix roll finished (16:58:31Z), with the readonly kubeconfig
(`ocr` = `KUBECONFIG=~/.kube/config-readonly oc`). The `br-ex.forwarding`, Alertmanager and `up` lines are the
operator's. Every pass line of the plan held.

Pods: the same seven as after the roll, none replaced, none restarted.

```
$ ocr -n openshift-nmstate get pods -o json | jq -r '.items[] | "\(.metadata.name) \(.spec.nodeName) start=\(.status.startTime) restarts=\([.status.containerStatuses[]?.restartCount]|add)"'
nmstate-console-plugin-f65d48947-n8mhr node5 start=2026-11-10T16:57:27Z restarts=0
nmstate-handler-hqjsz                  node6 start=2026-11-10T16:58:02Z restarts=0
nmstate-handler-rn22v                  node5 start=2026-11-10T16:58:24Z restarts=0
nmstate-handler-s2g6l                  node4 start=2026-11-10T16:57:48Z restarts=0
nmstate-metrics-dbfdcc78f-s7n52        node5 start=2026-11-10T16:57:55Z restarts=0
nmstate-operator-768f487774-s6mx7      node5 start=2026-11-10T16:57:08Z restarts=0
nmstate-webhook-7b5fdcc49c-67bdx       node5 start=2026-11-10T16:57:57Z restarts=0
```

OLM and the node network:

```
CSV kubernetes-nmstate-operator.v5.0.0-2026-11-10-162515 Succeeded
SUB kubernetes-nmstate-operator AtLatestKnown installed=…-162515 current=…-162515
NNCE node4.okd.sudops.pl.storage-node4 True since=2026-11-10T16:58:42Z gen=3
NNCE node5.okd.sudops.pl.storage-node5 True since=2026-11-10T16:58:38Z gen=3
NNCE node6.okd.sudops.pl.storage-node6 True since=2026-11-10T16:58:57Z gen=3
NNCP storage-node4/5/6 gen=3 Available=True
```

The NNCE transition times are the roll's and the generations are the baseline's: nothing re-enacted in 24 h.

Logs over the whole window, per Deployment (`operator`, `webhook`, `metrics`), all three zero:

```
ocr -n openshift-nmstate logs deploy/nmstate-<x> --since=24h | grep -c -i -E 'no such host|i/o timeout|dial tcp'   # 0
ocr -n openshift-nmstate logs deploy/nmstate-<x> --since=24h | grep -c -i forbidden                               # 0
ocr -n openshift-nmstate logs deploy/nmstate-<x> --since=24h | grep -c -i -E 'level=error|"level":"error"'        # 0
```

Operator lines: `net.ipv4.conf.br-ex.forwarding` 1 on node4, node5 and node6; `up{service="nmstate-monitor"}` = 1
for the whole console window, instance `10.129.0.95:8443` (the metrics pod since the roll). Alertmanager
(`active=true`): `PodDisruptionBudgetAtLimit` ×3 (CNPG primaries), `KubeCPUOvercommit`, `Watchdog`,
`etcdDatabaseHighFragmentationRatio` ×3 (left firing on purpose while defrag is off), `UpdateAvailable` (scos.6
offered since 2026-11-10 22:39Z), `ClusterNotUpgradeable`, `InsightsRecommendationActive`, `CephHealthWarning`. All
known; nothing from `openshift-nmstate`, no `PrometheusKubernetesListWatchFailures`, no `TargetDown`.

Around it: Ceph 3 OSDs up, PGs 129/129 active+clean (128 + `.mgr`), HEALTH_WARN from BlueStore slow ops and the muted
`AUTH_INSECURE_*` checks only; CNPG media, immich and homebox 2/2 with `ContinuousArchiving=True`;
`Upgradeable=False` still names only cluster-logging, loki-operator and the descheduler. The only restarts
cluster-wide since the previous evening were the three transmission containers at 03:00Z, which is their liveness
probe's daily restart.

Decision: the soak passes. The 4.22 build is no longer a rollback target, so its zot images go next, together with
the first 5.0 build (`5.0.0-2026-11-10-154454`, catalog `2026-11-10-160833`), which cannot run correctly and was never
a rollback target. After that the only rollback is v0.87.0 from `operatorhubio-catalog`. Then #43's title and body.

### zot cleanup after the soak

Nothing in the cluster referenced an old image (pods, CSV `relatedImages`, CatalogSources): only the fix build's
operator `14a12630`, handler `f2ae21b0`, console-plugin `ba171f1d` and catalog `7c3867a3`. A delete by digest removes
the manifest for every tag that points at it, so I resolved every tag in the five repositories first:

```
Z=zot.apps.okd.sudops.pl/okd-test
for r in nmstate/operator nmstate/handler nmstate/console-plugin nmstate/bundle nmstate-catalog; do
  for t in $(skopeo list-tags docker://$Z/$r | jq -r '.Tags[]'); do
    printf '%s:%s sha256:%s\n' $r $t "$(skopeo inspect --raw docker://$Z/$r:$t | shasum -a 256 | cut -c1-64)"
  done
done
```

16 tags, 16 different digests, so no kept tag could go with a deleted one. The delete list was the other 11: the
4.22 build (`4.22.0-2026-10-23-195655`: operator, handler, console-plugin, bundle), the 4.21 bundle
(`4.21.0-2026-10-26-123722`), the first 5.0 build (`5.0.0-2026-11-10-154454`, four images) and two catalogs,
`2026-10-27-181517` (`75417f71`, the 4.22 rollback catalog) and `2026-11-10-160833` (`4d5b4043`, the catalog without
`tls_config.yaml`). The operator ran it, by digest:

```
grep -o '^[^ ]*' nmstate-delete-list.txt | while read -r ref; do skopeo delete "docker://$ref" && echo "deleted $ref" || echo "FAILED $ref"; done
# 11 x deleted, 0 FAILED
```

Afterwards each repository holds one tag, `5.0.0-2026-11-10-162515` (catalog `2026-11-10-165132`), at the same
digests as before; the 7 pods kept running and the CatalogSource stayed `READY`. `data-zot-0` read 25.41 GiB free of
48.91 at 17:38Z, unchanged, since a delete frees blobs only at the next GC (24 h interval). The earlier 14.39 GiB had
already grown to 25.41 from the GC of the GitOps test images deleted on 2026-11-10.

The only rollback now is v0.87.0 from `operatorhubio-catalog` (still offered; the `alpha` head is v0.87.3), which has
not been tried on OKD 5.0. The "Rollback to the 4.22 test build" section is gone from the chart README.

### #43 updated

#43's title is now `[nmstate] Remove the ImageStream from the bundle, update to release-5.0` (the shape of #44), and the
body lists its three changes (ImageStream removal, operator pin `fffb76de` → `release-5.0` head `96778808`,
`tls_config.yaml` copied into the operator image, with the `MountVolume.SetUp failed … configmap "nmstate-tls-config"
not found` line) and verifies them with the 5.0 build and this soak instead of the 4.21 build. The operator approved the
text and the diff against the old body first:

```
gh pr edit 43 -R okd-project/okd-operator-pipeline --title '[nmstate] Remove the ImageStream from the bundle, update to release-5.0' --body-file pr43-body.md
```

The draft state was left as it was (`draft=false`, the operator's call). Left on this plan: the zot free-space reading
after the next GC; the catalog PR waits for a maintainer merge and for upstream CI to push `quay.io/okderators/nmstate/*`.

## 2026-11-20 — facts moved from CLAUDE.md and the README TODO

The repo-level `CLAUDE.md` and the README TODO list were trimmed on 2026-11-20. These are the facts about this topic that left them, quoted as whole sentences as they stood at commit 94f34f1 so the history stays with the topic.

### From CLAUDE.md

**OLM catalogs**

- `okd-test-nmstate` — **NMState since 2026-10-26**: our okderators test build from the zot catalog in `components/operators/nmstate-test-catalog/`, since 2026-11-10 16:58Z the **5.0** build (`kubernetes-nmstate-operator.v5.0.0-2026-11-10-162515`, catalog `okd-test/nmstate-catalog:2026-11-10-165132`, from #43's branch: operator `release-5.0`, el10 handler; 24 h soak passed 2026-11-11, so the 4.22 build is no longer a rollback target; the 4.22 build `v4.22.0-2026-10-23-195655` ran from 10-27, the 4.21 build `v4.21.0-2026-10-26-123722` from 10-26) from the zot catalog in `components/operators/nmstate-test-catalog/`, until okderators publishes the fixed bundle (README TODO "NMState from `okderators`").
- **`main` builds OKD 5.0** (`OKD_VERSION=5.0.0-okd-scos.0` since 2026-09-23; it built 4.22 before that); **`release-4.22` builds 4.22 and, since the 2026-10-29 flip, our catalog** (`OKD_VERSION=4.22.0-okd-scos.2`, verified 2026-10-22); **`release-4.21` built it until then** (`OKD_VERSION=4.21.0-okd-scos.10`, and as of 2026-09-09 it was 34 commits behind `main`; the 39-submodules-pin-`release-4.22` count was also from 2026-09-09 and not re-checked).
- So a repo can declare `branch = release-4.21` while the gitlink is a 4.20 commit and every build silently produces 4.20 content — exactly the state nmstate was in on both branches (our PR #30).

**Operator patterns**

- **Since the 2026-10-26 switch to the okderators build the operand lives there too** (`HANDLER_NAMESPACE` from `metadata.namespace`); until then the community v0.87.0 build put it in a hardcoded `nmstate` namespace, which is why namespaced resources in this chart used to set `metadata.namespace: nmstate` (the three RBAC workaround templates that did so are deleted).

### From the README TODO

**NMState from `okderators`**

- This cluster runs `kubernetes-nmstate-operator.v5.0.0-2026-11-10-162515` (since 2026-11-10 16:58Z, after the OKD 5.0 hop; built from #43's branch at `173a239`: operator `release-5.0` `96778808`, el10 handler; catalog `okd-test/nmstate-catalog:2026-11-10-165132`; **24 h soak PASSED 2026-11-11** (read 17:30Z: 0 restarts, NNCPs unchanged, no new alerts, metrics up); the first 5.0 build `v5.0.0-2026-11-10-154454` lacked `tls_config.yaml` in the operator image and ran 16:18-16:58Z with webhook and metrics down; the 4.22 build `v4.22.0-2026-10-23-195655` ran from 2026-10-27, the 4.21 build `v4.21.0-2026-10-26-123722` from 10-26) from the zot test catalog `okd-test-nmstate` (`components/operators/nmstate-test-catalog/`), Subscription `Manual` with `startingCSV`; the operand moved from `nmstate` to `openshift-nmstate`, the handler runs on every node (the per-node gate the switch used, a node label plus the CR `nodeSelector`, was removed after the soak on 2026-10-27), and the three RBAC workaround templates are gone. Metrics are scraped now (`controller-manager-metrics-monitor` Up in `openshift-nmstate`; the community build's NetworkPolicy only admitted a `monitoring` namespace).
- The 4.22 build passed its own 24 h soak on 2026-10-29 (0 restarts, NNCPs unchanged, metrics scraped), and #44's body now records that install. Pipeline PRs filed as drafts 2026-10-27: [#43](https://github.com/okd-project/okd-operator-pipeline/pull/43) (`main`), [#44](https://github.com/okd-project/okd-operator-pipeline/pull/44) (`release-4.22`), [#45](https://github.com/okd-project/okd-operator-pipeline/pull/45) (`release-4.21`), [#46](https://github.com/okd-project/okd-operator-pipeline/pull/46) (`release-4.20`). #43 now carries three commits (2026-11-10: ImageStream removal, gitlink to `release-5.0` head `96778808`, and `COPY deploy/handler/tls_config.yaml` into the operator image, without which every 5.0 build ships webhook and metrics pods that cannot start); its title (`[nmstate] Remove the ImageStream from the bundle, update to release-5.0`) and body were updated on 2026-11-11 to cover all three and the 5.0 soak.
- Why: drop the workarounds, get the metrics, and improve okderators, whose nmstate bundle is uninstallable on every catalog (every bundle carries an `ImageStream`: #19's `find ... -name '*.yaml'` misses the extensionless `image-references`; the 4.22 entry is 4.20 code).

**Track upstream fixes for `kubernetes-nmstate-operator` (operatorhubio-catalog) CSV**

- **Track upstream fixes for `kubernetes-nmstate-operator` (operatorhubio-catalog) CSV — THREE RBAC defects (no longer on this cluster since the 2026-10-26 switch to the okderators build; the workaround templates are deleted; what remains is the community upstream issue for (c))** — (a) discovered 2026-05-11: `use` on the `privileged` SCC, missing → new handler pods rejected at admission; (b) same day: `get/list/watch apiservers.config.openshift.io`, missing → handler crashes on startup fetching the cluster TLS profile. Existing pods (15 days old, 20-36 restarts) survived because once admitted and past the startup TLS read, the watch loop doesn't re-check either permission.
- Platform Prometheus therefore couldn't list/watch pods/services/endpoints there, **nmstate metrics were never scraped at all**, and `PrometheusKubernetesListWatchFailures` fired for 12 days. Unlike (a)/(b) the bindings EXIST and are merely wrong, and the subject is a *different* SA — so no pod ever restarts and nothing surfaces it; the closing note in the (a)/(b) bug file predicted a third defect but assumed it would appear via a handler pod.

**OKD 5.0 follow-ups**

- NMState is done: on its 5.0 build since 2026-11-10, 24 h soak passed 2026-11-11 (it never blocked 5.1: no `maxOpenShiftVersion`; its last steps are in the NMState item).

## 2026-11-24 — `main` moved without #43, and why "Deploy NMState" still fails

A maintainer pushed `8bd64ee7c0a3` "[nmstate] Update to latest 5.0 sources" straight to `main` on 2026-11-10 16:24Z. It sets the `nmstate/operator` gitlink to `967788083514`, the same commit #43 pins (now 2 behind `release-5.0`), and moves `nmstate/console-plugin` `c5a19713bf01` → `57e2ff700e00` with a 6-line `console-plugin.Containerfile` change. #43 is still open and `mergeable: clean`; what it adds over `main` is now only its own two fixes:

- `build.sh`: the ImageStream removal matching on content (`manifests/image-references` has no `.yaml` extension);
- `operator.Containerfile`: `COPY deploy/handler/tls_config.yaml …`.

The only "Deploy NMState" run on `main` since then (44105656020, 2026-11-17, triggered by an sr-iov push) pushed `console-plugin`, `handler` and `operator` to `quay.io/okderators/nmstate/*` with no `unauthorized` (the quay permission problem from #45 is gone), then failed in `make bundle`:

```
operator-sdk_1.37.0 generate bundle -q --overwrite --version 5.0.0-2026-11-17-164436 … --deploy-dir … --crds-dir deploy/crds …
Error: invalid command options: none of --input-dir, --deploy-dir, or --crds-dir may be set if reading from stdin
```

operator-sdk v1.37.0 decides it is reading from stdin when stdin is a named pipe (`internal/cmd/operator-sdk/generate/internal/genutil.go`, `IsPipeReader`: `info.Mode()&os.ModeNamedPipe != 0`), and `bundle.go` then rejects `--deploy-dir`/`--crds-dir`. The upstream Makefile's `bundle` target passes both. A GitHub Actions `run` step's stdin is a pipe; our cluster build Job's was not, which is why the same Makefile built there. The fix is `make … bundle < /dev/null` in `nmstate/build.sh` (a character device, not a pipe). Not proposed upstream yet.

The `rhel-9-server-ose` repo errors in the same log (`Could not resolve host: base-5-0-rhel9.ocp.svc`) are from a Containerfile repo list and did not stop the image builds.

## 2026-11-24 — refreshing #43–#46: the CI fix, new heads, builds that behave like CI

**The change.** Four fork branches `nmstate-refresh-{5.0,4.22,4.21,4.20}` were pushed, then fast-forwarded onto the PR branches once their builds passed. Each branch gets two commits (#43 first merges `main` to pick up 8bd64ee without a force-push):
- `[nmstate] Run make with stdin from /dev/null`;
- `[nmstate] Update submodules to the release-X heads`.

| branch | operator | console-plugin |
|---|---|---|
| 5.0 | 9677880 → 5f4a6d0 (+2: OCPBUGS-136668, obsolete validating webhooks removed on upgrade) | 57e2ff7 → ddc329a |
| 4.22 | 1d6d332 → df994d6 (+2: the same backport) | 25b8f81 → 15698a5 |
| 4.21 | bc318d1 (already the head) | f280b31 → 1db15d4 |
| 4.20 | 6ecae5d → 05a8f6d (+2: an e2e test only) | 29b58ce → bdaa05d |

**Reproducing CI on the cluster.** The build Job got a `PIPE_STDIN=1` mode. A pipe on the Job's own stdin would never reach `make`: the Job starts every pipeline step with `&`, and a background command in non-interactive bash gets `/dev/null`. So the pipe is created inside, for `build_bundle` only, and the log records `INFO STDIN-IS-PIPE` from there. The Job also got a `tls-config` check: the file must be present on 5.x and absent before.

**Runs:**
- the old #43 head (2026-11-24-182153): `STDIN-IS-PIPE`, then `none of --input-dir, --deploy-dir, or --crds-dir may be set if reading from stdin`, `make[1]: *** [Makefile:277: bundle] Error 1`. The same failure as CI run 44105656020;
- `nmstate-refresh-5.0` (184558): RESULT PASS, `tls_config.yaml` present, `operator-sdk bundle validate` 0 errors;
- 4.22 (191809, after a first attempt failed in `init` on a quay CDN `remote error: tls: internal error`): RESULT PASS, `tls_config.yaml` absent as expected;
- 4.21 (205029, after a first attempt failed on a 502 from zot): RESULT PASS;
- 4.20: not run yet.

Three earlier demo attempts failed against zot itself (two 504s, one in the tag check). That led to the zot Route timeout of 3m, the `list-tags` tag check, and the build Jobs reading zot through its Service (`blog/blog-zot-pullthrough-draft.md`, 2026-11-24).

## 2026-11-25 — the refreshed 5.0 build installed here

The 4.20 build failed once overnight in `build_bundle`: a `skopeo inspect` of its own console-plugin tag through zot's Service got `EOF` after zot spent 1m59s asking the four sync upstreams (zot logged a `200` for the same request at the moment the client gave up). The logging check run was hammering zot at the same time. Rerun alone at 23:28Z: `RESULT PASS full 2026-11-24-232812`. The two Jobs' `verify` steps also needed `opm render` through the plain-HTTP Service: opm v1.74.0 passes an explicit `InsecureSkipTLSVerify=false`, which overrides `insecure = true` in registries.conf, so both Jobs now install `opm` behind a shim that adds `--skip-tls-verify` to `render`.

Catalog (`MODE=catalog`, `release-5.0` only, `catalog-branches.tsv` INSTALLED now includes this cluster's `v5.0.0-2026-11-10-162515`): `RESULT PASS catalog 2026-11-25-120918`, image `okd-test/nmstate-catalog:2026-11-25-120918@sha256:91afdc6f…`; the walk from the installed CSV reaches `v5.0.0-2026-11-24-184558`, and without the skipRange it is stranded.

Install, after the network-change pre-flight (NNCP/NNCE Available, backnet up on all three with MTU 9000, only the structural CNPG primary PDBs at 0, CNPG archiving True, `br-ex.forwarding` 1 on all three):

- InstallPlan `install-cghpb` (CSV, CRD, SA, RBAC; bundle `sha256:15a65c7a…`), approved 12:30Z; CSV `Succeeded` 12:30:58Z.
- Handler DaemonSet rolled 12:31:17–12:31:52Z; NNCEs back to `Available` within seconds; `nmstate-tls-config` present.
- After the roll and again at T+15 (12:47Z): backnet unchanged, CNPG archiving True, `br-ex.forwarding` 1 on all three.
- Argo CD showed `nmstate-operator` Degraded for ~4 min: the Subscription kept `ResolutionFailed` (`ConstraintsNotSatisfiable`, both CSVs existing at once) until OLM's next resolution at 12:36Z. Transient.

Soak 2026-11-25T12:31:52Z → 2026-11-26T12:31:52Z. Rollback until then: catalog `sha256:7c3867a3…` and `startingCSV` `v5.0.0-2026-11-10-162515` (both kept).

## 2026-11-26 — soak of the refreshed build passed

24 h from 2026-11-25T12:31:52Z, posted on #43: CSV `kubernetes-nmstate-operator.v5.0.0-2026-11-24-184558` Succeeded, 3 NNCPs and NNCEs Available, 0 restarts in `openshift-nmstate` (operator, handler, webhook, metrics, console-plugin), nothing at `up==0`, and `br-ex.forwarding` 1/1/1 at T+25 h (operator-run sysctl read, 13:50Z). The rollback build `v5.0.0-2026-11-10-162515` and catalog `7c3867a3` can now be deleted from zot.

## 2026-11-30 — #43–#46 merged, CI deployed, catalog PRs open

The maintainers merged #43–#46 at 10:37Z. All four `Deploy NMState` runs passed (main 46401817079, release-4.22 46401773083, release-4.21 46401747972, release-4.20 46401722721). The bot opened catalog-index #75 (`release-5.0`: `kubernetes-nmstate-operator.v5.0.0-2026-11-30-103814`, `replaces: …v4.22.0-2025-12-14-152353`) and #74 (`release-4.22`: `…v4.22.0-2026-11-30-103757`, same `replaces`). The `release-4.21` and `release-4.20` runs opened no catalog PR, because `operator-deploy.yaml` on those branches has no `catalog-pr` job (on `main` it is gated by `inputs.update_catalog`). That matches the maintainers' answer on okd-operator-pipeline#31 (2026-11-17): only the latest release and candidate OKD catalogs are kept current, older ones are not updated, and users are expected to update their clusters. The 4.20 and 4.21 entries are a bug fix, not a refresh, though: the published heads there (and on 4.22, and the 4.22 bundle on `release-5.0`) carry the ImageStream, so the operator cannot be installed from those catalogs (catalog-index #45, closed unfixed; #47, open with several reporters). So they were opened by hand, as cert-manager 1.20 had been (#60/#61): draft #76 (`release-4.21`, commit 78f3391) and #77 (`release-4.20`, ab9c86f), from the fork.

Method, with opm v1.74.0 darwin-arm64 (sha256 `0ce2671c…627f`, matching the release's `checksums.txt`). opm needs a containers `policy.json` to pull and the Mac has none, so it ran with `HOME` pointing at a scratch directory holding `{"default":[{"type":"insecureAcceptAnything"}]}`:

```
CHECK reproduce-head PASS kubernetes-nmstate-operator.v4.21.0-2026-05-05-165851 byte for byte
CHECK bundle-name PASS kubernetes-nmstate-operator.v4.21.0-2026-11-30-103752
  new kinds: ClusterServiceVersion CustomResourceDefinition | head kinds: ClusterServiceVersion CustomResourceDefinition ImageStream
CHECK no-imagestream PASS new bundle has none
CHECK negative-control PASS fails: not found in any channel entries
CHECK opm-validate PASS release-4.21
CHECK channel-head PASS kubernetes-nmstate-operator.v4.21.0-2026-11-30-103752
```

Same result on `release-4.20` (head `v4.20.0-2025-12-27-212436`). The first run passed two checks on empty output when every pull failed; the script now stops if a render is empty. Both PR bodies say "Part of #47", so the first merge does not close the issue. The operator marked both ready for review the same day. Comments linking #74–#77 went on catalog-index #47 and pipeline #34. On pipeline #31 a compatibility table (catalog heads per branch against each OKD release) was posted, after the maintainers' 2026-11-17 answer covered only which catalogs get updates.

This cluster stays on the soaked zot build `v5.0.0-2026-11-24-184558` until #75 merges. Moving to `okderators` changes the CatalogSource, so it is a re-subscribe, not an OLM upgrade.

## 2026-11-30 — a compatibility matrix for the pipeline (#31)

The maintainers' answer on #31 (only the latest and candidate catalogs are kept current) did not address the ask, a per-branch table of what each catalog ships. A reply with a hand-made table went on #31, then the table became a file: `COMPATIBILITY.md` plus `scripts/compatibility-matrix.sh` in the fork, branch `feature/compatibility-matrix` (first commit `f73f609`, pushed; no PR yet).

The script reads the four `okderators-catalog-index` release branches with git, yq and jq (no opm), takes the head of each package's default channel, and marks:

- ❌ `olm.maxOpenShiftVersion` below the branch's OKD release (5.0 counts as 4.23);
- ⚠️ a package versioned like OKD releases (its head on some branch equals that branch's release) whose head was built for an older release. The operator asked for this one after seeing `cephcsi-operator` 4.21.0 in the 5.0 catalog.

On the catalogs of 2026-11-30 (`release-5.0` 72eb5d9): none of the 20 OKD-versioned packages on `release-5.0` is a 5.0 build (catalog-index #62), and six heads are capped below 5.0: logging and Loki 6.3 (4.20), the descheduler 5.3, `odf-operator`, `odf-dependencies` and `okd-secondary-scheduler-operator` (4.22). The first run died silently under `set -euo pipefail`: a false `[ … ] && echo` as the last command of a piped `while` loop fails the pipeline; `if` fixes it.

## 2026-12-16 — re-subscribe to the official okderators 5.0 build

catalog-index #75 (merged 2026-12-14) put `kubernetes-nmstate-operator.v5.0.0-2026-11-30-103814` on okderators `release-5.0`. Its channel entry only `replaces` `v4.22.0-2025-12-14-152353`; our test CSV `v5.0.0-2026-11-24-184558` is not in the chain and FBC ignores the CSV's `olm.skipRange`, so OLM offers no upgrade. Same re-subscribe as the descheduler (12-14) and cert-manager (12-15): CSV first, then the Subscription, ArgoCD recreates it.

What was checked before (read-only):

- Source: pipeline `main` `nmstate/` tree `2077fa36` equals the tree of our test build's branch commit `93f2f38` (gitlinks operator `5f4a6d0`, console-plugin `ddc329a`). Only build time (11-30 vs 11-24) and registry differ.
- The FBC bundle entry carries the CSV and one CRD (`nmstates.nmstate.io`) as `olm.bundle.object`. CSV diff against the installed one, image refs and version strings normalised: identical except an API-server-defaulted `protocol: TCP`. CRD spec identical to live.
- Ownership: the CSV owns only Deployment/SA `nmstate-operator` and one ClusterRole/CRB (plus the OperatorCondition's Role/RoleBinding). Everything the nodes depend on (handler DaemonSet, webhook, metrics, console plugin, RBAC, NetworkPolicies, MWC, VAP, ConsolePlugin) is owned by `NMState/nmstate`, so the CSV delete leaves it running. The other three CRDs carry `olm.managed` labels from the v0.87 days but belong to no CSV; the operator applies them itself.
- The MWC on this build has three webhooks, all `failurePolicy: Ignore` (the chart README's "two with Fail" was stale).
- Images on quay, amd64: operator `bf140aff…`, handler `8403091b…`, console-plugin `bfc1b7f2…`, bundle `5.0.0-2026-11-30-103814`. Rollback images in zot (`f2ec3364…`, `91e95d2f…`, `bca19cf9…`) checked by digest.

Plan reviewed by Opus before the run; it added the `/25` route (`192.168.10.128/25 via ceph-shim`, table 254) and the unused NIC to the before/after network-state baseline, a live 5 s watch during the handler roll with the emergency stop typed out, and a check that the old operator Deployment is gone before approval.

Sequence (UTC), every mutation by the operator:

1. Pre-flight 11:33Z: nodes Ready, MCP master updated, only the three structural CNPG primary PDBs at 0, CNPG archiving True ×3, Ceph only `BLUESTORE_SLOW_OP_ALERT` + muted, OSDs 3/3, PGs 129/129 clean, NNCP/NNCE Available gen 3; `br-ex.forwarding` 1/1/1.
2. `34c890d` `source: okderators`, `startingCSV: …v5.0.0-2026-11-30-103814`; the Subscription followed at 11:41Z and stayed `AtLatestKnown` on the test CSV.
3. ~12:51:40Z `oc -n openshift-nmstate delete csv kubernetes-nmstate-operator.v5.0.0-2026-11-24-184558 && oc -n openshift-nmstate delete subscription kubernetes-nmstate-operator`. ArgoCD recreated the Subscription at 12:51:42Z. Handlers, webhook and NNCEs untouched; Deployment `nmstate-operator` NotFound.
4. InstallPlan `install-qrv2c`: only `…v5.0.0-2026-11-30-103814`; steps CSV, CRD `nmstates`, SA, ClusterRole, ClusterRoleBinding. CSV and CRD from the bundle unpack ConfigMap identical to the FBC copies (`diff` exit 0). Approved.
5. Operator pod 12:57:27Z; CSV `Succeeded` 12:58:11Z. The operand rolled at once (no leader-lease wait, the old pod had been gone for minutes): webhook, metrics, console plugin 12:58:00Z; handler node6 12:58:00Z (pulled, Ready 12:58:44Z), node5 12:58:44Z, node4 12:58:52Z, all three Ready on `8403091b` at 12:59:17Z. Each new handler re-applied its node's NNCP: NNCEs went Progressing (node5/node6 12:58:55Z, node4 12:59:22Z) and were all Available again at 12:59:44Z.
6. The 5 s watch (12:53–13:04Z) saw OSDs 3/3 and PGs 129/129 clean throughout, no NNCE `Failing`.

Checks after: Subscription `AtLatestKnown` on the new CSV; all operand pods on quay, 0 restarts; `NMState` Available; NNCP/NNCE Available gen 3, nothing Failing; network state per node identical to the pre-flight baseline (interfaces, MTU 9000, addresses, the `/25` route, `enp1s0f1np1`), nmstate still `nmstatectl 2.2.62`; Ceph unchanged; CNPG archiving True ×3; all 52 apps Synced/Healthy; `nmstate-console-plugin` still in `spec.plugins`; MWC webhooks on `openshift-nmstate/nmstate-webhook` with a caBundle; no `nmstate-cert-manager` pod. `br-ex.forwarding` 1/1/1 right after the roll (operator).

Operator reads: Alertmanager (`active=true`) only the standing set (PDB ×3, `KubeCPUOvercommit`, `etcdDatabaseHighFragmentationRatio`, `CephHealthWarning`, `SamplesMissingTBRCredential`, info ones incl. `TrueNASUpdateAvailable`), nothing new; `up{service="nmstate-monitor"}` = 1; `br-ex.forwarding` 1/1/1 again at T+15.

Soak 2026-12-16T12:59:17Z → 2026-12-17T12:59:17Z. Rollback until then: test catalog `okd-test-nmstate` + `startingCSV` `v5.0.0-2026-11-24-184558`, same CSV-first re-subscribe.

## 2026-12-18 — soak passed, test catalog removed

Soak read on 2026-12-18 (~45 h after the roll):

- every pod in `openshift-nmstate` (operator, handler ×3, webhook, metrics, console plugin) 0 restarts since 2026-12-16 12:57–12:58Z;
- NNCPs `storage-node4/5/6` and their NNCEs Available, CSV `kubernetes-nmstate-operator.v5.0.0-2026-11-30-103814` `Succeeded`, Subscription `AtLatestKnown`, one InstallPlan (`install-qrv2c`, Complete);
- `br-ex.forwarding` 1/1/1 and the Alertmanager standing set only (operator reads); Ceph read `HEALTH_OK` that morning, so `CephHealthWarning` had cleared on its own.

Live MWC `nmstate` on the official build: three mutating webhooks (`…-mutate`, `…-status-mutate`, `…-timestamp-mutate`), all `failurePolicy: Ignore`. The chart README's rule about two `Fail` webhooks was stale and is rewritten.

The cleanup commit:

- `bootstrap/root-app/values.yaml`: entry `nmstate-test-catalog` removed; `components/operators/nmstate-test-catalog/` deleted. Root-app render 52 → 51 Applications.
- `components/operators/nmstate/values.yaml`: `startingCSV` dropped (a commented example, as in the cert-manager and descheduler charts). OLM ignores `startingCSV` once a CSV is installed, so ArgoCD only removes the field from the live Subscription spec; rendered vs live differed in that field alone.
- Chart README: status, the MWC rule, the images rule (quay by digest, not zot), the emergency stop without the per-node label, the rollback to `operatorhubio-catalog` v0.87.x (head v0.87.3 on 2026-12-18, v0.87.0–v0.87.2 still listed, none tried on 5.0).
- README TODO "NMState from `okderators`" removed: catalog PRs #74 (`release-4.22`), #76 (`release-4.21`) and #77 (`release-4.20`) merged 2026-12-14 with #75, so nothing upstream is open for this work.

zot: 17 manifests left from our builds: catalog `okd-test/nmstate-catalog:2026-11-25-120918` (`sha256:91afdc6f…`, the digest the CatalogSource ran) and `okd-test/nmstate/{operator,handler,console-plugin,bundle}` at the 5.0 test tag `5.0.0-2026-11-24-184558` and the three PR-build tags `4.20.0-2026-11-24-232812`, `4.21.0-2026-11-24-205029`, `4.22.0-2026-11-24-191809`. The digest list was resolved one ref at a time with `set -o pipefail`, retries and a check against the empty-input hash (the 502 trap from the cert-manager cleanup).

Deleted by the operator after the CatalogSource was pruned (ArgoCD at `4807f20`; app, CatalogSource and catalog pod NotFound): `skopeo delete` by digest over the list, `17`. `skopeo list-tags` on all five repos returns nothing afterwards. The NMState okderators work is closed: the cluster runs the official build, nothing upstream is open, and no test artifact is left in git, the cluster or zot.
