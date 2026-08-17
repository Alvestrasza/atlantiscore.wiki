# Production Reference Installation

This guide provides a reproducible Ubuntu 24.04 LTS installation for an
AtlantisCore WotLK reference realm. Start with the reference topology. Every
redundancy, load-balancing, fencing, portal, and identity component is optional.

No production addresses, credentials, private keys, certificates, database
dumps, or client files belong in this guide. Substitute every value in angle
brackets through an approved inventory and secret-management process.

## 1. Scope and Guardrails

Covered: Ubuntu installation, partitioning, FQDN and hosts-file setup,
networking, SSH, UFW, AppArmor, MySQL 8.4, MySQL Router, release deployment,
Authserver, Worldserver, client data, systemd, and optional HA patterns.

Not covered: Internet exposure of management endpoints, BfA, custom client
distribution, or a claim of seamless Worldserver failover.

- WotLK clients authenticate with AtlantisCore Authserver and SRP6 in
  `acore_auth`.
- **Keycloak is optional.** It is for browser identity and portal/API access;
  it is not a WotLK client authentication replacement.
- A future single-server portal may use the Local Identity Store described in
  section 16.5 instead of Keycloak. It is not part of the currently deployed
  portal release and must not be represented as available until implemented.
- Never put secrets, PKI, client data, database content, logs, or runtime
  configuration into Git.
- Use staged release artifacts and atomic activation. Never run `git pull` in
  a production release directory.

## 2. Choose the Topology

| Stage | Required nodes | Optional components | Purpose |
| --- | --- | --- | --- |
| Reference | 1 DB, 1 Auth, 1 World | local Router | functional WotLK baseline |
| Auth HA | 1 DB, 2 Auth, 1 World | TCP load balancer, Proxy Protocol v2 | redundant logon entry point |
| DB HA | 3 DB, 1 Auth, 1 World | Router on every client host | InnoDB Cluster / Group Replication |
| World standby | 3 DB, 2 Auth, 2 World | fencing lease, controlled LB switch | recoverable active/standby world |
| Portal | 2 Web/API | Keycloak, mTLS agents | optional browser self-service |

The established AtlantisCore production model uses two Auth nodes, two World
nodes (one active, one fenced standby), and three database nodes. It is an
example, not a required starting point.

## 3. Record Inputs Before Installing

Create a change record or environment inventory for:

- short hostname, FQDN, IP/prefix, gateway, DNS, NTP, management sources;
- role, approved administrators and SSH public keys;
- OS ISO checksum, package-repository policy, storage layout, UUIDs, and LVM;
- pinned AtlantisCore revision, build manifest, staged-artifact checksum, and
  client-data checksum;
- certificate/CA references, secret-store references, firewall source and
  destination objects, backup policy, and restore-test owner.

## 4. Create the VM and Install Ubuntu

Install Ubuntu Server 24.04 LTS AMD64 manually from the approved ISO. The
current reference does not use cloud-init, PXE, or unattended installation.
Record partition tables, UUIDs, and LVM names after every installation.

For Hyper-V Generation 2 VMs, select the Linux Secure Boot template, reserve
SCSI 0:63 for the DVD drive, and disable automatic checkpoints. If HA is used,
initial Auth, World, and DB pairs belong on separate host failure domains.

### 4.1 OS disk, all roles

Use GPT and this starting layout:

| Partition or LV | Size | Filesystem | Mount |
| --- | ---: | --- | --- |
| EFI System Partition | 512 MiB | FAT32 | `/boot/efi` |
| Boot | 1 GiB | ext4 | `/boot` |
| `vg_os/lv_root` | 20 GiB | ext4 | `/` |
| `vg_os/lv_var` | 8 GiB | ext4 | `/var` |
| `vg_os/lv_swap` | 2 GiB Auth; 4 GiB World/DB | swap | swap |
| unallocated VG space | 6–8 GiB minimum | - | growth reserve |

Do not allocate the complete volume group. The reserve is intentional.
Configure small emergency swap and set `vm.swappiness=1`; regular swapping is
a capacity incident, not normal operation.

Verify after the first boot:

