# paperless-ngx on TrueNAS — design record and build notes

Working notes for putting the freelance paperwork (taxes, expenses, invoices, electricity and water bills) into one
filed, full-text-searchable, sortable archive, with "where does the money go" answerable per month and per category,
and plain-language questions (RAG) answered by a model that runs in the house. paperless-ngx runs as a TrueNAS SCALE
25.10 catalog app, declared in `ansible/truenas`; the cluster is not involved apart from one alert rule later.
Chronological, appended as the work happens. Everything below the design record is dated.

## Design record (approved 2026-11-05)

### What the operator decided (2026-11-05)

- Tool: paperless-ngx. Documents arrive "99% pdf via mail or downloadable via portal". Mail is Tuta, which has no
  IMAP and no automatic forwarding, so documents are dropped in by hand; no mailbox is connected.
- No drop folder: upload through the web UI from the Mac and the Mac mini. One user, from home.
- Database: not SQLite (the operator has seen it corrupt often).
- AI: Ollama on the Mac mini (M4 Pro, 64 GB) at `192.168.1.3`; RAG wanted. Polish documents, PLN.
- Models after a side-by-side test (one Polish invoice prompt, `--think=false`): generation `gemma4:26b` (44.8 tok/s,
  clean Polish; `gemma4:26b-mlx` 40.2 tok/s; `qwen3.6:35b-mlx` 72.6 tok/s but it called a VAT invoice "paragonowa" and
  gave a hedged date), embeddings `bge-m3`. Speed paperless can spare, wrong Polish it cannot.
- Cost figures are an overview, not tax filing: one amount per expense in the currency paid, no net/VAT split;
  categories as tags (children of a parent tag `Category`), sender = correspondent, type = bill, invoice, receipt or
  tax document; totals per month × category from a small script; amounts typed by hand first.
- Offsite copy unencrypted, like the photos; Synology folder `photo/backups/paperless`; existing pile about 300
  documents, no Office files.
- Hosting (my recommendation, not contradicted): a TrueNAS catalog app, not the OKD cluster, so the archive does not
  depend on the cluster being up.

### Anti-goals

- A document leaves the house for a hosted model. No hosted LLM backend is ever configured.
- SQLite anywhere.
- A backup that stops without anyone noticing (the exporter stops while the Cloud Sync tasks keep reporting success
  against a frozen export, the failure the old C2 photo task had).
- TrueNAS settings changed in the web UI. Everything the role can declare is declared. Paperless's own content (tags,
  types, correspondents, custom fields, saved views) is application data, created in the paperless UI and covered by
  the exporter.

### Verified facts

- Catalog app `paperless-ngx` in `truenas/apps` `ix-dev/community`, app version `1.6.78`, paperless-ngx `3.4.2`. It
  always uses Postgres (selector 17, deprecated, or 18), Valkey 9.1.3, optional Tika + Gotenberg.
- Values: `TZ`; `paperless.{postgres_image_selector, db_password, redis_password, secret_key, admin_user, admin_mail,
  admin_password, enable_trash, enable_tika_gotenberg, additional_envs[{name, value, container}]}`; `run_as`;
  `network.web_port`; `storage.{data, media, consume, trash, postgres_data}` plus `additional_storage[]`;
  `resources.limits`. `admin_user`, `admin_mail`, `admin_password` are `immutable: true` and used only at the first
  install. Only `postgres_data` has `auto_permissions`. The compose template keeps only `additional_envs` entries whose
  `container` is `paperless`.
- Paperless 3.x: OCR mode `auto`; the image ships no Polish pack, `PAPERLESS_OCR_LANGUAGES=pol` installs it at every
  start; duplicates are imported by default since 3.0, `PAPERLESS_CONSUMER_DELETE_DUPLICATES=true` refuses them (the
  docs describe it for the consume directory only); nested tags since v2.19. AI is off by default; a value in the
  admin UI's Application Configuration overrides the environment.
- `app.ip_choices` on this box offers only `0.0.0.0`, `::` and `192.168.10.10`, so the UI also answers on the backnet,
  the same accepted exposure as garage and Syncthing.

### Design in one screen

- App `paperless`, community train, version pinned in `truenas_paperless`, Postgres 18, Tika/Gotenberg off, in-app
  trash off (snapshots cover deletions), `run_as` 568:568, port 30070, plain HTTP, `PAPERLESS_URL` on the NAS address.
- Datasets `paperless` (parent) with `data`, `media`, `consume`, `postgres`, `export`, all `host_path` so snapshot and
  Cloud Sync tasks can name them. `consume` exists only because the app requires the path.
- Secrets: `db_password`, `redis_password`, `secret_key` generated at create time (garage pattern); admin password in
  the vault, first install only.
- Backups: a recursive snapshot task every 6 h kept 90 d; a nightly `document_exporter` into `paperless/export`; two
  Cloud Sync legs from it (Synology `COPY`, Hetzner Storage Box `SYNC`); a restore test into a throwaway second app
  before the pile is imported; a `TrueNASPaperlessExportStale` alert (36 h / 72 h) in the existing PrometheusRule.
- AI last: Ollama endpoint, `gemma4:26b`, `bge-m3` embeddings, Polish output, all in the environment.
- Order: datasets, the app, snapshots/exporter/Cloud Sync/alert, restore test, Ollama hookup, document model and totals
  script, the existing pile.

## 2026-11-05 — Task 1: datasets and the app in code

Declared, not yet deployed (the vault is interactive, so the operator runs `playbook.yml`).

