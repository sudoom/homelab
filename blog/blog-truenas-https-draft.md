# TrueNAS apps by name over HTTPS — working notes

The apps on the TrueNAS box (paperless, syncthing, garage and the TrueNAS UI itself) are reached today by IP and port, over plain HTTP, and garage's S3 endpoint is the same. The goal is a name and a valid Let's Encrypt certificate for each: a Traefik reverse proxy on the box terminates TLS with a DNS-01 wildcard, and the home DNS (Technitium, Ansible-managed, outside the cluster) points the names at it. These notes follow the work in order, starting with the DNS names.

## Summary (as of 2026-11-07)

**What was built.** The catalog Traefik app (v3.7.17) on the TrueNAS box terminates TLS on 80/443 with one Let's Encrypt
wildcard (`*.homelab.sudops.pl` plus the SAN `*.s3.homelab.sudops.pl`), ordered and renewed by Traefik itself through
Cloudflare DNS-01 with a token of its own; the certificate and ACME account live in `/mnt/tank/apps/traefik/acme` on the
box, so no copy step exists that could break. Technitium holds the A records. The TrueNAS UI moved to 8080/8443. The
cluster's S3 consumers (Velero BSL, Loki) use `https://s3.homelab.sudops.pl`. A blackbox probe in the cluster
(`homelab-tls-probe`) watches the names and the Synology's :5001 and mails `HomelabTLSCertExpiringSoon`,
`HomelabTLSEndpointDown` and `HomelabTLSProbeAbsent` through the Critical receiver. Everything is in code
(`ansible/technitium`, `ansible/truenas`, the cluster charts). The plain app ports stay open as the fallback.

| Name | Backend |
|---|---|
| `paperless.homelab.sudops.pl` | paperless `192.168.1.25:30070` |
| `syncthing.homelab.sudops.pl` | Syncthing UI `192.168.1.25:8384` |
| `garage.homelab.sudops.pl` | garage web UI `192.168.1.25:30186` |
| `s3.homelab.sudops.pl`, `<bucket>.s3.homelab.sudops.pl` | garage S3 `192.168.1.25:30188` (path and virtual-host style) |
| `truenas.homelab.sudops.pl` | the TrueNAS UI `https://192.168.1.25:8443` (self-signed backend, verification skipped for it only) |
| `traefik.homelab.sudops.pl` | Traefik's dashboard, basic auth |

**Verification.** Staging order first, production in run #2: every name verifies against the system trust store without
`-k`, `loki.s3` proves the `*.s3` SAN. Velero: BSL `Available` on the HTTPS URL, one-off Backup `truenas-https-check`
`Completed` 37/37, no errors. Loki: on `https://s3.homelab.sudops.pl` (virtual-host) since 2026-11-06 23:12Z, all pods
rolled, 0 S3/TLS/flush errors on the three ingesters 30 minutes later, and a Grafana read-back on 2026-11-07 of
09:00-10:00Z, hours after the roll, returned lines (operator). The probe passes on all eight targets and fails, as it must, on Traefik's default certificate and the
TrueNAS self-signed one; the full record is in "Live verification record" at the end.

**Found along the way.**

- An account-owned Cloudflare token (Zone:Read + DNS:Edit on `sudops.pl`) is what Traefik's DNS-01 needed; it is not
  cert-manager's.
- The TrueNAS catalog keeps only the newest version of each app: a pinned `version` breaks the next fresh `app.create`.
- The readonly SA cannot dry-run new objects, so first-time validation of new kinds is by render, `kubeconform` and the
  operator-approved create.
- Argo CD hooks are outside the app diff. The Loki endpoint change reached no pod because the only consumer of it was a
  Sync hook; the fix is a non-hook carrier (LokiStack annotation `sudops.pl/storage-secret-inputs`, a hash of the hook's
  inputs). `logging-stack` is the only chart here with a Sync hook, so no sweep is open.
- The catalog Traefik always mounts `/var/run/docker.sock` and passes `--providers.docker=true`; neither can be turned
  off. Accepted (root-equivalent on the box), neutralised with `providers.docker.exposedbydefault=false`.
- Paperless behind TLS needed `PAPERLESS_URL` on the https name and `PAPERLESS_PROXY_SSL_HEADER`, or login fails with a
  CSRF 403.

### Design record

**Intent.** The operator typed `192.168.1.25:<port>` for every TrueNAS app and wanted names and valid HTTPS instead,
for all of them including garage's S3 endpoint, which the cluster uses. Tool: Traefik ("pick traefik"). DNS: the zone
is Cloudflare for the public side and Technitium inside the LAN; certificates are Let's Encrypt via Cloudflare DNS-01,
as cert-manager already does.

**Goals.** (1) Six names, publicly trusted certificate, no port in the URL. (2) Port 80 redirects to HTTPS. (3) Velero
and Loki use `https://s3.homelab.sudops.pl`, so backups and logs travel encrypted. (4) Certificates renew on the box that
serves them, with no copy step. (5) A probe from where the clients stand alerts before expiry or when a name stops
answering. (6) Everything in code.

**Non-goals.** No internet exposure (names resolve only in the LAN: no port forward, no Cloudflare proxying, no public A
records). No auth layer in the proxy (each app keeps its login). No change to the Synology or the cluster's ingress.
Syncthing's sync port 22000 stays direct. TrueNAS's built-in ACME client (exists in 25.10 with a Cloudflare
authenticator) is not used.

**Anti-goals.** Locking the operator out of the TrueNAS UI (`https://192.168.1.25:8443` must work at every step; the
proxy is never the only way in). Breaking backups or logging (each consumer moves in its own commit, after the name
resolved from pods and the HTTPS path was proven). A certificate that expires while every dashboard is green (the
Synology, 2026-08-26). Proxy config clicked together in a UI (the box is code-only). Reusing cert-manager's Cloudflare
token (one key per consumer, as with the garage keys).