```bash
findmnt -o TARGET,SOURCE,FSTYPE,OPTIONS
lsblk -f
sudo vgs; sudo lvs
sudo blkid
```

## 5. Add Role Data Disks

Do not permanently identify disks as `/dev/sdb` or `/dev/sdc`. Validate a
stable device identity or Hyper-V SCSI location, then use filesystem UUIDs or
LVM mapper paths in `/etc/fstab`.

### 5.1 Authserver storage

| VG/LV | Size | Filesystem | Mount |
| --- | ---: | --- | --- |
| `vg_acore/lv_app` | 16 GiB | ext4 | `/srv/atlantiscore` |
| `vg_aclog/lv_log` | 16 GiB | ext4 | `/var/log/atlantiscore` |

Keep approximately 4 GiB unallocated in each data VG.

### 5.2 Worldserver storage

| VG/LV | Size | Filesystem | Mount |
| --- | ---: | --- | --- |
| `vg_acore/lv_app` | 20 GiB | ext4 | `/srv/atlantiscore` |
| `vg_acore/lv_data` | 70 GiB | ext4 | `/var/lib/atlantiscore/data` |
| `vg_aclog/lv_log` | 24 GiB | ext4 | `/var/log/atlantiscore` |
| `vg_aclog/lv_crash` | 8 GiB | ext4 | `/var/lib/atlantiscore/crashdumps` |

Keep roughly 10 GiB free in `vg_acore` and 8 GiB in `vg_aclog`.

### 5.3 Database storage

Use XFS for MySQL data. XFS cannot be shrunk, so retain VG reserve.

| VG/LV | Size | Filesystem | Mount |
| --- | ---: | --- | --- |
| `vg_mysql/lv_data` | 140 GiB | XFS | `/var/lib/mysql` |
| `vg_mysql/lv_binlog` | 30 GiB | XFS | `/var/lib/mysql-binlog` |
| `vg_mysql/lv_tmp` | 10 GiB | XFS | `/var/lib/mysql-tmp` |
| unallocated VG space | 20 GiB | - | growth reserve |

Use conservative mount options:

```fstab
UUID=<app-uuid> /srv/atlantiscore ext4 defaults,noatime 0 2
UUID=<world-data-uuid> /var/lib/atlantiscore/data ext4 defaults,noatime 0 2
UUID=<log-uuid> /var/log/atlantiscore ext4 defaults,noatime,nodev,nosuid 0 2
UUID=<mysql-data-uuid> /var/lib/mysql xfs defaults,noatime,nodev,nosuid 0 2
UUID=<mysql-binlog-uuid> /var/lib/mysql-binlog xfs defaults,noatime,nodev,nosuid 0 2
UUID=<mysql-tmp-uuid> /var/lib/mysql-tmp xfs defaults,noatime,nodev,nosuid 0 2
```

Never use `nofail` for production application or DB mounts. A missing volume
must stop the service instead of allowing a write into the OS filesystem.

```bash
sudo mount -a
findmnt --verify
sudo install -d -o atlantiscore -g atlantiscore -m 0750 /var/log/atlantiscore
sudo install -d -o mysql -g mysql -m 0750 /var/lib/mysql /var/lib/mysql-binlog /var/lib/mysql-tmp
```

Use `RequiresMountsFor=` in the dependent systemd units. LVM snapshots and
Hyper-V checkpoints are not transaction-consistent MySQL backups.

## 6. Configure FQDN, Hosts, Networking, and Time

Set hostname before role services are installed:

```bash
sudo hostnamectl set-hostname <short-hostname>
hostname -f
```

Use a Netplan file for static networking. Keep console access open for the
first remote change.

```yaml
# /etc/netplan/50-atlantiscore.yaml
network:
  version: 2
  ethernets:
    <interface>:
      dhcp4: false
      addresses: [<host-address>/<prefix>]
      routes:
        - to: default
          via: <gateway>
      nameservers:
        addresses: [<dns-1>, <dns-2>]
        search: [<internal-dns-suffix>]
```

```bash
sudo netplan try
sudo netplan apply
ip -br address; ip route; resolvectl status
```