**Datasets** (`ansible/truenas/group_vars/all.yml`, after the `s3/*` tree): `paperless` 128K parent first, then `data`,
`media`, `consume`, `export` at 128K and `postgres` at 16K (Postgres pages are 8K). No `owner_uid`: the role chowns, as
for Syncthing.

**`truenas_paperless` block** (next to `truenas_syncthing`): app `paperless`, catalog app `paperless-ngx`, train
`community`, version `"1.6.78"`, 568:568, port 30070, bind `0.0.0.0` (the box offers no frontnet-only address, so the
app gets `host_ips: []`), 2 CPUs and 4096 MB, admin user `admin`, admin mail `paperless@homelab.sudops.pl` (required by
the schema, no mail is sent). `envs`: `PAPERLESS_URL=http://192.168.1.25:30070`, OCR `pol` / `pol+eng`, date parser
`pl+en`, `PAPERLESS_CONSUMER_DELETE_DUPLICATES=true`, and `PAPERLESS_FILENAME_FORMAT`. `PAPERLESS_SEARCH_LANGUAGE` is
left unset. `ai_envs` holds the eight AI settings, composed in by one variable:

```yaml
truenas_paperless_ai_enabled: false
truenas_paperless_additional_envs: "{{ truenas_paperless.envs + (truenas_paperless.ai_envs if truenas_paperless_ai_enabled | bool else []) }}"
```

Every entry carries `container: paperless`: the schema requires the key and the compose template keeps only those.

**The filename format.** Ansible would render `{{ created_year }}` to an empty string and every file would land under
`//-`, so the value is tagged `!unsafe`. Placeholders `created_year`, `correspondent` and `created` are in the usage
docs' placeholder list, and `{{ title }}` is a documented filename placeholder too (paperless-ngx v3.4.2
`docs/advanced_usage.md:401-407`), so the template `{{ created_year }}/{{ correspondent }}/{{ created }} {{ title }}`
is confirmed.

**AI output language.** `PAPERLESS_AI_LLM_OUTPUT_LANGUAGE` goes through `get_language_name`
(`src/paperless_ai/ai_classifier.py:85-90`), which returns a non-code string unchanged, so `Polish` reaches the prompt
as is.

**Role section** (`roles/truenas-apps/tasks/main.yml`, after Syncthing): stat and chown the four non-Postgres paths to
568; generate the three secrets (`openssl rand -hex 32`, `no_log`) only when the app is absent and the vault password
exists; build `_pl_values` once; create with `app.create --job` (`no_log`, `failed_when: false`, job-record read and
real-reason fail); reconcile on a signature over run_as, port + host_ips, every storage path, the env names=values, the
trash/Tika booleans and the Postgres selector. The update sends `TZ`, `run_as`, `network`, `storage`, `resources` and
`paperless` = the live `paperless` dict combined with the declared one minus `db_password`, `redis_password`,
`secret_key`, `admin_user`, `admin_mail`, `admin_password`. The live dict carries the generated secrets through, since
`app.update` merges top-level keys (the garage reconcile shows it). The whole live `app.config` is never echoed. A
failed update is surfaced through `core.get_jobs` filtered on `app.update`. If the vault lacks
`truenas_paperless_admin_password` and the app is absent, the create is skipped with a loud message.

**Checks** (nothing ran against the box):

```
ansible-playbook -i localhost, -c local ansible/truenas/tests/paperless-render.yml                                 # red before the vars existed ('truenas_paperless_additional_envs' is undefined), green after
ansible-playbook -i localhost, -c local ansible/truenas/tests/paperless-render.yml -e truenas_paperless_ai_enabled=true   # green, eight PAPERLESS_AI_* names present
cd ansible/truenas && ansible-playbook -i inventory.yml playbook.yml --syntax-check                                # rc 0
```

The role section was also exercised with a stub `midclt` on `PATH` that logged its arguments: no create without the
vault password; a create payload with the three generated secrets and literal `{{ created_year }}` braces; no
`app.update` when the live config matches; and on drift an update payload with only the six top-level keys, the live
secrets carried through, and the admin fields taken from the live dict, not the declared one.

## 2026-11-05 — Task 2: nightly export, snapshots, offsite copies, alert rule

The paperless data is backed up as a `document_exporter` run, not by copying the live dataset: the export is a
self-consistent set (originals, archive PDFs, a manifest that carries the database), and it is what the two Cloud Sync
legs copy. Per the docs (administration, "Document exporter"), `-d` deletes files of removed documents from the
target, and `--no-progress-bar` keeps it quiet for cron.

**Script.** `ansible/truenas/roles/truenas-tasks/files/paperless-export.py <textfile-dir> --app-name paperless
--export-host-path /mnt/tank/paperless/export --export-container-path /paperless/export [--docker /usr/bin/docker]`.
Container lookup is `docker ps -q --filter label=com.docker.compose.project=ix-paperless --filter
label=com.docker.compose.service=paperless` and must return exactly one id. The labels are unverified until the app
exists (Task 3 Step 4); the fallback is `--filter name=ix-paperless-paperless-1`. The exec has no `-u`: the container
runs as 0:0 and the image wrapper drops to the paperless user (568), so the files come out 568-owned. After a zero
exit it counts `documents.document` records in `manifest.json` and writes the `.prom` file atomically (temp file
without the `.prom` suffix, `os.replace`), as the textfile collector does. Silent on success; one stderr line and a
non-zero exit on every failure, with the old `.prom` untouched (so the staleness alert keeps counting from the last
good run). `--docker` exists so the tests can pass a fake binary's absolute path.

