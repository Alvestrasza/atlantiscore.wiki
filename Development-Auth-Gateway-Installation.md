# Development Auth Gateway Installation

This guide installs the WotLK AtlantisCore Auth Gateway on a dedicated Ubuntu 24.04 DEV server. It contains no Worldserver runtime, maps, vmaps, mmaps, or gameplay data.

## Scope and prerequisites

- Auth host: sva00006acaudv1.dmz.alvestrasza.prod (172.16.51.137)
- Dedicated DB host: sva00006acdbdv1.dmz.alvestrasza.prod
- Database: atlantis_auth, using a dedicated TLS-required account.
- Deploy only a reviewed GitHub revision or release artifact. Verify its SHA-256 before activation; do not run git pull on the server.

## Build and release layout

Build with CMake/Ninja using APPS_BUILD=auth-only, TOOLS_BUILD=none, SCRIPTS=none, and MODULES=none. Install immutable revisions below /srv/atlantiscore/auth-gateway/releases/<commit> and use /srv/atlantiscore/auth-gateway/current as the active symlink. Record the GitHub commit and verified archive SHA-256 in /etc/atlantiscore/auth-gateway/release.env.

## Runtime configuration

Store the active configuration at /etc/atlantiscore/auth-gateway/atlantiscore-auth-gateway.conf (mode 0640, owner root:atlantis). Set BindIP to 172.16.51.137, RealmServerPort to 3724, LogsDir to /var/log/atlantiscore/auth-gateway, and LoginDatabaseInfo for the dedicated atlantis_auth account. Disable automatic database updates after the DB Service has imported the schema. Keep the DB CA and credentials in /etc/atlantiscore/auth-gateway/tls/, never in Git.

## systemd, storage, and firewall

Run atlantiscore-auth-gateway.service as atlantis. Require the /srv/atlantiscore and /var/log/atlantiscore mounts. Use noatime for the application volume and noatime,nodev,nosuid for the log volume.

The gateway listens only on TCP 3724 at 172.16.51.137. Permit this port exclusively from the approved load balancer backends: 172.16.50.2 and 172.16.50.3. Permit SSH only from approved management systems and disable root and password authentication after verifying key-based access.

## Acceptance and next step

Verify that systemd reports the service as active and TCP 172.16.51.137:3724 is listening. The final end-to-end test remains pending until the realmlist entry points to the approved Worldserver or World load balancer endpoint.

See [Production Reference Installation](Production-Reference-Installation) for shared OS, security, and deployment requirements.