Maintain `/etc/hosts` as bootstrap and resilience support, never as a DNS
replacement. Include the local FQDN plus peer database nodes needed during
cluster setup:

```text
127.0.0.1 localhost
<this-ip> <this-fqdn> <this-shortname>
<db-1-ip> <db-1-fqdn> <db-1-shortname>
<db-2-ip> <db-2-fqdn> <db-2-shortname>
<db-3-ip> <db-3-fqdn> <db-3-shortname>
```

Validate local and DNS resolution:

```bash
getent hosts <db-1-fqdn>
resolvectl query <db-1-fqdn>
```

Install time synchronization before TLS or MySQL:

```bash
sudo apt update
sudo apt install -y chrony
sudo systemctl enable --now chrony
chronyc tracking
```

## 7. Apply the Common Linux Security Baseline

The application hardening mechanism is **AppArmor**. Keep it enabled and in
enforce mode. Do not disable it globally merely to make a service start.

### 7.1 Administration and SSH

Create named administrators with SSH public keys. Preserve one approved
break-glass route.

```bash
sudo adduser <administrator>
sudo usermod -aG sudo <administrator>
sudo install -d -m 0700 -o <administrator> -g <administrator> /home/<administrator>/.ssh
sudo install -m 0600 -o <administrator> -g <administrator> /dev/null /home/<administrator>/.ssh/authorized_keys
```

Use a drop-in rather than editing the packaged SSH configuration:

```text
# /etc/ssh/sshd_config.d/60-atlantiscore.conf
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
PubkeyAuthentication yes
AllowGroups sudo
X11Forwarding no
MaxAuthTries 3
LoginGraceTime 30
```

```bash
sudo sshd -t
sudo systemctl reload ssh
```

### 7.2 Baseline packages

```bash
sudo apt update
sudo apt install -y apparmor apparmor-utils auditd audispd-plugins chrony fail2ban \
  lvm2 xfsprogs ufw unattended-upgrades ca-certificates curl gnupg jq rsyslog sudo vim
sudo systemctl enable --now apparmor auditd fail2ban
sudo aa-status
```

Use automatic security updates only when they align with the approved
maintenance policy. Do not silently enable automatic reboots.

### 7.3 AppArmor and custom MySQL paths

MySQL's AppArmor profile must allow the non-default binlog and temporary
directories. Stop MySQL, validate mounts and ownership, create a minimal local
profile override based on the packaged datadir rules, and review denials:

```bash
sudo journalctl -k -g 'apparmor="DENIED"'
sudo aa-status
sudo aa-logprof
```

Reload only the reviewed profile. A permissive or disabled profile is not an
acceptable production workaround.

### 7.4 Kernel and service hygiene

```text
# /etc/sysctl.d/60-atlantiscore.conf
vm.swappiness = 1
```

```bash
sudo sysctl --system
sudo systemctl enable --now fstrim.timer
systemctl list-unit-files --state=enabled
sudo ss -lntup
```

## 8. Configure the Host Firewall