**Tests (RED then GREEN).**

```
python3 -m unittest ansible/truenas/tests/test_paperless_export.py -v    # RED: FileNotFoundError, the script did not exist (5 errors)
python3 -m unittest ansible/truenas/tests/test_paperless_export.py -v    # GREEN: 5 tests OK
```

They cover success (both metrics, documents = 3 out of a manifest that also holds tag and user records, timestamp
about now, `os.replace` called with no `.prom` present and a temp name not ending in `.prom`, the right exec argv) and
four failures (no container, two containers, exporter exit 1, manifest missing), each with a non-zero code, a stderr
line and a pre-existing `.prom` left byte-identical.

**Ansible.** `truenas_paperless_export` in group_vars (cron `15 4 * * *`, description `paperless export (managed by
ansible/truenas)`, stdout hidden, stderr kept so a failure is mailed). The cron command passes every argument
explicitly. A recursive snapshot task on `paperless` (every 6 h, 90 days). Two Cloud Sync tasks on
`paperless/export`: Synology `COPY` at 04:45 into `photo/backups/paperless`, Hetzner `SYNC` at 07:30 into `/paperless`
with `transfers: 2`, both from a snapshot, no excludes. 07:30 is after the Immich offsite leg (06:00) because the box
allows 10 connections per account and each task can open 2 transfers plus 8 checkers; the pre-check is the Immich
task's finish time over the past week (PromQL in the task report), and the paperless leg moves later if that leg ever
runs close to 07:30. Both reuse the Immich legs' credentials (`synology-sftp`, `hetzner-storagebox`), so no new vault entries.

**Alert group `truenas-paperless`** (`TrueNASPaperlessExportStale`: warning at 36 h, critical at 72 h, both `for: 15m`
with `keep_firing_for: 2h`, and a critical `absent_over_time(...[36h])` rule with a `window` label, for the same reason
the Cloud Sync rules carry one). It is validated here but committed in Task 3, after the first export has produced the
series: the absent rule would otherwise fire from the commit until the app exists and dirty the health sweeps the Rook
stages gate on.

Checks: `ansible-playbook -i inventory.yml playbook.yml --syntax-check` rc 0; `helm lint` clean; `helm template |
kubeconform -strict -ignore-missing-schemas` 5 valid, 0 invalid. Nothing ran against the box or the cluster.

## 2026-11-06 — Task 3, first playbook run: vault quoting, then a catalog version that no longer exists

The first run stopped in the `pre_tasks` vault load: `include_vars` failed, and `no_log: true` hid why. To get the
reason without showing a value, the decrypted vault went through a checker that prints only the YAML error and its
position, redacting the fragments PyYAML quotes in its messages:

```
ansible-vault view vars/vault.yml | /opt/homebrew/Cellar/ansible/14.5.0_3/libexec/bin/python -I vaultcheck.py
YAML ERROR: while scanning for the next token | found character '<redacted>' that cannot start any token | line 69, column 39
```

The new `truenas_paperless_admin_password` value was in double quotes and contained characters that ended the
scalar early. Single quotes fixed it (inside them only `'` needs escaping, as `''`). The role passes the password
through `to_json` inside an argv list, with no shell, so any character is safe once the YAML parses.

The second run created the datasets (`tank/paperless/{data,media,consume,postgres,export}`), the export cron job
(id 5, 04:15 daily), both Cloud Sync tasks (ids 3 and 4, not run yet) and the 6-hourly snapshot task on
`tank/paperless` (90 days), but no app. The middleware job log had the reason:

```
midclt call core.get_jobs '[["method","^","app."]]' '{"order_by": ["-id"], "limit": 5}'
app.create FAILED: [ENOENT] Version 1.6.78 not found in paperless-ngx app
```

`catalog.get_app_details paperless-ngx` offers one version only: `1.6.79` (app version 3.4.2), published
2026-11-05 17:13Z by truenas/apps `fe7f2337fd`, about two hours after Task 1 pinned 1.6.78. That commit changes the
chart version and one image tag (`8.39.0` → `8.40.0`), nothing in the schema. The catalog keeps only the newest
version of each app, so a pinned version breaks the next fresh create whenever the catalog moves. The pin is now
`1.6.79`. The same holds for Task 3 Step 5: the throwaway restore app must be created with whatever version the
catalog offers on that day.

## 2026-11-06 — first start hangs in `usermod`; paperless now runs as uid 1000

With 1.6.79 the create job succeeded (job 71672), but the app stayed `DEPLOYING` and the `paperless` container
`starting`, with an empty `data` dataset, for over 30 minutes. My first guess, that the Polish OCR install needs root
and the container is non-root, was wrong. `truenas_admin` cannot reach the Docker socket, but the middleware log
stream works when `midclt subscribe` gets an event count and a timeout:

```
midclt subscribe -n 60 -t 20 'app.container_log_follow:{"app_name": "paperless", "container_id": "<id>", "tail_lines": 60}'
11:20:37 [init-start] paperless-ngx docker container starting init as root
11:20:37 [init-user] Mapping UID for paperless to 568
11:20:52 [init-tesseract-langs] Installed tesseract-ocr-pol
```

Nothing after 11:20:52. In the image's s6 graph, `init-migrations` waits for `init-folders` and
`init-compile-bytecode`, both of which print a first line at once, and neither had. Both wait for
`init-modify-user`, which printed "Mapping UID" but never "Mapping GID"/"No GID changes". On the host:

