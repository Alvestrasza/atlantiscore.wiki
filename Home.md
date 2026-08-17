# AtlantisCore Installation Guides

- [Production Reference Installation](Production-Reference-Installation)
- [Development DB Service Installation](Development-DB-Service-Installation)
- [Development Auth Gateway Installation](Development-Auth-Gateway-Installation)
- [Development World Server Installation](Development-World-Server-Installation)
- [Local DEV Installation](Home#local-dev-installation)

## Local DEV Installation

This page defines the safe local DEV preparation for AtlantisCore. It is not a production deployment and does not provide evidence for DB HA, Worldserver failover, or cluster operation.

## Prerequisites

- Git, Docker Desktop with Linux containers, and Docker Compose v2
- Node.js 22.13 or newer
- A workspace on a data drive, for example `D:\\dev\\AtlantisCore`
- Lawfully obtained WotLK 3.3.5a client data kept outside Git

WSL2 or an ext-compatible filesystem is recommended for the bind-mounted WotLK development container.

## Repository Set

| Repository | DEV use |
| --- | --- |
| atlantiscore-infrastructure | preparation, runbooks, and operational guardrails |
| atlantiscore-specifications | contracts and acceptance scenarios |
| atlantiscore-core-wotlk | local reference realm and module validation |
| atlantiscore-backend-platform | Management Agent tests and future contracts |
| atlantiscore-frontend-portal | local UI build, lint, and type checks |
| atlantiscore-core-bfa | decision documentation only; no runtime stack |

Start from each repository's `main` baseline and use `dev` for local work. For every WotLK extension, record the exact `Alvestrasza/azerothcore-wotlk` revision in the feature documentation.

## Run the readiness check

From the infrastructure repository:

```powershell
pwsh -File .\scripts\development\Test-AtlantisCoreDevPrerequisites.ps1 `
  -WorkspaceRoot D:\dev\AtlantisCore
```

The check is read-only: it does not start or stop containers and does not modify files.

## Prepare the local WotLK stack

1. In `atlantiscore-core-wotlk`, create a local, untracked Compose override file.
2. Set a dedicated development value for `DOCKER_DB_ROOT_PASSWORD`.
3. Store client data outside Git and configure it through `DOCKER_AC_CLIENT_FOLDER`.
4. Start the local Compose stack only after the client-data procedure is complete.

The local stack consists of one MySQL instance plus auth and world processes. It does not model production HA.

## Validate platform components

Management Agent:

```powershell
Set-Location .\packages\management-agent
npm test
```

Portal:

```powershell
Copy-Item .env.example .env.local
npm install
npm run lint
npm run typecheck
npm run build
npm run dev
```

Every portal integration value must use a local substitute or an explicitly provisioned DEV service. Keep Keycloak and Agent integrations disabled until local mTLS and identity fixtures are specified.

## Security boundaries

- Never commit production secrets, certificates, private keys, database dumps, logs, or client binaries.
- Do not access production Management Agents, system services, or databases from development workstations.
- Public exposure of MySQL, SOAP, Agent, Keycloak, or management endpoints is outside this guide.
- Do not begin BfA runtime work before the upstream core selection is documented.

## Completion criteria

DEV preparation is ready when the readiness check reports no failures, the WotLK revision and module commits are recorded, only local volumes and test credentials are used, portal lint/typecheck/build pass, and Management Agent unit tests run without live-node access.