UFW is the host safety net; it complements, not replaces, the perimeter
firewall. Use exact source hosts and LB addresses, not broad convenience
subnets.

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow from <management-source> to any port 22 proto tcp comment 'approved SSH administration'
sudo ufw enable
sudo ufw status numbered
```

Add only the required role paths:

| Target | Source | Port | Purpose |
| --- | --- | ---: | --- |
| Auth | approved LB backends | 3724/TCP | game login and health check |
| Active World | approved LB backends | 8085/TCP | game session and health check |
| DB | DB peers | 3306/TCP | SQL, recovery, cluster operations |
| DB | DB peers | 33061/TCP | Group Replication with XCom |
| DB | management only, if required | 33060/TCP | MySQL X Protocol/AdminAPI |
| all | management systems | 22/TCP and approved monitoring/backup | administration only |
| Agent, optional | portal nodes only | configured HTTPS port | mTLS API only |

Never expose MySQL, SSH, SOAP, Management Agents, or backend role addresses to
the Internet. SOAP, when used by an approved portal workflow, binds only to
Worldserver loopback.

## 9. Database Service Installation

The dedicated DB-service procedure, including MySQL 8.4 LTS installation, AppArmor path rules, dedicated storage paths, schema bootstrap, TLS service accounts, idempotency, and standalone-versus-cluster boundaries is maintained in [Development DB Service Installation](Development-DB-Service-Installation).

Use that page for the DB role. This production reference remains authoritative for the shared storage, SSH, firewall, release-governance, backup, and acceptance requirements.

## 9.1 Optional: three-node InnoDB Cluster

Use MySQL Shell AdminAPI, not hand-written Group Replication assembly. First
run `dba.configureInstance()` on every intended node, recording the checks.
Then create a single-primary cluster and add the other nodes:

```javascript
// mysqlsh JavaScript mode; replace all placeholders.
dba.configureInstance('<cluster-admin>@<db-1-fqdn>:3306');
const cluster = dba.createCluster('<cluster-name>');
cluster.addInstance('<cluster-admin>@<db-2-fqdn>:3306');
cluster.addInstance('<cluster-admin>@<db-3-fqdn>:3306');
print(JSON.stringify(cluster.status({extended: 1}), null, 2));
```

Acceptance: three `ONLINE` members, one `PRIMARY`, zero applier errors, TLS
on administrative/application paths, and matching schema data. A primary
switch is a distinct controlled exercise.

### 9.2 Least-privilege accounts

Create separate TLS-required identities per role and source host:

- `acore_auth_runtime`: Auth nodes, `acore_auth` only;
- `acore_world_runtime`: World nodes, all three Core schemas;
- `acore_dbimport`: controlled import/migrations only;
- `acore_portal_read`: narrow portal reads only, if the portal is enabled;
- a separate SOAP technical account that is hidden from player workflows.

Grant only required schema rights, restrict host patterns, test negative access
from every role, and never print credentials in logs or generated artifacts.

## 10. Bootstrap Local MySQL Router

Install a Router on each Auth and World host. Add it to Web/API hosts only when
their database contract is approved. Bootstrap it against an online primary
with a dedicated bootstrap identity and protect the generated keyring.

```bash
sudo mysqlrouter --bootstrap <router-bootstrap-user>@<db-primary-fqdn>:3306 \
  --account=<router-account> --account-create=always --user=mysqlrouter
sudo systemctl enable --now mysqlrouter
sudo systemctl status mysqlrouter --no-pager
```

The common classic read/write endpoint is `127.0.0.1:6446`. Test that a
role-specific TLS account reaches the expected writable backend. Router routes
new connections after a primary switch; application reconnect behavior must be
tested separately.

## 11. GitHub-Backed Installation and Update Contract

**All AtlantisCore installations and updates originate in GitHub.** GitHub is
the source, review, release, and provenance authority for every deployable
component: infrastructure assets, Management Agent, portal, WotLK extensions,
and the pinned Core revision.

The required delivery chain is:

```text
GitHub dev branch -> review and tests -> main -> immutable tag/release
  -> verified Linux release artifact -> staged target node -> atomic activation