```
ps -eo pid,stat,etime,time,args | grep usermod
2275672  D  26:22  00:00:04  usermod --non-unique --uid 568 paperless
grep ctxt /proc/2275672/status   # 7823, then 7873 ten seconds later
```

`usermod` had been in uninterruptible I/O wait for 26 minutes with 4 s of CPU, advancing at about 5 blocking
waits a second. The catalog passes `run_as` (568, the apps account) as `USERMAP_UID`, and the image's `paperless`
user is uid 1000 with home `/usr/src/paperless`. `usermod --uid` re-owns everything in that home, which in a container
means copying each image file into the writable layer, and Docker's storage here is `tank/ix-apps` on the RAIDZ2 HDDs.
The pool itself was not the bottleneck: `zpool iostat -l` showed sync-write waits of 1-2 ms, and the busy datasets were
garage's `tank/s3/meta` (writes) and `tank/media` (reads), with `tank/ix-apps/docker` nearly idle. Which kernel path
makes each step that slow was not established. What matters operationally is that every container recreate (any
`app.update`, catalog upgrades) starts from a fresh writable layer and repeats it.

Fix: `run_as` 1000:1000 (the catalog's minimum is 568, no maximum; uid and gid 1000 are unused on the box). The role
already chowns `data`, `media`, `consume` and `export` to `run_as` and reconciles `run_as` through `app.update`, so the
change is the two values in `group_vars` plus comments. With `USERMAP_UID` equal to the image's uid, `init-modify-user`
prints "No UID changes" and `usermod` never runs. Checks: `--syntax-check` rc 0, `tests/paperless-render.yml` 8 ok,
`test_paperless_export` 5 tests OK.

Result (playbook run 4, `changed=3 failed=0`: the chown of the four paths, the `app.update` with `run_as` 1000,
and one other): the recreated container logged `[init-user] No UID changes for paperless` at 12:11:48Z, compiled
bytecode in 7 s, applied migrations, and served (`Paperless-ngx version: v3.4.2`) at 12:12:28Z, 40 s after start.
`init-superuser` reported "a user admin already exists": the uid-568 container must have finished its `usermod` and
run migrations and the superuser step before `app.update` replaced it, with the same vault password. `data`, `media`,
`consume` and `export` read 1000:1000; app state RUNNING.

## 2026-11-06 — Task 3 Steps 2-4: login, reconcile check, first documents

Login with the vault password works. The second playbook run reported `changed=0` and the converge assert passed. The
reconcile check (Step 3) set `PAPERLESS_DATE_PARSER_LANGUAGES` to `en+pl` in git (875ad6a), and the next run made one
change: `app.config` read `en+pl` and the container was recreated (`No UID changes`, RUNNING about 40 s later). The
revert (851d6f0) went the same way back to `pl+en`. Declared values reach the live app in both directions through
`app.update`.

Step 4: five real PDFs uploaded through the UI, all five consumed (`consumption finished` ×5, no other ERROR lines).
Each was then uploaded a second time, and all five were refused:

```
[WARNING] [paperless.consumer] Consuming duplicate <file>.pdf: 1 existing document(s) share the same content.
[ERROR] [paperless.consumer] Not consuming <file>.pdf: It is a duplicate of <title> (#2)
[INFO] [paperless.tasks] ConsumerPreflightPlugin rejected duplicate: ...
... succeeded in 0.17s: {'duplicate_of': 2, 'duplicate_in_trash': False}
```

So `PAPERLESS_CONSUMER_DELETE_DUPLICATES=true` also applies to uploads through the UI, which the docs describe only for
the consume directory. The log stream is read with `midclt subscribe -n <count> -t <s>
'app.container_log_follow:{...}'`; file names are not reproduced here.

Step 4 continued: `midclt call --job cronjob.run 5` (rc 0) wrote `paperless-export.prom` with documents = 5 and left 12
files (511K, 1000:1000) in `tank/paperless/export`. Both Cloud Sync tasks then ran once: SUCCESS, 12/12 files, 550 KiB;
`cloudsync.list_directory` on each destination lists 12 files, 563,595 bytes, `manifest.json` included. In the
cluster, the user-workload Prometheus returns `truenas_paperless_export_documents` = 5. The alert rule went in as
ba39e3f after `promtool check rules` (SUCCESS, 20 rules) and an `oc diff` that added only the `truenas-paperless`
group; ArgoCD synced at 13:00:12Z and Thanos Ruler reports all three rules `health=ok state=inactive`.

One thing for the review pass: an exported file name starts with `2026-01-11` (the created date, from
`PAPERLESS_FILENAME_FORMAT`) while the original's own name carries `20261101`, which looks like day and month swapped
by the date parser. To check on the document itself before drawing a conclusion.

## 2026-11-06 — Task 3 Step 5: the restore test passes

Procedure and scripts: `tests/paperless-restore/` (5999fd3, fix 1d20d39). Fresh export first (13:14:35Z, documents =
5), then `create-app.sh` built `paperless-restore` on port 30071: catalog version read at run time (1.6.79),
ix_volume storage, run_as 1000:1000, bootstrap account `restore-admin`, and the live export mounted read-only at
`/restore`. The script reads the bootstrap password with a hidden prompt, so it needs a real terminal: run through
Claude Code's `!`, `read` gets end-of-input and `set -e` stops the script before anything is created (it happened
twice; nothing was created).

