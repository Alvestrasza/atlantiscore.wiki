# Development World Server Installation

This guide installs one AtlantisCore WotLK World service for a development
realm on a dedicated Ubuntu 24.04 host. It complements the
[Production Reference Installation](Production-Reference-Installation) and
the dedicated [Development DB Service Installation](Development-DB-Service-Installation).

No hostname, address, credential, certificate, client archive, database dump,
or other private infrastructure value belongs in this Wiki. Use the
placeholders below in role-specific runbooks.

## Scope

The World host contains only the World runtime, its release source tree for
controlled database migrations, immutable client-data releases, logs, and the
`atlantis` runtime account. It does not install MySQL Server or the Auth
Gateway runtime.

The initial scope is one WotLK realm. Database HA, World standby/fencing,
cluster operation, and uninterrupted client failover are separate acceptance
scopes and are not implied by this installation.

## Prerequisites

- A reachable dedicated DB service with TLS-required least-privilege access to
  `atlantis_auth`, `atlantis_characters`, and `atlantis_world`.
- The database CA certificate and World role secret in a root-owned runtime
  location outside Git.
- A reviewed immutable commit or release artifact from
  [Alvestrasza/atlantiscore-core-wotlk](https://github.com/Alvestrasza/atlantiscore-core-wotlk).
- Lawfully obtained WotLK client data and its verified SHA-256. Client data
  stays outside Git and is not committed to the source repository.
- Approved placeholders for `<world-host-fqdn>`, `<world-service-ip>`,
  `<management-source-1>`, `<management-source-2>`,
  `<load-balancer-backend-1>`, and `<load-balancer-backend-2>`.

## Storage and runtime identity

Create the `atlantis` system account and use these dedicated mounts:

| Mount | Purpose | Recommended options |
| --- | --- | --- |
| `/srv/atlantiscore` | runtime releases and active release links | `defaults,noatime` |
| `/srv/atlantiscore-build` | dedicated source and compiler workspace | `defaults,noatime` |
| `/var/lib/atlantiscore/data` | immutable client-data releases | `defaults,noatime` |
| `/var/log/atlantiscore` | World logs | `defaults,noatime,nodev,nosuid` |
| `/var/lib/atlantiscore/crashdumps` | crash dumps | `defaults,noatime,nodev,nosuid` |

Do not use `nofail` for these required mounts. The systemd unit must use
`RequiresMountsFor=` for the application, data, and log mounts. Keep releases,
client data, and configuration non-writable by the runtime account.

An actively used development host should keep compiler output on the dedicated
build mount. This prevents large static archives, debug symbols, and parallel
link operations from exhausting the runtime-release filesystem. The build
mount is not a runtime dependency and therefore does not belong in the World
service's `RequiresMountsFor=` list. Retain enough free space for the complete
build tree plus one additional link operation; monitor both mounts before a
build.

## GitHub delivery and build

Use GitHub as the source and provenance authority. Do not run an uncontrolled
`git pull` on the target host. Download or transfer a reviewed archive tied to
one immutable commit, validate its SHA-256, stage it outside the active path,
and preserve the prior release for rollback.

Build only the World application:

```bash
cmake -S /srv/atlantiscore-build/world/<commit>/source \
  -B /srv/atlantiscore-build/world/<commit>/build -G Ninja \
  -DCMAKE_BUILD_TYPE=RelWithDebInfo \
  -DCMAKE_INSTALL_PREFIX=/srv/atlantiscore/world/releases/<commit> \
  -DAPPS_BUILD=world-only -DTOOLS_BUILD=none \
  -DSCRIPTS=static -DMODULES=static -DBUILD_TESTING=OFF
cmake --build /srv/atlantiscore-build/world/<commit>/build --parallel
cmake --install /srv/atlantiscore-build/world/<commit>/build
ln -sfn /srv/atlantiscore/world/releases/<commit> /srv/atlantiscore/world/current
```

Record the repository URL, immutable commit, archive checksum, build options,
client-data checksum, activation time, previous release, and rollback target
in a root-only release record. Verify that no Authserver binary is installed
for this World-only build.

## Client data

Extract the verified client-data archive to an immutable release directory,
for example:

```text
/var/lib/atlantiscore/data/releases/<client-data-release>/
/var/lib/atlantiscore/data/current -> releases/<client-data-release>
```

The active directory must contain non-empty `dbc`, `maps`, `vmaps`, and
`mmaps` directories. Verify the checksum before extraction, verify the
required directories afterwards, and make the release tree non-writable by
`atlantis`.

## Database migration

Before any migration, create and verify a transaction-consistent backup of all
three realm schemas. A successful schema import is not enough: the database
update history must match the exact World release.

Install `default-mysql-client` on the World host. The Core updater requires
the MySQL command-line client even when the database service is remote.

For a controlled migration only, configure:

```ini
SourceDirectory = "/srv/atlantiscore-build/world/<commit>/source"
MySQLExecutable = "/usr/bin/mysql"
Updates.AutoSetup = 0
Updates.EnableDatabases = <approved-mask>
```

Use the smallest approved mask: `4` for World, `2` for Characters, and `1`
for Auth. Start the service only for the approved migration, inspect the update
log and schema changes, then return `Updates.EnableDatabases` to `0`. Never
use automatic setup to overwrite a non-empty database, and never re-import a
realm as a shortcut for migration.

## Runtime configuration and systemd

Create `/etc/atlantiscore/world/worldserver.conf` as `root:atlantis`, mode
`0640`. Configure at least:

```ini
RealmID = <realm-id>
BindIP = "<world-service-ip>"
WorldServerPort = 8085
DataDir = "/var/lib/atlantiscore/data/current"
LogsDir = "/var/log/atlantiscore/world"
Updates.EnableDatabases = 0
Updates.AutoSetup = 0
Console.Enable = 0
Ra.Enable = 0
SOAP.Enabled = 0
ProcessPriority = 0
```

Read database credentials and the CA certificate from root-owned files outside
Git. Require TLS for the World database account. Enable and start a dedicated
`atlantiscore-world.service` running as `atlantis`; use
`Restart=on-failure`, `NoNewPrivileges=true`, `PrivateTmp=true`,
`ProtectSystem=strict`, `ProtectHome=true`, and narrowly scoped
`ReadWritePaths=` for logs, runtime state, and crash data.

Set the realm's public endpoint only after the approved World load-balancer
address and DNS name exist. Do not publish a backend address in `realmlist`.

## SSH and firewall

After verifying key-based access, configure SSH with:

```text
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
PubkeyAuthentication yes
AllowUsers <administrator>
```

With UFW, deny inbound traffic by default. Permit TCP 22 only from
`<management-source-1>` and `<management-source-2>`. Permit TCP 8085 only
from `<load-balancer-backend-1>` and `<load-balancer-backend-2>`. Do not
publish MySQL, SOAP, Remote Access, or the World backend address.

## Acceptance

```bash
sudo systemctl is-enabled atlantiscore-world
sudo systemctl is-active atlantiscore-world
sudo ss -ltnp | grep ':8085'
sudo ufw status numbered
sudo sshd -T | grep -E '^(permitrootlogin|passwordauthentication|kbdinteractiveauthentication|pubkeyauthentication|allowusers)'
findmnt /srv/atlantiscore /srv/atlantiscore-build /var/lib/atlantiscore/data /var/log/atlantiscore /var/lib/atlantiscore/crashdumps
df -h /srv/atlantiscore /srv/atlantiscore-build
sudo journalctl -u atlantiscore-world --since '<activation-time>' --no-pager
```

Acceptance requires an active, boot-enabled service, a listener bound only to
`<world-service-ip>:8085`, expected database identities over TLS, matching
update histories, immutable client data, and firewall/SSH rules restricted to
the approved roles. The final end-to-end game-client test remains separate
until the World load-balancer endpoint is available.
