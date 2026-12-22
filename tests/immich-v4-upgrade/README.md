# Immich v4 upgrade: pre-v4 snapshot drill

`snapshot-drill.yaml` restores the cold pre-v4 snapshot `immich-postgres-prev4-20261222` into a throwaway
one-instance CNPG cluster, `immich-postgres-snapdrill`. It proves that the snapshot the rollback depends on can be
restored. Record: `blog/blog-immich-draft.md`, "v4: restore drills".

The snapshot was taken with `online: false`, so the restore needs no WAL. The drill has no `plugins` and no
`backup` section, so it never writes to R2. It is not ArgoCD-managed; the operator applies and deletes it.

The snapshot had its owner reference removed, so deleting the drill or the live cluster leaves it in place.

## Apply (operator)

```bash
oc apply -f tests/immich-v4-upgrade/snapshot-drill.yaml
oc -n immich get cluster immich-postgres-snapdrill -w
```

## Verify

Run on the drill and on the live primary; the two lines must match exactly:

```bash
for p in immich-postgres-snapdrill-1 immich-postgres-1; do
  oc -n immich exec $p -c postgres -- psql -U postgres -d immich -Atc \
    "select (select count(*) from asset), (select count(*) from \"user\"), pg_size_pretty(pg_database_size('immich')), (select count(*) from smart_search), (select count(*) from face_search)"
done
```

## Teardown (operator)

```bash
oc -n immich delete cluster.postgresql.cnpg.io immich-postgres-snapdrill
oc -n immich get volumesnapshot immich-postgres-prev4-20261222
```

The PVC goes with the Cluster. The VolumeSnapshot must still be listed afterwards.

## Cleanup

Seven days after the v4 cutover the operator deletes the VolumeSnapshot and both `immich-postgres-prev4*` Backup
CRs; this directory goes with them.