The importer, from the TrueNAS UI shell of the throwaway's `paperless` container:

```
# document_importer /restore
Found existing user(s), this might indicate a non-empty installation
Checking the manifest
Copy files into paperless...
  Copying files... 5/?
Updating search index...
  Indexing documents... 5/5
```

The bootstrap account only produced that warning; nothing had to be worked around. The import carries the live
`admin` account with its password hash: logging in to :30071 as `admin` with the live password worked, and the
dashboard showed 5 documents, 9,434 characters.

`compare.sh` logs in to both APIs and compares the document count and the set of `original_checksum` values from
`/api/documents/<id>/metadata/`. Its first run got a 401 on the live side, before touching the restore: my bug. The
script hands the password to curl as `user = "<user>:<password>"` on a config read from stdin (to keep it out of
`ps`), and inside a double-quoted curl config value `\` and `"` are escapes, so a password containing either reaches
the server altered. Escaping both (tested under macOS `/bin/bash` 3.2) fixed it:

```
documents: live=5 restore=5
checksums read: live=5 restore=5
checksums only on live: 0, only on restore: 0
PASS: same count, identical original_checksum sets
```

Cleanup 17:42Z: `midclt call --job app.delete paperless-restore '{"remove_ix_volumes": true}'`; the app and its five
`tank/ix-apps/app_mounts/paperless-restore/*` datasets are gone, the live app RUNNING. So the nightly export restores
into a working paperless with the same originals, and since both Cloud Sync legs copy that same folder (12 files,
563,595 bytes on each), the offsite copies are restorable the same way.

## 2026-11-06 — document model amended: issued invoices, `Period`, `Tax/*`

The operator showed the folder tree used so far for the business paperwork: `JDG/<year>/<MM-Month>/` with
`Invoices-Expense`, `Invoices-Income`, `PIT`, `VAT` (returns, JPK, UPO confirmations, the sales/purchase registers),
`ZUS` (DRA) and `Other-Tax`. Two things in it the design had not covered: issued invoices, and filing by the month
a document belongs to rather than its date (an invoice dated 2022-02-04 for January sits under January; a January
VAT return is filed in February).

Decisions: issued invoices go in ("invoices as well"); types become Bill, Invoice (received), Invoice (issued),
Receipt, Tax document; a `Tax` parent tag with `PIT`, `VAT`, `ZUS`, `Other` mirrors the tax folders; a Date custom
field `Period` ("yes") carries the month; `Amount` on an issued invoice is the gross amount in its currency
("gross"). No income table in the totals script, "as invoices in different currencies". The model list is in
`ansible/truenas/README.md` ("Document model") for a rebuild; the export carries it in a restore.

`bin/paperless-costs` now skips documents of type "Invoice (issued)" before any other check, so an issued invoice
is neither counted as a cost nor listed as excluded, even if a category tag slips onto it. The type is found by
name through `/api/document_types/`; if it does not exist the script says so on stderr and skips nothing. Tests
first: two new cases (`test_aggregate_skips_issued_invoices`, `test_type_ids_named`) failed on the missing argument
and helper, then 16/16 passed; a `main()` run against a fake API counted a PLN 245.30 electricity bill and ignored a
EUR 5,000 issued invoice. Household bills (electricity, water, mortgage, insurance) will come in too, as further
`Category` children.

Two more decisions the same evening: cost months come from `Period` when it is set, else the document date ("yes"),
and business and household costs are separable ("yes"), since house bills (electricity, water, mortgage, insurance)
join the business paperwork. The split is a `Scope` parent tag with `JDG` and `Home`, exactly one per expense, the
same shape as `Category` (my call on the names). `bin/paperless-costs` now prints one table per currency and scope,
lists an expense without exactly one scope as excluded, and filters the month range itself: the API cannot filter on
"`Period`, else `created`", so the documents query only asks for documents with an `Amount` and `aggregate()` drops
the ones outside the range without listing them. `next_month()` lost its last caller and went. Tests first: four new
cases (month from `Period` else `created`, a malformed `Period` excluded, range by effective month, scope split and
exclusions) plus the existing ones re-keyed by (currency, scope); 19/19 pass. A `main()` run against a fake API put a
power bill dated 3 November with `Period` October into October under Home, an IDE licence under JDG, and skipped the
issued invoice and the November document.

## 2026-11-06 — Task 4: AI on, suggestions in Polish, `think: false` removed

`truenas_paperless_ai_enabled: true` (0f1121b) after the Mac mini prerequisites: TrueNAS reaches
`http://192.168.1.3:11434/api/tags` and lists `gemma4:26b` and `bge-m3`; the Mac mini has a static lease; the admin UI's
AI fields were reset so the environment is what counts. The playbook run made one change; `app.config` carried the AI
variables and the app came back RUNNING.

"Suggest" on a KSeF invoice: nine suggestions, all Polish (tags, type, correspondents, title). It took about 20 s;
Ollama's log has the request at 22.73 s, 16.75 GiB peak, and speculative-decode stats implying roughly 1,950 generated
tokens for a short JSON answer. The suggested date was the payment due date, while the stored created date had come
out as 2026-01-11 for an invoice issued 2026-11-01: the date parser swapped day and month on that document; the AI's
other date suggestion was right. With Ollama stopped, a sixth document was consumed and searchable and Suggest failed
cleanly (operator: "all good").