**Decisions and why.**

- *Traefik on the box with its own ACME, not a `truenas-cert-sync` port and not TrueNAS's ACME.* A cert delivered from
  the cluster needs a path that can break silently (the Synology's did for a month), and the cluster cannot cleanly speak
  TrueNAS 25.10's JSON-RPC (REST is removed in 26). TrueNAS's own certificate lives in the middleware, and getting it
  into a container is exactly the delivery step to avoid. Traefik renews and stores in its own `acme` dataset.
- *The part with a consequence is S3.* Velero backups contain Kubernetes Secrets and crossed the LAN in plain HTTP;
  a cert on the TrueNAS UI only stops a browser warning.
- *UI to 8443, not Traefik to other ports.* Traefik should own 80/443 so names have no port; the UI moves, and its
  direct HTTPS port stays the fallback. Port change from `truenas-system` before `truenas-apps`, over SSH so the
  restart does not cut the playbook.
- *One wildcard on the entry point, routers without `tls`.* Every name gets the certificate by SNI. SAN
  `*.s3.homelab.sudops.pl` because Loki addresses buckets virtual-host style (operator's choice); Velero stays path
  style. garage's `s3_api.root_domain` is set to `.s3.homelab.sudops.pl`, which serves both.
- *Only the active resolver is declared.* A defined but unused resolver would keep renewing its stored certificate.
  Staging first, then production.
- *DNS-01 propagation check uses 1.1.1.1/8.8.8.8*, because `homelab.sudops.pl` is authoritative on Technitium inside the
  LAN (the same trap cert-manager works around).
- *Dashboard on, behind basic auth from the vault* (it has no login of its own); the catalog's API port is neither
  published nor exposed, `api_insecure` false.
- *Docker socket accepted* (see above); *read timeout 300 s* because the 60 s default can cut a large Velero upload.
- *Plain ports stay open* (operator decision): the fallback if Traefik breaks. Encryption of the S3 traffic therefore
  rests on the consumers being configured for `https://`, which was verified after each switch.
- *Velero and Loki may depend on the LAN DNS* (operator decision): an outage longer than CoreDNS's cache (about 15 minutes: `cache 900`; the record TTL is 3600 s)
  stalls Loki's flushes (the WAL grows on Ceph) and marks the BSL unavailable until DNS returns.
- *The probe covers the Synology's :5001 too* (the endpoint of the 2026-08-26 expiry) and lands before the consumers
  move; warnings are routed to mail because Alertmanager mails only `critical` and listed names.
- *Everything as a catalog app and Ansible code*, the `config` dataset owned by the SSH user so no `become` is needed
  to write routing files.

## 2026-11-06 — names for the TrueNAS apps in Technitium

**What changed.** Seven records were added to `homelab_records` in `ansible/technitium/group_vars/all.yml`, all in the `homelab.sudops.pl` zone and all `192.168.1.25` (the TrueNAS box): `paperless`, `syncthing`, `garage`, `s3`, `*.s3`, `truenas`, `traefik`. `nas` (Synology, `.2`) and `dns` are unchanged. The wildcard `*.s3` is for S3 virtual-host style bucket names (`loki.s3`, `velero.s3`). It is quoted in YAML because a bare `*` is an alias indicator and would not parse.

**Why the task changed too.** The "Add/update homelab.sudops.pl A records" task only checked HTTP 200. Technitium answers HTTP 200 with `"status": "error"` in the JSON body when it rejects a record, so a bad record would have been reported as converged. The task now has `return_content: true`, a `register`, and `failed_when: _homelab_record_r.status != 200 or (_homelab_record_r.json.status | default('')) != "ok"`, the same shape as the zone-create task (which was fixed for the same reason earlier). `overwrite: "true"` and TTL 3600 are kept, so re-runs stay idempotent.

**Verification (workstation, no vault, nothing run against the DNS hosts).** The playbook itself needs the vault, so the vars were parsed with Ansible and the tasks file syntax-checked through a throwaway play outside the repo (`base-only.yml` runs only the `base` role):

```
ansible -i localhost, -c local localhost -m ansible.builtin.debug -a 'var=homelab_records' -e @ansible/technitium/group_vars/all.yml
  -> nine entries: nas, dns, paperless, syncthing, garage, s3, *.s3, truenas, traefik; "*.s3" is a string
ansible-playbook -i localhost, -c local <scratch>/t1.yml --syntax-check     # import_tasks of the role's tasks/main.yml
  -> playbook: <scratch>/t1.yml   (no errors)
```

Both ansible runs needed `ANSIBLE_LOCAL_TEMP`/`ANSIBLE_HOME` pointed at a writable directory, and the ad-hoc `debug` run needs a local RPC socket, which the Bash sandbox refuses.

**Next.** The operator runs `ansible-playbook -i inventory.yml playbook.yml --ask-vault-pass --limit dns-master`; the slave gets the records by zone transfer. Then `dig +short @192.168.1.12 truenas.homelab.sudops.pl` and the same on `.13` for each name, plus `nas.homelab.sudops.pl` still `192.168.1.2`.

Applied the same evening (operator run of `ansible/technitium/playbook.yml`: `dns-master ok=49 changed=2`,
`dns-slave ok=37 changed=1`, `failed=0`). Both servers answer for every name, the slave by zone transfer:

```
$ for s in 192.168.1.12 192.168.1.13; do for n in truenas paperless syncthing garage s3 traefik loki.s3 velero.s3 nas; do dig +short @$s $n.homelab.sudops.pl A; done; done
192.168.1.25   (× 8 names, both servers; loki.s3 and velero.s3 through the *.s3 wildcard)
192.168.1.2    (nas, unchanged)
```

## 2026-11-06 — the TrueNAS UI moves to 8080/8443

**What and why.** Traefik will own 80/443 on the TrueNAS box, so the web UI has to leave them. `ansible/truenas/group_vars/all.yml` gets `truenas_ui_ports: {http: 8080, https: 8443}`; the `truenas-system` role reads `system.general.config` (now `no_log: true`, the object can carry the UI certificate's key), derives a fact with only `ui_port`, `ui_httpsport`, `ui_httpsredirect`, and when the live ports differ from the target it calls `system.general.update` with just the two port fields, then `system.general.ui_restart`, then `wait_for` 8443 started and 443 stopped (60 s each; the restart is asynchronous, and Traefik binds 443 later in the same run). The playbook connects over SSH, so restarting the UI does not cut its own connection. The Homepage links change in the same step, because `https://192.168.1.25` stops being the UI at run #1.

**Method facts** (`midclt call core.get_methods`, TrueNAS 25.10.7, read by the controller the same day):

```
system.general.update      job=False   -> plain midclt call (trap 1 checked, no --job)
system.general.ui_restart  job=False, optional `delay` argument
port.in_use                not present on this release
app.used_ports             job=False
```

Without `port.in_use`, the pre-check asserts that 8080 and 8443 are in neither the `app.used_ports` result nor the live UI ports (the UI's own current ports are excluded when they already equal the targets), and fails with the sorted list.

**Verification (workstation, nothing run against the box).**

```
cd ansible/truenas && ansible-playbook -i inventory.yml playbook.yml --syntax-check
  -> playbook: playbook.yml
```

The new Jinja was run in a throwaway local play with a fake config (`ui_port 80`, `ui_httpsport 443`, an extra certificate field): the derived fact held exactly `ui_httpsport 443, ui_httpsredirect false, ui_port 80`, and `_taken` came out as the app ports plus 80 and 443. Homepage chart: `helm lint` clean, `helm template` renders the four links below in the `homepage` ConfigMap, kubeconform `-strict` with the datree CRD catalog: 9 resources, 8 valid, 1 skipped (the SealedSecret has no schema), 0 invalid.

```
TrueNAS:   https://192.168.1.25            -> https://truenas.homelab.sudops.pl
Syncthing: http://192.168.1.25:8384        -> https://syncthing.homelab.sudops.pl
new:       Paperless https://paperless.homelab.sudops.pl, Garage https://garage.homelab.sudops.pl
```

**Next.** Playbook run #1 (after Task 4): `https://192.168.1.25:8443` (self-signed warning) and `http://192.168.1.25:8080` open; `midclt call system.general.config | jq '{ui_port, ui_httpsport}'` reads 8080 and 8443. The Homepage links are pushed right after, with the staging-certificate warning accepted until the production cert lands.

## 2026-11-06 — the Traefik app (staging certificate)

**What changed.** `ansible/truenas` now declares the community-train catalog app `traefik` (catalog 1.0.38, Traefik v3.7.17) and the file it routes from. Three datasets in `truenas_datasets`: `apps/traefik`, `apps/traefik/config` (owner 950, `truenas_admin`, so Ansible writes the routing file without `become`, the `monitoring/bin` precedent) and `apps/traefik/acme` (owner 568, the uid Traefik runs as). In `group_vars/all.yml`: `truenas_traefik` (the inputs), top-level `truenas_traefik_acme_resolver: lestaging`, and three computed variables the role sends as they are: `truenas_traefik_additional_args`, `truenas_traefik_app_values` (everything except the token) and `truenas_traefik_dashboard_enabled` (a boolean from the vault line). The role section in `truenas-apps` comes after paperless: assert the resolver is `lestaging` or `le`, write `/mnt/tank/apps/traefik/config/homelab.yml` from `templates/traefik-homelab.yml.j2` (0644, `no_log`), create the app only when the vault holds the Cloudflare token, otherwise warn on every run; on an existing app, compare a signature against `app.config` and send `app.update` with the whole declared values on drift. Two new vault variables in `vars/vault.yml.example`: `truenas_traefik_cf_dns_api_token` (a new Cloudflare token, Zone:Read + DNS:Edit on `sudops.pl`) and `truenas_traefik_dashboard_users` (one `htpasswd -nbB admin '<password>'` line).

**The args Traefik gets** (flag without `--`, all lowercase), as the render test prints them for the staging resolver:

```
log.level=INFO
providers.docker.exposedbydefault=false
entrypoints.web.http.redirections.entrypoint.to=websecure
entrypoints.web.http.redirections.entrypoint.scheme=https
entrypoints.websecure.http.tls=true
entrypoints.websecure.http.tls.certresolver=lestaging
entrypoints.websecure.http.tls.domains[0].main=*.homelab.sudops.pl
entrypoints.websecure.http.tls.domains[0].sans=*.s3.homelab.sudops.pl
entrypoints.websecure.transport.respondingtimeouts.readtimeout=300s
certificatesresolvers.lestaging.acme.email=<the ClusterIssuer's address>
certificatesresolvers.lestaging.acme.dnschallenge.provider=cloudflare
certificatesresolvers.lestaging.acme.dnschallenge.resolvers=1.1.1.1:53,8.8.8.8:53
certificatesresolvers.lestaging.acme.caserver=https://acme-staging-v02.api.letsencrypt.org/directory
```

Only the active resolver is declared. With `le` the last line goes and the other three name `le`. A resolver left defined but unused would keep renewing its stored certificate.

**The routing file** has one router and one service per name on `websecure`, no `tls` key on any router (the entry point's `http.tls` gives each one the wildcard by SNI), `passHostHeader` at its default, and one serversTransport, `truenas-selfsigned` with `insecureSkipVerify: true`, used only by the `truenas` service (`https://192.168.1.25:8443`). The `s3` rule is `Host(`s3.homelab.sudops.pl`) || HostRegexp(`^[a-z0-9-]+\.s3\.homelab\.sudops\.pl$`)`, a single-quoted YAML scalar so the backslashes stay literal. The `dashboard` router (`api@internal`, middleware `dashboard-auth` with the vault's htpasswd line) is rendered only when that vault variable is set and is not `CHANGEME`.

**What I checked against the catalog sources** (local copies of `traefik` 1.0.38 and ix library 2.3.18, fetched the same day):

- `templates/docker-compose.yaml` line 9, `c1.add_docker_socket()`, and library `container.py` lines 295-297 (it adds group 999 and mounts `/var/run/docker.sock`); `app.yaml` lines 9-11 list the socket under `host_mounts`. Line 19 hard-codes `--providers.docker=true`. Neither can be switched off through values, so the socket is an accepted cost and `providers.docker.exposedbydefault=false` keeps container labels from creating routes.
- Line 56: each flag is `lstrip("-")|lower`, so flags go in lowercase: both sides of the signature keep the sent spelling, so nothing would drift, but git then matches what Traefik actually receives. Line 58: `=` in a flag fails the render. Line 59: the flag must not be in `consts.reserved_flags` (`ix_values.yaml` lines 17-27: `ping`, `ping.entrypoint`, `entrypoints.ping.address`, `providers.docker`, `providers.file.watch`, `providers.file.directory`, `api.basepath`, `api.insecure`, `api.dashboard`, `entrypoints.traefik.address`).
- Lines 62-73 and 100-102: any `certificatesresolvers.<r>.*` flag registers `<r>`, `.acme.storage` fails, and the template appends `--certificatesresolvers.<r>.acme.storage=/acme/<r>-acme.json` (`consts.acme_base_path: /acme`, `acme_file_suffix: acme.json`, `ix_values.yaml` lines 13-14).
- Lines 76-94: an `entrypoints.<name>.*` flag must name an entry point from the network section (or `ping`/`traefik`), `.address` fails, and http3 flags need the entry point's http3 option. Line 43 sets `--entrypoints.<name>.address=:<port>/<protocol>`, line 45 publishes the port.
- Line 96: `--flag=value`, or `--flag` alone when the value is empty, so `entrypoints.websecure.http.tls` carries the value `true`.
- Line 106 `c1.add_port(values.network.api_port)` and line 124 `tpl.portals.add(...)`: `container.py` lines 258-261 return without a port when `bind_mode` is `""`, and `portals.py` lines 20-22 skip anything not `published`. The API entry point still listens inside the container on 30384 (line 28), unreachable from outside.
- Lines 109-112: `config` at `/file-configs` (`consts.config_dir_path`) and `acme` at `/acme`, each passed to the permissions container; `deps_perms.py` lines 55-61 return `None` for a `host_path` without `auto_permissions`, so the dataset owners above are what the container sees.
- `container.py` line 268: an empty `host_ips` becomes `["0.0.0.0", "::"]`, both families on 80 and 443.
- `questions.yaml`: `api_insecure` defaults to true (lines 31-39) and is sent as false; `additional_args` items are `flag`/`value` strings (46-68), `additional_envs` `name`/`value` (69-88); `run_as` minimum 568 (95-110); `api_port.bind_mode` enum includes `""` (123-141), `port_number` default 30384 (142-149); entry point fields `entrypoint_name`, `bind_mode`, `port_number`, `protocol`, `http3`, `host_ips` (165-245); `storage.config` and `storage.acme` are `host_path` or `ix_volume` (348-503); `resources.limits.cpus`/`memory` (696-720).

Traefik's v3.7 option reference (doc.traefik.io, configuration options) lists every flag above; `entrypoints.<name>.transport.respondingtimeouts.readtimeout` defaults to 60 there, which is why it is set to 300s, and `providers.docker.exposedbydefault` defaults to true.

**Test first.** `ansible/truenas/tests/traefik-render.yml` loads `group_vars/all.yml`, renders the role's template with `lookup('ansible.builtin.template')`, parses the role's task list with `from_yaml`, and asserts the flags against the reserved list, the resolver switch, the ports, the routers and backends, and `no_log` on every task that references the token, the htpasswd variable, the routing template, the values fact, the traefik `app.config` read or the job records (their arguments carry the payload). Before any implementation:

```
$ ansible-playbook -i localhost, -c local tests/traefik-render.yml -e truenas_traefik_cf_dns_api_token=dummy -e "truenas_traefik_dashboard_users='admin:\$2y\$05\$dummy'"
fatal: [localhost]: FAILED! => {"changed": false, "msg": "Task failed: Finalization of task args for 'ansible.builtin.set_fact' failed: Error while resolving value for '_args': 'truenas_traefik_additional_args' is undefined"}
localhost : ok=0 changed=0 unreachable=0 failed=1
```

After:

```
default (lestaging, dashboard users)   ok=21 changed=0 failed=0
-e truenas_traefik_acme_resolver=le    ok=21 changed=0 failed=0   (certresolver=le, three certificatesresolvers.le.* flags, no caserver)
without the dashboard users            ok=21 changed=0 failed=0   (routers: paperless, syncthing, garage, s3, truenas)
dashboard users = CHANGEME             ok=21 changed=0 failed=0   (dashboard false)
tests/paperless-render.yml             ok=8  changed=0 failed=0   (also with -e truenas_paperless_ai_enabled=true)
ansible-playbook -i inventory.yml playbook.yml --syntax-check   -> playbook: playbook.yml
```

To see that the assertions can fail, I ran the test against twelve broken copies of the files in a scratch directory. Each one failed, at the assertion meant for it: `no_log` dropped from the `app.config` read or from a job-record read, read timeout 60s, the s3 router without `HostRegexp`, a router with `tls: {}`, the reserved flag `api.insecure`, `exposedbydefault` dropped, the API port published, the token inside the group_vars values, the syncthing route on the sync port, the `truenas` backend without its transport, and the staging CA kept with `le`.

**The role logic, against a fake `midclt`.** I extracted the Traefik section into a scratch play with a shell `midclt` that logs its arguments and answers `app.config` from a file. With `-v` the token and htpasswd strings (marker values) appeared 0 times in any output, and 0 times with `-vvv --diff` on a changed routing file.

```
absent, token + users          -> app.create sent; payload: envs [CF_DNS_API_TOKEN], api_port {bind_mode: '', port_number: 30384, host_ips: []},
                                  entry points web 80 / websecure 443 published tcp, run_as 568:568, limits 1 CPU / 512 MB, 13 args
present, live == declared      -> app.config read, no update, changed=0   (live had extra schema keys and no api_port.host_ips)
present, live args reordered   -> no update
present, live readtimeout 60s  -> app.update with TZ, network, resources, run_as, storage, traefik
present, live has another token, or live cpus 2 -> app.update
present, declared le           -> app.update
present, no token              -> "traefik NOT UPDATED: the Cloudflare DNS token is missing ...", no midclt call
absent, token CHANGEME         -> "traefik NOT CREATED: ...", routing file still written, no dashboard router
create fails / update fails    -> "traefik app.create failed: [EINVAL] boom" / "traefik app.update failed: [EINVAL] boom" (from core.get_jobs)
resolver typo (lestagin)       -> assert fails before anything else runs
```

**Not done here.** I did not run `check.yml` or `playbook.yml`: both connect to the box, and the playbook needs the operator's vault. The catalog version is the `app.yaml` of the local copy (1.0.38), not a fresh `catalog.get_app_details` read, so it has to be checked again just before run #1.

**Next.** Task 4 (garage `root_domain` for virtual-host buckets), then playbook run #1: the UI ports, the three datasets, the routing file, the traefik create with the staging resolver, and the garage update in one run.

## 2026-11-06 — garage answers virtual-host S3 requests

Loki talks to garage in virtual-host style (`<bucket>.s3.homelab.sudops.pl`), Velero in path style. garage serves virtual-host style only when `s3_api.root_domain` is set, and then serves both. The catalog garage app takes arbitrary garage.toml keys through `additional_options` (`{type, path, value}`, path matching `^\..+$`), which its config container writes into garage.toml on every start. The create task sent none, so the live config carries the catalog default `{string, .s3_web.root_domain, ""}`.

Declared (`truenas_garage.additional_options` in `group_vars/all.yml`): that default plus `{string, .s3_api.root_domain, ".s3.homelab.sudops.pl"}` (leading dot, as garage's reference manual shows). `s3.homelab.sudops.pl` itself does not end in `.s3.homelab.sudops.pl`, so it stays path style, as does `192.168.1.25:30188` (Host does not match).

Role: new task "Reconcile the garage s3 root domain" after the port-binding reconcile. It compares the live `garage.additional_options` and the declared list as sorted `path=value` pairs and, on drift, calls `app.update` with the whole live `garage` dict combined with the declared list: `app.update` replaces a sent top-level key whole, and the live dict carries `admin_token`, `rpc_secret` and `web_ui_password`, which must survive. All tasks that read or send the config are `no_log`; a failure reason comes from `core.get_jobs`. The update restarts garage, so Velero and Loki see seconds of S3 errors and retry.

Test first, `tests/garage-render.yml` (declared list, `no_log` on every garage config task, the reconcile exists):

```
ansible-playbook -i localhost, -c local tests/garage-render.yml
  -> fatal: object of type 'dict' has no attribute 'additional_options'      (before)
  -> All assertions passed, ok=5 failed=0                                    (after)
ansible-playbook -i inventory.yml playbook.yml --syntax-check   -> playbook: playbook.yml
```

The drift expression, run against a fake live dict holding only the default: have `[.s3_web.root_domain=]`, want `[.s3_api.root_domain=.s3.homelab.sudops.pl, .s3_web.root_domain=]`, differs. Not run against the box; that is playbook run #1.

## 2026-11-06 — production certificate and paperless on its name

Run #1 proved the staging order, so the committed resolver moves to `le` (`truenas_traefik_acme_resolver` in `group_vars/all.yml`). The staging account and `lestaging-acme.json` stay on disk, unused.

Observed after run #1: logging in to paperless through `https://paperless.homelab.sudops.pl` failed with `403 CSRF verification failed`. `PAPERLESS_URL` was still `http://192.168.1.25:30070`, and Django sees plain HTTP from Traefik, so the Origin (`https://…`) never matched. Fix: `PAPERLESS_URL=https://paperless.homelab.sudops.pl` plus the new env `PAPERLESS_PROXY_SSL_HEADER='["HTTP_X_FORWARDED_PROTO", "https"]'` (a YAML string, single-quoted). The plain `http://192.168.1.25:30070` keeps working: Django's same-origin check passes when the Origin matches the request host. `bin/paperless-costs` `DEFAULT_URL` now points at the name (`bin/test_paperless_costs.py` does not assert the URL).

`tests/traefik-render.yml` now asserts the committed default (read from the group_vars file, so a `-e` override cannot mask it) is `le`; the staging run still checks the `caserver` flag.

```
ansible-playbook -i localhost, -c local tests/traefik-render.yml -e …dummy…                                  -> ok=21 failed=0
ansible-playbook -i localhost, -c local tests/traefik-render.yml -e …dummy… -e truenas_traefik_acme_resolver=lestaging -> ok=21 failed=0
ansible-playbook -i localhost, -c local tests/paperless-render.yml                                           -> ok=8 failed=0
ansible-playbook -i inventory.yml playbook.yml --syntax-check                                                -> playbook: playbook.yml
python3 -m unittest bin/test_paperless_costs.py                                                              -> Ran 19 tests, OK
```

Not run against the box; that is playbook run #2 (traefik args, paperless envs).

### Run #2 applied and verified (2026-11-06 22:15Z)

Operator run: `ok=89 changed=2 failed=0` (traefik app update to resolver `le`, paperless envs). Traefik's log (the timestamps below are CET, +0100; 23:15 CET is 22:15Z):

```
23:15:11 INF Testing certificate renew... acmeCA=https://acme-v02.api.letsencrypt.org/directory providerName=le.acme
23:15:13 INF Register... providerName=le.acme
23:15:13 INF Obtaining bundled SAN certificate.
23:15:32 INF Validations succeeded; requesting certificates.
23:15:35 INF Server responded with a certificate.
```

The store is saved: `le-acme.json` 16,084 bytes, uid 568, mode `0600`, written 23:15:35.13 CET (22:15:35Z) (a listing taken a few
seconds earlier caught the 3,431-byte account-only file between registration and issuance). Every name verifies
against the system trust store, no `-k`:

```
$ for n in paperless syncthing garage truenas s3 loki.s3 traefik; do printf '%-10s ' $n; curl -s -o /dev/null -w '%{http_code} %{ssl_verify_result}\n' https://$n.homelab.sudops.pl/; done
paperless  302 0
syncthing  200 0
garage     200 0
truenas    302 0
s3         403 0
loki.s3    403 0
traefik    401 0
```

`loki.s3` verifying proves the `*.s3.homelab.sudops.pl` SAN; 403 on both S3 names is garage refusing an anonymous
request, by path and by bucket host.

## 2026-11-06 — the in-cluster probe

Names that verify from the workstation say nothing about what a pod sees, and a Let's Encrypt wildcard that
silently fails to renew repeats the Synology's 2026-08-26 expiry. So a prometheus blackbox_exporter
(`components/cluster-config/homelab-tls-probe/`, image `quay.io/prometheus/blackbox-exporter:v0.29.1`) probes
all eight names from inside the cluster: seven Traefik names (`loki.s3` stands for the `*.s3` SAN) and the
Synology at `nas.homelab.sudops.pl:5001`. One module, `https_answers`: HTTP prober, 20 s, IPv4, `fail_if_not_ssl`,
200/401/403 count as answering (garage and Traefik refuse anonymous requests), redirects followed, TLS
verification on, never `insecure_skip_verify`, so a Traefik default certificate fails the probe.

The ServiceMonitor has one endpoint per target (`/probe`, `module` and `target` params, `__param_target` →
`instance`, every 2 m, 30 s timeout), generated from `values.yaml`. Three `warning` rules:
`HomelabTLSCertExpiringSoon` (`probe_ssl_earliest_cert_expiry - time() < 14 * 86400`, 1 h),
`HomelabTLSEndpointDown` (`probe_success == 0`, 15 m), `HomelabTLSProbeAbsent`
(`absent(probe_success{namespace="homelab-tls-probe"})`, 30 m). Warnings are not mailed, so
`monitoring-config` gets a route `alertname =~ HomelabTLS.*` → `Critical`.

Validation (no cluster commands):

```
$ helm lint components/cluster-config/homelab-tls-probe
1 chart(s) linted, 0 chart(s) failed
$ helm lint components/cluster-config/monitoring-config
1 chart(s) linted, 0 chart(s) failed
$ kubeconform -strict -ignore-missing-schemas -schema-location default -schema-location '<datreeio CRDs-catalog>' -summary
probe chart:       7 resources found - Valid: 7, Invalid: 0, Errors: 0, Skipped: 0
monitoring-config: 6 resources found - Valid: 5, Invalid: 0, Errors: 0, Skipped: 1
$ helm template root-app bootstrap/root-app/ -f bootstrap/root-app/values.yaml   # new Application homelab-tls-probe, wave 5
```

kubeconform needed the sandbox off (TLS to raw.githubusercontent.com failed under it). The live checks (DNS from
pods, eight probes, negative controls) follow after the push.

## 2026-11-06 — Velero to garage over HTTPS by name

The OADP BackupStorageLocation `truenas-garage` moves from `http://192.168.1.25:30188` to
`https://s3.homelab.sudops.pl` (`components/cluster-config/oadp/values.yaml`, `garageBsl.s3Url`). Why: Velero
backups contain Kubernetes Secrets, and they crossed the LAN in plain HTTP. The name resolves through Technitium to
the same frontnet address; Velero now depends on the LAN DNS (operator accepted this), and the plain port stays open
as a fallback. `s3ForcePathStyle: "true"` is unchanged and the Schedule `daily` stays paused.

Validation (no cluster commands):

```
$ helm lint components/cluster-config/oadp
1 chart(s) linted, 0 chart(s) failed
$ helm template oadp components/cluster-config/oadp -n openshift-adp -f components/cluster-config/oadp/values.yaml   # before and after, diffed
35c35
<           s3Url: http://192.168.1.25:30188
---
>           s3Url: https://s3.homelab.sudops.pl
$ (helm template ...; cat tests/truenas-https/backup-check.yaml) | kubeconform -strict -ignore-missing-schemas -schema-location default -schema-location '<datreeio CRDs-catalog>' -summary
Summary: 5 resources found parsing stdin - Valid: 4, Invalid: 0, Errors: 0, Skipped: 1
```

The only rendered change is the DPA's `s3Url`. A one-off Backup `truenas-https-check`
(`tests/truenas-https/backup-check.yaml`, object in `openshift-adp`, backing up the `homelab-tls-probe` namespace,
TTL 24 h) proves a real upload after the push.

### Velero over HTTPS, verified (2026-11-06 22:38-22:39Z)

Pushed 22:36:43Z. The BSL spec read `https://s3.homelab.sudops.pl` at 22:38:31Z, phase `Available` with
`lastValidationTime: 2026-11-06T22:38:19Z`, and at 22:38:21Z Velero re-prepared its kopia repositories on
`truenas-garage` through the new URL (`Repo has already been initialized`, no TLS error). The `daily` Schedule stayed
paused. One-off check Backup (operator-approved `oc create -f tests/truenas-https/backup-check.yaml`):

```
$ oc -n openshift-adp get backups.velero.io truenas-https-check -o jsonpath='phase=… items=… errors=… warnings=…'
phase=Completed items=37/37 errors= warnings= start=2026-11-06T22:39:09Z done=2026-11-06T22:39:14Z expires=2026-11-07T22:39:09Z
```

`oc get backup` alone resolves to CNPG's `backups.postgresql.cnpg.io` on this cluster; the Velero kind needs its full
name.

Residual risk: the check backup was metadata only (37 items, no volume data), so no kopia volume upload has crossed
Traefik yet. The 300 s read timeout is covered only by the render test until the first real data backup (the daily
Schedule stays paused).

## 2026-11-06 — Loki to garage over HTTPS by name

Loki's chunks and index crossed the LAN to garage in plain HTTP (`http://192.168.1.25:30188`). `garage.endpoint` in
`components/cluster-config/logging-stack/values.yaml` is now `https://s3.homelab.sudops.pl`. The pre-sync
`loki-secret-translator` Job writes it into Secret `loki-storage`; the Loki operator re-renders `logging-loki-config`
and rolls the Loki pods. Loki addresses the bucket virtual-host style (`loki.s3.homelab.sudops.pl`; the generated
config has no `forcepathstyle`), which the `*.s3` record, the certificate SAN and garage's `s3_api.root_domain` cover.
Consequence accepted by the operator: Loki now depends on the LAN DNS. An outage longer than CoreDNS's cache (about 15 minutes:
`cache 900` in openshift-dns/dns-default; the record TTL is 3600 s) stalls the ingesters' flushes and the WAL on Ceph grows until DNS returns. The plain port stays open as
the fallback (revert the value).

```
$ helm lint components/cluster-config/logging-stack
1 chart(s) linted, 0 chart(s) failed
$ helm template ls components/cluster-config/logging-stack -n openshift-logging -f .../values.yaml   # before and after, diffed
156c156
<               value: http://192.168.1.25:30188
---
>               value: https://s3.homelab.sudops.pl
$ helm template ... | kubeconform -strict -ignore-missing-schemas -schema-location default -schema-location '<datreeio CRDs-catalog>' -summary
Summary: 12 resources found parsing stdin - Valid: 10, Invalid: 0, Errors: 0, Skipped: 2
```

The only rendered change is the secret-translator Job's `ENDPOINT` value. (kubeconform needed the sandbox off for the
schema download: TLS verification failed inside it.)

### The first push did not reach Loki (2026-11-07 fix)

Commit 39afe05 was pushed, and 15 minutes later `logging-loki-config` still had `endpoint: 192.168.1.25:30188` and
`insecure: true`, with no Loki pod restarted. The Argo CD app `logging-stack` was Synced/Healthy at the new revision,
but its last sync operation had finished on 2026-10-21, and Secret `loki-storage` was last written 2026-09-07. Cause:
`secret-translator-job.yaml` is an Argo CD Sync hook. Hooks are not part of the app's diff, so a change that only
touches the hook's inputs never makes the app OutOfSync, auto-sync never runs and the hook never rewrites the Secret.
Fix: a non-hook carrier, the LokiStack annotation `sudops.pl/storage-secret-inputs`, a 16-char sha256 over
endpoint, bucket, region, credentialsSecret and destinationSecretName joined with `|`. (2026-11-07 final review: replaced by a hash of the whole rendered Job, so a script, image or env change also syncs; same annotation name.) Render diff against 39afe05:

```
+    sudops.pl/storage-secret-inputs: "1640263e1e5d2991"      (LokiStack metadata.annotations, plus its comment)
+    # Hooks are outside the app diff: ...                      (comment lines only, in the Job's annotations)
```

`helm lint`: 0 failed. kubeconform: 12 resources, 10 valid, 0 invalid, 0 errors, 2 skipped. The Job's rendered
fields are unchanged. The stale values.yaml sentence about the Velero BSL address is now past tense.

## Live verification record (2026-11-06 / 07)

The per-step evidence, collected while the plan ran. Times are UTC unless marked CET.

### Run #1: UI move, Traefik with the staging resolver, garage root_domain (22:05Z)

Operator `playbook.yml` run: `ok=96 changed=8 failed=0`, convergence assert passed. Read back from the box
(`midclt`, selected fields only):

```
ui: {'ui_port': 8080, 'ui_httpsport': 8443, 'ui_httpsredirect': False}
traefik 1.0.38 RUNNING  80 and 443 on 0.0.0.0 and ::
garage 1.2.17 RUNNING; paperless 1.6.79 RUNNING
/mnt/tank/apps/traefik/acme/:   -rw------- 1 568 568 16350 lestaging-acme.json
/mnt/tank/apps/traefik/config/: -rw-r--r-- 1 950 950  2026 homelab.yml
```

Traefik's log (CET): `23:05:59 Register... providerName=lestaging.acme`, `23:06:21 Validations succeeded`,
`23:06:24 Server responded with a certificate`: an account-owned Cloudflare token works with lego. No error lines,
no "Unable to save"; the only warnings are Traefik v3.7's informational notes on encoded path characters and alias
headers. From the workstation: `curl -sI http://paperless.homelab.sudops.pl` → `Location: https://paperless.homelab.sudops.pl/`;
with `-k`, every name answered (paperless 302, syncthing 200, garage 200, truenas 302, s3 403, loki.s3 403, traefik
401), and `loki.s3` showed `subject: CN=*.homelab.sudops.pl`, `issuer: … (STAGING) Dastardly Durum YR1`. Logging in to
paperless through its name failed with `403 CSRF verification failed`, which Task 5 fixed (PAPERLESS_URL still the IP).

### Logins after run #2 (operator)

- paperless: `https://paperless.homelab.sudops.pl` and the plain fallback `http://192.168.1.25:30070` both log in.
- garage web UI: login works (password read by the operator on the box; it never leaves it).
- TrueNAS UI: `https://192.168.1.25:8443` (direct fallback) and `https://truenas.homelab.sudops.pl` (through Traefik,
  websocket dashboard loads) both log in. That closes the design's first anti-goal (no lockout).

### Run #3 converges

The paperless OCR change ran the playbook again (`ok=88 changed=1`, the paperless env only): Traefik's signature,
garage's options, the UI move and the routing file all converged on an unchanged box.

### The probe, live (22:25-22:27Z)

`homelab-tls-probe` Synced/Healthy at 22:25:54Z, pod Running under `restricted-v2`, 0 restarts (blackbox needs no
writable directory). Read through the API server proxy with the readonly account:

```
$ oc get --raw '/api/v1/namespaces/homelab-tls-probe/services/http:homelab-tls-probe:9115/proxy/probe?module=https_answers&target=https://s3.homelab.sudops.pl/&debug=true'
probe_ssl_earliest_cert_expiry 1.801775822e+09
probe_success 1
```

That is the DNS gate: a pod resolves `homelab.sudops.pl` through the node resolvers (the MikroTik hands the nodes
the two Technitium servers) and verifies the certificate, so no CoreDNS forward zone was needed. All targets:

```
https://paperless.homelab.sudops.pl/   success=1 http=200 cert_days=89
https://syncthing.homelab.sudops.pl/   success=1 http=200 cert_days=89
https://garage.homelab.sudops.pl/      success=1 http=200 cert_days=89
https://s3.homelab.sudops.pl/          success=1 http=403 cert_days=89
https://loki.s3.homelab.sudops.pl/     success=1 http=403 cert_days=89
https://truenas.homelab.sudops.pl/     success=1 http=200 cert_days=89
https://traefik.homelab.sudops.pl/     success=1 http=401 cert_days=89
https://nas.homelab.sudops.pl:5001/    success=1 http=200 cert_days=43
https://192.168.1.25/                  success=0   (Traefik's default certificate: "tls: failed to verify certificate")
https://192.168.1.25:8443/             success=0   (TrueNAS self-signed)
```

The two negative controls are the point: a failed ACME order, where Traefik falls back to its own certificate, trips
the probe instead of passing. Thanos Ruler (operator exec, `thanos-ruler-user-workload-0`, `/api/v1/rules`):
`HomelabTLSCertExpiringSoon ok inactive`, `HomelabTLSEndpointDown ok inactive`, `HomelabTLSProbeAbsent ok inactive`.

### Loki, the second push (23:06-23:15Z)

Before the push, `oc diff -n openshift-logging` (operator kubeconfig) on the re-rendered chart showed the hook Job
`loki-secret-translator` with `ENDPOINT: https://s3.homelab.sudops.pl` and, after the carrier fix, the LokiStack gaining
`sudops.pl/storage-secret-inputs: 1640263e1e5d2991`. Pushed 23:06:37Z; then:

```
logging-stack: sync op Succeeded, finished 23:12:25Z, revision aa56d4b
Secret loki-storage written 23:12:19Z (metadata only read)
logging-loki-config:  endpoint: s3.homelab.sudops.pl        (no insecure, no forcepathstyle: virtual-host)
pods: distributors, queriers, query-frontends, compactor restarted 23:12; ingester-2 23:12:52, ingester-1 23:14:12,
      ingester-0 23:15:30; index-gateway, ingester and compactor StatefulSets fully rolled (current == update revision)
ingester logs, first 15 minutes: 0 lines matching error.*(s3|putobject|flush|x509|no such host|tls)
```
```
check at 23:46:08Z (30 min after the last ingester restart)
pod/logging-loki-ingester-0 errors_30m=0
pod/logging-loki-ingester-1 errors_30m=0
pod/logging-loki-ingester-2 errors_30m=0
all Loki pods Ready, 0 restarts (including after f5ccb63's carrier-hash change, which synced once and rolled nothing:
the hook rewrote the Secret with identical content)
```

Left: a Grafana read-back of logs older than the ingesters' in-memory window (about 3 h after the roll), which proves
chunks written through `loki.s3.homelab.sudops.pl` read back.

2026-11-07: the operator ran that read-back in Grafana (Loki datasource, 10:00-11:00 local = 09:00-10:00Z, about 10 h
after the roll, so served from chunks in garage) and it returned lines ("Loki ok"). An earlier screenshot of the
audit dashboard over the last 30 minutes did not count: that range is still served from the ingesters' memory.
Every check of the plan has passed.

## 2026-12-22 — `garage.homelab.sudops.pl` moves to garage's built-in UI

Garage catalog 1.3.1 (v2.6.0) removed the third-party web UI container on port 30186. The `garage` route now points at the admin port, `http://192.168.1.25:30190`, where garage serves its own web admin (`/` redirects to `/ui/`; login with an admin token). Commit `fe4aa69`; the playbook run that wrote the new routing file reported `changed=2`. The blackbox probe for `https://garage.homelab.sudops.pl/` returned 200 after one redirect at 10:46:46Z. The plain-HTTP fallbacks are now `:30070`, `:8384`, `:30188` and `:30190`. Upgrade record: `blog/blog-truenas-migration-draft.md`, 2026-12-22.
