# Development DB Service Installation

This page documents the dedicated AtlantisCore WotLK database service for a **development** environment. It complements the [Production Reference Installation](Production-Reference-Installation) without duplicating its shared requirements.

The production reference remains authoritative for Ubuntu, inventory, SSH, AppArmor, UFW, MySQL topology, release governance, backups, and acceptance. Do not place secrets, certificates, database dumps, runtime configuration, or private addresses in this Wiki.

## Scope

The dedicated DB service hosts only MySQL and the AtlantisCore WotLK schemas:

- `atlantis_auth`
- `atlantis_characters`
- `atlantis_world`

It does not contain Worldserver runtime files or client data. MySQL Router belongs on database client hosts (Auth and World) when that client-side topology is enabled.

## GitHub delivery

The source repository is [Alvestrasza/atlantiscore-db-service](https://github.com/Alvestrasza/atlantiscore-db-service).

For production, use an immutable GitHub release artifact with its recorded SHA-256. Until such an artifact exists, a DEV deployment may use a staged archive generated from one approved immutable commit on `main`. Record the repository URL, commit SHA, archive SHA-256, deployment time, previous deployment, and rollback path. Never use an uncontrolled `git pull` on the target node and never store a personal GitHub token there.

Before activation, validate the archive checksum and shell syntax on the target. Keep the previous deployment directory until the replacement has passed verification.

## Storage and MySQL

Apply all common requirements from the production reference, including Ubuntu 24.04 LTS, XFS volumes, AppArmor enforcement, time synchronization, audit logging, and the host firewall.

Use the dedicated MySQL mounts:

| Mount | Filesystem | Purpose |
| --- | --- | --- |
| `/var/lib/mysql` | XFS | MySQL data |
| `/var/lib/mysql-binlog` | XFS | binary logs |
| `/var/lib/mysql-tmp` | XFS | MySQL temporary files |

Do not use `nofail`. Use the documented `noatime,nodev,nosuid` options and add a MySQL systemd drop-in with `RequiresMountsFor=` for all three paths.

Install MySQL 8.4 LTS from the official MySQL APT repository. Bind MySQL and MySQL X Protocol only to the approved private DB address. Configure binary logs on `/var/lib/mysql-binlog` and `tmpdir` on `/var/lib/mysql-tmp`. Keep AppArmor rules limited to these paths.

## Bootstrap and idempotency

Deploy the approved DB-service revision, then run:

```bash
sudo /opt/atlantiscore-db-service/scripts/bootstrap-wotlk-databases.sh
sudo /opt/atlantiscore-db-service/scripts/verify-wotlk-databases.sh
```

The bootstrap script imports only an empty target. When all three schemas already exist, it exits successfully without re-importing data. A partial schema state is rejected and requires an approved recovery or migration path.

Verify table counts, storage engines, keys, update histories, and application data samples against the pinned revision.

## Service accounts and TLS

Create separate, TLS-required MySQL accounts restricted to exact source hosts:

- Auth Gateway: access only to `atlantis_auth`.
- World service: access to all three AtlantisCore schemas.
- Controlled import or migration accounts: create separately when required.
- Portal or administrative identities: grant only narrowly defined permissions.

Store credentials outside Git in an approved secret store or root-only runtime file. Distribute the MySQL CA certificate and the appropriate role secret only when the corresponding Auth or World host is configured. Verify both successful TLS access and denial of unauthorized schema access from each role.

## Optional clustering

The initial DEV deployment is standalone. InnoDB Cluster is optional and requires three prepared DB nodes, MySQL Shell AdminAPI, dedicated cluster administration identities, TLS, firewall rules for Group Replication, and a separate controlled primary-switch exercise. Do not claim HA from a single DB node.

## Deferred acceptance items

The following are intentionally not implied by a successful schema import:

- UFW activation requires the approved management source addresses and exact role paths.
- A backup target, retention, ownership, and a recorded restore test must be defined separately.
- MySQL Router bootstrap occurs on Auth and World client hosts, not on the standalone DB host.
- Realm endpoints are configured only after the approved Auth/World load-balancer and DNS values exist.

## Verification

```bash
sudo systemctl is-active mysql apparmor auditd fail2ban chrony
findmnt /var/lib/mysql /var/lib/mysql-binlog /var/lib/mysql-tmp
sudo aa-status
sudo ss -lntp | grep -E ':3306|:33060'
sudo /opt/atlantiscore-db-service/scripts/verify-wotlk-databases.sh
```