`PAPERLESS_AI_LLM_EXTRA_PARAMS={"think": false}` never reached Ollama. `src/paperless_ai/client.py` (v3.4.2) builds
`llama_index.llms.ollama.Ollama(..., additional_kwargs=self.settings.llm_extra_params)`; in that client
`_model_kwargs` merges `additional_kwargs` into `options=`, and the top-level `think` is
`kwargs.pop("think", None) or self.thinking` (read on llama_index main; paperless never sets `thinking`, and a
call-time `think=False` would be lost to `False or None`). The setting is removed with a comment saying why; the
render test now expects seven AI variables. The cost of thinking is latency only.

Task 4 Step 4: `document_llmindex rebuild` in the paperless container (`Rebuilding LLM index`, 5/5 documents). Asked
in the chat, in Polish, how much the November accounting services cost, it answered with the line item (246,00 PLN
gross) and the invoice total (338,25 PLN), and listed the invoice first among three linked sources. Task 4 done; the
nightly index update (`PAPERLESS_LLM_INDEX_TASK_CRON`, 02:10 by default) keeps it current from here.

Confirmed from Ollama's side the same evening: after every paperless request the server logs
`level=WARN source=types.go:1131 msg="invalid option provided" option=think`, i.e. `think` arrived inside `options`, as
the client code says, and Ollama discarded it. The chat question above cost four model calls (23.1 s, 31.0 s, 7.1 s,
33.9 s; peaks 16.0-17.2 GiB). The warning stops once the playbook applies 7dd0c1c.

## 2026-11-06 — thinking costs 4x: a `think: false` proxy on the Mac mini

The operator found the suggestions too slow. The Mac mini's view of the model:

```
$ ollama show gemma4:26b --modelfile | grep -E '^(FROM|RENDERER|PARSER|PARAMETER)'
FROM gemma4:26b
RENDERER gemma4
PARSER gemma4
PARAMETER temperature 1
...
$ ollama show gemma4:26b | sed -n '/Capabilities/,/^$/p'
  Capabilities
    completion
    vision
    tools
    thinking
        levels     false, true
        default    true
```

`ollama show --template` prints only `{{ .Prompt }}`: the prompt is built by Ollama's built-in `gemma4` renderer, not
a template, and thinking is on unless the request's top-level `think` is false. `think` is not a model option (the
`invalid option provided option=think` warning above), so no Modelfile `PARAMETER` can change the default. Measured
on the Mac mini with a suggestion-sized Polish prompt, same model, `stream: false`:

```
think=true  total=20s tokens=1508
think=false total=5s tokens=422
```

Options weighed: a proxy that sets `think: false` on chat and generate requests (keeps gemma4, which the operator chose
for its Polish); a model without thinking (no extra service, quality unknown); a paperless fix upstream (slow). Chosen:
the proxy (operator: "yes build the proxy"). `macmini/ollama-think-proxy/`: a standard-library Python proxy on
`:11435` forwarding to `127.0.0.1:11434`, rewriting only `/api/chat` and `/api/generate` bodies that are JSON objects,
relaying streamed replies chunk by chunk, with a launchd agent and an idempotent `install.sh`. Tests run it against a
fake Ollama: the chat body arrives with `think: false`, an embed body arrives byte-identical, the first streamed line
reaches the client while the fake upstream still holds the rest, and a dead upstream gives 502 (8/8 on Python 3.9.6).
Paperless moves to `http://192.168.1.3:11435` once the proxy answers on the Mini, after the Rook stage-2 window.

## 2026-11-06 — phone-photo PDFs unread: `PAPERLESS_OCR_MODE=redo`

AI switched to the proxy with the playbook run (`ok=79 changed=1`, the paperless `app.update`). Then the operator
noticed bad results on photographed invoices. One of them (`IMG_5815.pdf`, 24.1 MB, `application/pdf`; a phone photo of
an iSpot invoice wrapped in a PDF) had five lines of content: the issue and sale dates, one VAT line and a fragment of
the signature box. No seller, NIP, invoice number or total, all perfectly legible in the image.

