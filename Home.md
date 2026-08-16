# AtlantisCore DEV Installation

Diese Seite beschreibt die sichere lokale DEV-Vorbereitung für AtlantisCore. Sie ist kein Produktions-Deployment und kein Nachweis für DB-HA, Worldserver-Failover oder Cluster-Betrieb.

## Voraussetzungen

- Git, Docker Desktop mit Linux-Containern und Docker Compose v2
- Node.js 22.13 oder neuer
- Ein Arbeitsbereich auf einem Datenlaufwerk, zum Beispiel `D:\\dev\\AtlantisCore`
- Rechtmäßig bereitgestellte WotLK-3.3.5a-Clientdaten außerhalb von Git

WSL2 oder ein ext-kompatibles Dateisystem wird für den bind-gemounteten WotLK-Entwicklungscontainer empfohlen.

## Repository-Set

| Repository | Verwendung in DEV |
| --- | --- |
| atlantiscore-infrastructure | Vorbereitung, Runbooks und Sicherheitsgrenzen |
| atlantiscore-specifications | Verträge und Akzeptanzszenarien |
| atlantiscore-core-wotlk | lokale Referenzrealm und Modulvalidierung |
| atlantiscore-backend-platform | Management-Agent-Tests und spätere Verträge |
| atlantiscore-frontend-portal | lokaler UI-Build, Lint und Typecheck |
| atlantiscore-core-bfa | nur Entscheidungsdokumentation, kein Runtime-Stack |

Die sechs Repositories werden vom Stand auf `main` aus bezogen. Lokale Arbeit erfolgt auf `dev`. Für jede WotLK-Erweiterung ist die exakte Revision von `Alvestrasza/azerothcore-wotlk` in der Feature-Dokumentation festzuhalten.

## Readiness prüfen

Im Infrastruktur-Repository:

```powershell
pwsh -File .\scripts\development\Test-AtlantisCoreDevPrerequisites.ps1 `
  -WorkspaceRoot D:\dev\AtlantisCore
```

Der Check ist rein lesend: Er startet und beendet keine Container und verändert keine Dateien.

## Lokalen WotLK-Stack vorbereiten

1. Im Repository `atlantiscore-core-wotlk` eine lokale, nicht eingecheckte Compose-Override-Datei anlegen.
2. Einen eigenen Entwicklungswert für `DOCKER_DB_ROOT_PASSWORD` setzen.
3. Clientdaten außerhalb von Git ablegen und über `DOCKER_AC_CLIENT_FOLDER` konfigurieren.
4. Erst nach Abschluss der Clientdaten-Vorbereitung den lokalen Compose-Stack starten.

Der lokale Stack besteht aus einer MySQL-Instanz sowie Auth- und World-Prozess. Er bildet keine Produktions-HA ab.

## Plattformkomponenten prüfen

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

Alle Portal-Integrationswerte müssen lokale Platzhalter oder ausdrücklich eingerichtete DEV-Dienste verwenden. Keycloak- und Agent-Integration bleiben deaktiviert, bis lokale mTLS- und Identitäts-Fixtures spezifiziert sind.

## Sicherheitsgrenzen

- Niemals Produktionsgeheimnisse, Zertifikate, private Schlüssel, Datenbank-Dumps, Logs oder Client-Binaries in Git ablegen.
- Keine produktiven Management Agents, Systemdienste oder Datenbanken von Entwicklerrechnern aus ansprechen.
- Öffentliche Freigaben für MySQL, SOAP, Agent-, Keycloak- oder Management-Endpunkte sind nicht Teil dieser Anleitung.
- BfA beginnt erst nach dokumentierter Auswahl eines Upstream-Cores.

## Abschlusskriterien

Die DEV-Vorbereitung gilt als bereit, wenn der Readiness-Check ohne Fehler durchläuft, die WotLK-Revision und Modul-Commits dokumentiert sind, nur lokale Volumes und Testzugangsdaten verwendet werden, Portal-Lint/Typecheck/Build erfolgreich sind und die Agent-Unit-Tests ohne Live-Zugriff bestehen.