```

Each installation or update must identify all of the following:

- repository, branch, immutable commit SHA, and release tag;
- release artifact name, SHA-256 checksum, creation timestamp, and builder;
- configuration template revision without secrets;
- target node, activation time, previous release, and rollback result.

Build jobs may clone the approved GitHub revision. Production target nodes do
not build unreviewed source trees and do not use an uncontrolled `git pull` as
an update mechanism. They download or receive only the verified artifact tied
to the GitHub release record, validate its checksum, stage it outside the
active path, run checks, and atomically switch the `current` link or service
release reference.

For private repositories, use an approved deploy key, GitHub App, or narrowly
scoped read token. Do not store a personal GitHub token in a unit file, shell
history, or application configuration.

## 12. Deploy AtlantisCore as a Release

Use the pinned `Alvestrasza/atlantiscore-wotlk` commit. Production World nodes
receive verified build artifacts; they do not compile arbitrary working trees.

Each release manifest records fork URL, branch, immutable commit, module
revisions, build timestamp, OS/compiler/CMake/OpenSSL/Boost/MySQL versions,
CMake options, artifact checksum, client-data checksum, and secret-free config
revision.

```text
/srv/atlantiscore/releases/<release-id>/
/srv/atlantiscore/current -> /srv/atlantiscore/releases/<release-id>
/etc/atlantiscore/
/var/lib/atlantiscore/
/var/log/atlantiscore/
```

Create the unprivileged runtime identity and protect runtime paths:

```bash
sudo groupadd --system atlantiscore
sudo useradd --system --gid atlantiscore --home-dir /nonexistent --shell /usr/sbin/nologin atlantiscore
```

Configuration is `root:atlantiscore`, mode `0640`. Binaries and client data are
not writable by `atlantiscore`. Preserve the previous release until the new one
has passed acceptance and can be rolled back.

## 13. Import the Core Databases

For a new realm, create empty `acore_auth`, `acore_characters`, and
`acore_world` schemas with the approved UTF-8 character set and collation.
Use the pinned release's `dbimport` through local Router port 6446.

Before importing:

1. verify release checksum, source revision, Router state, TLS, and writable
   backend;
2. verify empty target schemas or use an approved migration path;
3. use a temporary MySQL client config with strict permissions;
4. write `dbimport.conf` atomically, never printing passwords;
5. run the initial import and an idempotency run;
6. inspect logs, table counts, update histories, engines, keys, and data
   samples on every DB node.

Do not assume a `dbimport --dry-run` cannot alter objects. Validate its actual
behavior against the pinned Core revision and back up before exploratory runs.

## 14. Configure Auth Gateway

The dedicated DEV Auth Gateway procedure, including the auth-only build, release layout, TLS database account, systemd unit, and load-balancer firewall rules is maintained in [Development Auth Gateway Installation](Development-Auth-Gateway-Installation). Use that page for the Auth role. This reference remains authoritative for shared operating-system, security, release-governance, and acceptance requirements.

## 14.1 Configure the legacy combined Authserver

Create `/etc/atlantiscore/authserver.conf` from the pinned release template:

```ini
LogsDir = "/var/log/atlantiscore"
TempDir = "/var/lib/atlantiscore/tmp"
BindIP = "<auth-backend-address>"
RealmServerPort = 3724
LoginDatabaseInfo = "127.0.0.1;6446;acore_auth_runtime;<secret>;acore_auth"
Updates.EnableDatabases = 0
Updates.AutoSetup = 0
EnableProxyProtocol = 0
```

Set `EnableProxyProtocol = 1` only after the LB sends Proxy Protocol v2. Bind
to the intended backend address, never implicitly to all interfaces.

Use a native systemd unit running as `atlantiscore`, requiring the Router and
mounts, and checking configuration readability:

```ini
[Unit]
After=network-online.target mysqlrouter.service
Wants=network-online.target
RequiresMountsFor=/srv/atlantiscore /var/log/atlantiscore
[Service]
User=atlantiscore
Group=atlantiscore
ExecStartPre=/usr/bin/test -r /etc/atlantiscore/authserver.conf
ExecStartPre=/usr/bin/systemctl is-active --quiet mysqlrouter.service
ExecStart=/srv/atlantiscore/current/bin/authserver --config /etc/atlantiscore/authserver.conf
Restart=on-failure
RestartSec=5
[Install]
WantedBy=multi-user.target
```

Run a controlled smoke start. Verify listener, account identity, Router route,
TLS cipher, and denial of `acore_world` access before enabling the unit.

## 15. Configure Worldserver

For the dedicated development World role, use
[Development World Server Installation](Development-World-Server-Installation)
for the World-only build, client-data release layout, controlled database
migration, systemd service, and role firewall. This reference remains
authoritative for shared operating-system, security, release-governance, and
high-availability requirements.

Extract verified client data into the World data mount. It must contain
non-empty `dbc`, `maps`, `vmaps`, and `mmaps`; verify essential DBC files.
Keep it `root:atlantiscore` and non-writable by the runtime account.

Create `/etc/atlantiscore/worldserver.conf` from the pinned template:

```ini
RealmID = 1
BindIP = "<world-backend-address>"
WorldServerPort = 8085
LoginDatabaseInfo = "127.0.0.1;6446;acore_world_runtime;<secret>;acore_auth"
WorldDatabaseInfo = "127.0.0.1;6446;acore_world_runtime;<secret>;acore_world"
CharacterDatabaseInfo = "127.0.0.1;6446;acore_world_runtime;<secret>;acore_characters"
DataDir = "/var/lib/atlantiscore/data"
LogsDir = "/var/log/atlantiscore"
TempDir = "/var/lib/atlantiscore/tmp"
Console.Enable = 0
Updates.EnableDatabases = 0
Updates.AutoSetup = 0
Network.EnableProxyProtocol = 0
Ra.Enable = 0
SOAP.Enabled = 0
ProcessPriority = 0
```

The World unit follows the Auth pattern, adding the World data mount to
`RequiresMountsFor=`. Smoke-test first: verify stable listener 8085, clean
logs, and the expected database identity.

Set `realmlist` only after DNS and the LB are ready. The public `address` is
for Internet clients; `localAddress` is for the defined internal client network.
The Authserver returns it, then the client opens a second TCP session to the
World VIP.

### Optional SOAP

Enable SOAP only on the active World node, bind it to `127.0.0.1`, and use a
separate technical game account. A Management Agent may expose a strict
allow-list; it must not display or allow manipulation of that technical account.

## 16. Optional HA Patterns

### 16.1 Load balancing and Proxy Protocol v2

Configure independent L4 TCP services:

| VIP purpose | Backend | Port | Rule |
| --- | --- | ---: | --- |
| Auth | both Auth nodes | 3724 | normal active/active balancing |
| World | active World node only | 8085 | never auto-add standby |

Proxy Protocol v2 is a raw TCP header, not the HTTP `X-Forwarded-For` header.
Configure sender and receiver together. Permit only LB backend sources on
game ports and use deliberate long idle timeouts for World sessions.

### 16.2 Database HA

Keep secondary members `read_only` and `super_read_only`. Every game client
uses local Router. A controlled DB-primary-switch client-continuity test must
record before and after: guardian PID, systemd `NRestarts`, World listener,
fencing lease token/holder, and at least one already-established client TCP
connection. Do not make a continuity claim without all five observations.

### 16.3 Active/standby World fencing

The fencing lease prevents two Worldservers serving the same realm. It is not
seamless Worldserver HA:

1. create a replicated fence table and unique holder identity;
2. run a guardian that acquires/renews a time-limited lease;
3. require standby startup to refuse an active lease;
4. run a double-start negative test;
5. for planned failover, stop or isolate the former active node, verify state,
   start/release standby, then change the LB pool through a runbook.

The reference guardian uses a two-second DB reconnect interval and fifteen
attempts. Treat those as reviewed environment values, not universal defaults.

### 16.4 Optional portal and Keycloak

A portal may run on two web nodes behind HTTPS LB. Keycloak OIDC may provide
browser identity, optionally backed by LDAP/Active Directory. Link a Keycloak
subject to one or more immutable AtlantisCore `account_id` values, never to email
or a mutable username. Game passwords are processed only to create/update SRP6
verifiers and are never stored in portal, Keycloak, logs, or audit events.

Use mTLS from portal nodes to fixed Management Agent APIs. Do not give a browser
or portal broad database-write rights or shell access. LDAP federation,
self-registration, email verification, password policy, TOTP, and public portal
registration are optional extensions.

### 16.5 Optional single-server Local Identity Store

When a portal is wanted but Keycloak is not, use a dedicated **Local Identity
Store**. This is the approved design direction for a small, single-server
deployment. It is deliberately separate from both Keycloak and AtlantisCore
game-account credentials.

| Mode | Browser login | Suitable deployment | HA suitability |
| --- | --- | --- | --- |
| No portal | none | smallest reference realm | not applicable |
| Local Identity Store | local portal account | one Web/API node | single-node only |
| Keycloak / OIDC | external identity provider | one or more Web/API nodes | supported path for HA |

The Local Identity Store must meet these rules:

- Store browser identities in a dedicated portal schema, for example
  `acore_portal`, with a portal-only MySQL account. Do not add browser password
  hashes, mail addresses, or portal sessions to `acore_auth`.
- Hash browser passwords with Argon2id using reviewed parameters and a
  separately managed server-side pepper. Never reuse, derive, or synchronize a
  WoW/SRP6 password as a portal password.
- Use an immutable local `identity_id` as the owner of account links. Model the
  relationship as one browser identity to zero or more AtlantisCore
  `account_id` values; one game account belongs to at most one browser identity.
- Issue short-lived, server-side-revocable sessions using `Secure`, `HttpOnly`,
  and `SameSite=Lax` cookies. Protect all state-changing forms with CSRF
  protection.
- Rate-limit registration, login, recovery, game-account creation, linking,
  password change, and GM-sensitive actions. Audit successful and failed
  security-relevant actions without recording passwords, tokens, or secrets.
- Keep self-registration, e-mail verification, password recovery, and MFA as
  explicit features. They are not silently enabled by the existence of a local
  identity table.
- Keep the same portal authorization boundaries as the Keycloak mode: browser
  requests use approved backend/agent contracts and never broad direct database
  writes or shell access.

The Local Identity Store is unsuitable for active/active Web/API nodes because
it creates a local identity and session dependency. Before adding a second
portal node, migrate to Keycloak/OIDC or another explicitly selected shared
identity service.

Migration from local identity to Keycloak must preserve the immutable game
account links and require a portal-password reset or verified re-enrollment.
Do not export local password hashes into Keycloak and do not automatically link
accounts using only an e-mail address or display name.

## 17. Acceptance Checklist

### Reference realm

- [ ] FQDN, DNS, hosts, time, SSH, AppArmor, audit, updates, and UFW verified.
- [ ] Mounts are present; services cannot fall back to OS-disk paths.
- [ ] MySQL 8.4, AppArmor path rules, TLS accounts, and local Router verified.
- [ ] Release/client-data manifests and checksums recorded.
- [ ] Import and idempotency run are clean; schemas, engines, keys, and update
  histories are correct.
- [ ] Authserver is least-privilege and listens only on the configured address.
- [ ] Worldserver recognizes all client data and starts without relevant errors.
- [ ] A test account can log in, create a character, change zones, enter an
  instance, and survive a controlled restart.
- [ ] Backup and a restore test have separate recorded evidence.

### Optional HA

- [ ] Both Auth nodes pass listener, Router, TLS, and permission tests.
- [ ] All DB nodes are ONLINE with zero applier errors and matching data.
- [ ] LB Proxy Protocol settings exactly match backend configuration.
- [ ] Standby World has passed a double-start refusal test.
- [ ] DB-primary-switch and Worldserver-failover claims have their own complete
  evidence; neither substitutes for the other.

## 18. Operating Rules

- Keep progress, runbooks, and manifests in Git; keep runtime secrets, PKI,
  data, logs, and client assets outside Git.
- Install and update only GitHub-recorded release artifacts. Treat a missing
  GitHub tag, commit, checksum, or rollback record as a deployment blocker.
- Durable documentation lives on `main`; active implementation integrates on
  `dev` before release.
- Review CPU, RAM, each filesystem, and network interfaces. Decide alert
  thresholds, polling, and retention explicitly.
- Treat backup configuration, backup execution, and a successful restore test
  as three distinct evidence items.

## References

- [AzerothCore Linux Requirements](https://www.azerothcore.org/wiki/linux-requirements)
- [AzerothCore Installation Guide](https://www.azerothcore.org/wiki/installation)
- [MySQL Shell: InnoDB Cluster](https://dev.mysql.com/doc/mysql-shell/8.4/en/mysql-innodb-cluster.html)
- [MySQL Router deployment](https://dev.mysql.com/doc/mysql-shell/8.4/en/admin-api-deploy-router.html)
- [MySQL Router bootstrap](https://dev.mysql.com/doc/mysql-router/8.4/en/mysql-router-deploying-bootstrapping.html)
- [Ubuntu Server documentation](https://documentation.ubuntu.com/server/)