(Retracted below: the PDF had no text layer; the cause was Tesseract's global thresholding.) Cause, from paperless 3.4.2's `docs/configuration.md`: `PAPERLESS_OCR_MODE` defaults to `auto`, which runs
`pdftotext` first and skips OCR for the whole document when it finds embedded text. These PDFs carry a partial
invisible text layer from the app that made them, so paperless kept those fragments and never ran Tesseract; Suggest
then works from five lines. About 40 such PDFs are in the pile and the original photos are gone (operator: "i dont
have original"), so re-uploading images is not an option.

Set `PAPERLESS_OCR_MODE=redo`: OCR on every page, replacing existing OCR text; visible text in born-digital PDFs
stays. The cost is Tesseract on every PDF. Existing documents are fixed with Actions → Reprocess, which in 3.4.2
(`bulk_edit.reprocess` → `update_document_content_maybe_archive_file`) rewrites only content, archive file and
thumbnail; title, tags, correspondent and dates stay.

## 2026-11-06 — filing rules settled with the first real documents

Working through the first uploads with the operator settled the rules the README's "Document model" table now records:
the type is decided by source (tax office or ZUS → Tax document; you are the seller → Invoice (issued); your NIP as
the buyer → Invoice (received); a household charge without your NIP → Bill; anything else → Receipt), so filtering
"Invoice (received)" by month is exactly the accountant's pile. One generic correspondent `Urząd Skarbowy` covers UPOs
(issued by the Ministry of Finance system) and tax-office letters, `ZUS` covers UPPs; neither matches on a NIP,
because a UPO carries the taxpayer's own NIP. `Tax/PIT` takes ryczałt (settled on PIT-28). Operator: "yes, count tax
payments in totals": the payment confirmation carries `Amount`, `Category` `taxes` or `zus` and `Scope/JDG`, with the
month the tax is for as `Period`; returns, UPOs and registers never carry an amount. A one-page filing guide with
these rules went to a private claude.ai page for use while sorting.

## 2026-11-06 (late) — the OCR diagnosis above was wrong: unpaper, not the text layer

After the playbook applied `redo` and the photo-PDF was reprocessed, its content was the same five lines. The task
log showed why the earlier reasoning did not hold:

```
[paperless.parsing.tesseract] Text detection: original_has_text=False (text_length=0, mode=redo, produce_archive=True)
[paperless.parsing.tesseract] OCR strategy: full OCR — OCR_MODE=redo
[paperless.parsing.tesseract] Calling OCRmyPDF with args: {… 'redo_ocr': True, 'clean': True, 'rotate_pages': True, …}
[ocrmypdf._exec.tesseract] [tesseract] Too few characters. Skipping this page
[ocrmypdf._pipeline] page is facing ⇧, confidence 0.00 - no change
[ocrmypdf._graft] Parsing 1 pages with HocrParser
```

The PDF had no text layer at all, so `auto` had already run full OCR; the five fragments are what Tesseract read from
a sharp photo. `redo` changed nothing and is reverted (it would only add OCR to every born-digital PDF). Next
hypothesis: `clean: True` runs unpaper on the page image before OCR; unpaper is built for flat black-and-white scans,
and on a photo with a grey background and a shadow it can blank most of the page, which also explains the
orientation check's "too few characters". `PAPERLESS_OCR_CLEAN=none` is the test; OCR mode is back to the default.

## 2026-11-06 (night) — the real cause: global thresholding; Sauvola fixes it

The unpaper guess failed too: with `clean` off the log said `Using text from sidecar file` and the content was the same
five fragments, so Tesseract itself read only those. Two configuration guesses down, the next step was measurement
inside the paperless container instead of another playbook run (operator shell via `sudo docker exec`; output is
counts only, never document text):

```
$ pdfimages -list "$F" | head -3
page   num  type   width height color comp bpc  enc interp  object ID x-ppi y-ppi size ratio
   1     0 image    5712  4284  icc     3   8  image  yes        5  0   518   518 24.1M  34%
$ pdftoppm -r 300 -png -singlefile "$F" t300
$ for m in 0 1 2; do tesseract t300.png - -l pol+eng -c thresholding_method=$m | wc -w; done
method=0 words=48  invoice_no_found=0      # global Otsu, Tesseract's default
method=1 words=118 invoice_no_found=1      # adaptive Otsu
method=2 words=167 invoice_no_found=1      # Sauvola
```

The photo is plenty sharp (24 MP at 518 ppi); the default single threshold for the whole page loses the text under
the photo's lighting gradient, and only the crisp, evenly lit islands survive. Before putting it in code the exact
library call was tried, because a wrong argument would break every OCR job: `tesseract_thresholding='sauvola'`
failed (`Input should be a valid integer … input_value='sauvola'`; OCRmyPDF 17 validates it as an int), and

```
ocrmypdf 17.12.1
words=173 invoice_no_found=1        # ocrmypdf.ocr(..., tesseract_thresholding=2)
```

So `PAPERLESS_OCR_USER_ARGS='{"tesseract_thresholding": 2}'` goes into group_vars; `OCR_CLEAN=none` stays (the
measurement ran without unpaper) and the mode stays `auto`. Existing photo-PDFs are fixed with Reprocess.

Applied the same night (operator playbook run `ok=88 changed=1`, the paperless env update) and verified on the
document that started it: after Reprocess, `IMG_5815`'s content is the whole invoice (operator: "invoice is working
now"). The remaining phone-photo PDFs are reprocessed in a batch, followed by `document_llmindex update` so the AI
index sees their text.

## 2026-11-07 — backups caught up with the pile; photo batch reprocessed

At 00:03Z the operator asked whether the database is backed up and where the documents would be if something broke.
A read on the NAS (`/mnt/tank/monitoring/textfile/paperless-export.prom`, `cloudsync.query`, `zfs list -t snapshot`)
showed the design working but behind the uploads: the live app had 48 originals, while the last export (the manual
one of 2026-11-06 ~13:14Z) and both Cloud Sync copies (12:50/12:51Z) held 5 documents, and only two 6-hourly
snapshots existed. The operator declined a manual run and left it to the night. At 13:25Z the same read showed the
04:15 export (03:15Z) with `truenas_paperless_export_documents 48` (100 files, 39M), the Synology copy SUCCESS at
03:45Z and the Hetzner copy SUCCESS at 06:30Z, and four snapshots. So a document is on the NAS pool only until the
next 04:15 export; that window is the design's, not a fault.

The operator reprocessed the `IMG_` phone-photo batch and ran `document_llmindex update` the same day ("3. done").

## 2026-11-20 — 3.5.1 stuck in Deploying: DisallowedHost on the healthcheck

The app moved to catalog `1.6.85` (paperless-ngx 3.5.1) and sat in **Deploying**: `paperless` container `Starting`,
postgres and redis `Running`. Its log repeated, every 30 s:

```
django.core.exceptions.DisallowedHost: Invalid HTTP_HOST header: '127.0.0.1:30070'. You may need to add '127.0.0.1' to ALLOWED_HOSTS.
```

Cause: paperless-ngx 3.5.0 (#14735, "Fix: fix allowed_hosts default") changed `ALLOWED_HOSTS`. Before, it defaulted to
`*` unless `PAPERLESS_ALLOWED_HOSTS` was set. Now a set `PAPERLESS_URL` also switches off the `*` default, leaving only
the URL's host plus `localhost`. The catalog template's healthcheck is `curl` on `127.0.0.1:<web port>`, so it gets 400,
the container never turns healthy, and TrueNAS never leaves Deploying. The plain fallback `http://192.168.1.25:30070`
breaks the same way. The HTTPS name keeps working because Traefik passes it through as the Host header.

Fix in `group_vars/all.yml`: `PAPERLESS_ALLOWED_HOSTS=paperless.homelab.sudops.pl,192.168.1.25,127.0.0.1,localhost`,
and the version pin moved from `1.6.79` to `1.6.85`. The role's paperless reconcile pushes `additional_envs` on
`app.update`, so a playbook run applies it.

The same day every TrueNAS app was updated from the UI, so I checked the others against our config too. I diffed each
catalog app from our pin to the catalog head (`truenas/apps` `ix-dev/`) and read upstream changes:

| App | Pin → running | What changed | Effect on our config |
|---|---|---|---|
| garage | `1.2.5` (v2.3.0) → `1.2.18` (v2.5.0) | `additional_options` now written by `yq` instead of `dasel`; the ixVolume `dataset_name` default went from `metadata` to `data`; upstream: resync-queue migration, admin API `?details` split, S3 lifecycle endpoints restricted | none: our two string options render the same, storage is `host_path`, the role uses the CLI, and nothing sets lifecycle rules on garage |
| syncthing | `1.3.13` (2.1.5) → `1.3.23` (2.1.7) | image moved to `ghcr.io/syncthing/syncthing`; new optional `discovery_port` (default off) | none |
| traefik | `1.0.38` (v3.7.17) → `1.0.41` (v3.7.19) | image and version only | none |

The playbook run after the UI updates finished `failed=0`, which covered garage's bucket/key reads and its options
reconcile on v2.5.0. The pins in `group_vars` move to the running versions so a fresh create works (trap 5).

## 2026-11-20 — facts moved from CLAUDE.md and the README TODO

The repo-level `CLAUDE.md` and the README TODO list were trimmed on 2026-11-20. These are the facts about this topic that left them, quoted as whole sentences as they stood at commit 94f34f1 so the history stays with the topic.

### From the README TODO

**paperless-ngx on TrueNAS**

- Live since 2026-11-06 at `https://paperless.homelab.sudops.pl` (plain `http://192.168.1.25:30070` stays as a fallback) (paperless 3.4.2, catalog 1.6.79, run_as 1000): datasets, 6-hourly snapshots, the 04:15 export with its `.prom` file, both Cloud Sync legs (Synology, Storage Box), the `TrueNASPaperlessExportStale` alert and `bin/paperless-costs` are in place, and the restore test passed (`tests/paperless-restore/`, 5/5 documents, identical checksums). AI on since 2026-11-06 (Ollama `gemma4:26b` + `bge-m3` on the Mac mini, reached through `macmini/ollama-think-proxy` on `:11435`, which forces `think: false` because paperless 3.4.2 cannot: Polish suggestions in about 5 s instead of 20; document chat answers with sources). Phone-photo PDFs OCR in full since 2026-11-07 with Sauvola thresholding (`PAPERLESS_OCR_USER_ARGS`, 48 → 173 words on the test page).

## 2026-12-30 — catalog 1.7.0 moves the Postgres and Redis settings

`truenas/apps` commit `31d450a48` gives Postgres and Redis their own sections and adds Postgres 19 as a choice and as the default for new installs. Its migration `deps_sections_migration` rewrites an existing app's values:

| before | after |
|---|---|
| `paperless.postgres_image_selector` | `postgres.image_selector` |
| `paperless.db_password` | `postgres.password` |
| `storage.postgres_data` | `postgres.data` |
| `paperless.redis_password` | `redis.password` |

The migration carries the selector over, so this app stays on Postgres 18. Going to 19 is a one-way database upgrade and a separate decision. The Postgres data directory layout (`/var/lib/postgresql/<major>/docker`) is the same in library 2.4.0. Paperless itself goes 3.6.2 → 3.6.3, bug fixes only.

The role read the password from the old place, so against 1.7.0 it would have stopped at its own guard ("live config has no db_password") without touching the app. It now declares the new layout. The update sends the live `postgres` dict merged with the declared one, because `app.update` merges only top-level keys and a bare declared dict would drop the generated password. `redis` holds nothing the role declares, so it is not sent. The guard checks `postgres.password`, so the new role refuses an app older than 1.7.0: update the app from the Apps screen first, then run the playbook.

Checked with the role's paperless tasks run against a stub `midclt`:

| case | result |
|---|---|
| app absent | `app.create` with three 64-character secrets in the new places |
| live config matches | no `app.update` |
| live memory limit differs | `app.update` that keeps the live Postgres password and secret key |
| live config in the old layout | stops at the guard, no `app.update` |

Pins moved to garage 1.3.3, syncthing 1.3.28, paperless 1.7.0 and traefik 1.0.50.

Outcome, same day: the app was updated from the Apps screen, then the playbook with the new role (commit `1603378`) finished `changed=0 failed=0`. The live config therefore has `postgres.password` in the new place and matches what the role declares, Postgres 18 included.
