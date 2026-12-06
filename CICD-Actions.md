<!-- CICD-Actions.md - Traefik - START -->
# CI/CD – Traefik Stack

Self-hosted Forgejo, moeglichst ohne externe Actions (Runner-Abhaengigkeiten gering halten).
Pipeline nur als echtes Gate – kein Job-Theater.

## Sinnvolle Checks fuer diesen Stack

- **Compose-Validierung:** `docker compose config -q`
  (prueft Syntax + dass alle `.env`-Variablen aufgeloest werden)
- **YAML-Lint:** `yamllint configs/ docker-compose.yml`
- **Secret-Scan:** sicherstellen, dass keine echten Secrets committet werden
  (`.env` darf nur Platzhalter `CHANGE_ME` / `example.com` enthalten)

## Pipeline (`.forgejo/workflows/ci.yml`)

Runner-Label: `ubuntu-latest`. **Ganz ohne externe Actions** – Checkout per `git clone` (kein
`uses:`, vermeidet die Action-Cache-Abhängigkeit des Runners); Compose-Tool: bevorzugt das **docker compose v2** des Runners (das `ubuntu-latest`-Image muss es
mitbringen – hier `catthehacker/ubuntu:act-latest`; nötig für v2-only-Keys wie `dockerfile_inline`),
sonst apt `docker-compose-v2`, sonst apt `docker-compose` (v1). **Kein** 64-MB-github-Download mehr.
`yamllint` über apt, `gitleaks` als gepinnte Binär-Datei.

- **Job `validate`** – läuft bei jedem Push/PR auf `main` und bei jedem Tag:
  `docker compose config -q` (daemon-frei) + `yamllint` (relaxed) + `gitleaks dir .`
  (scannt nur den Working-Tree, nicht die Historie – Alt-Secrets brechen das Gate sonst dauerhaft).
- **Job `release`** – nur bei Tag `v*` (z. B. `v1.1`):
  baut ein schlankes Deploy-ZIP (nur `docker-compose.yml`, `.env`, `README.md`, `Projekt.md`,
  `configs/` – ohne `volumes/`, `logs/`, `.git`, `.idea`, Meta-Dateien) und hängt es an ein
  Forgejo-Release **und** – als Backup – an ein Codeberg-Release.

## Spiegelung nach Codeberg

Die Spiegelung von Code (`main`) + Tags nach Codeberg läuft über den eigenen Job **`mirror`**
in der Pipeline – **test-gegated**: er hat `needs: validate` und startet erst, wenn die Checks
grün sind. Ein fehlerhafter Commit wird also **nicht** gespiegelt.

- **Trigger:** nur bei Push-Events (`github.event_name == 'push'`), nicht bei PRs.
- **Auth:** `oauth2:<CODEBERG_TOKEN>` im Push-URL → der Pfad-Owner (Org `Docker-Stacks`) darf
  vom Token-Besitzer abweichen.
- **Refs:** `HEAD:refs/heads/main` + `refs/tags/*:refs/tags/*` (voll qualifiziert, funktioniert
  auch bei noch leerem Ziel-Repo).
- Das Ziel-Repo wird bei Bedarf idempotent angelegt (Org- bzw. User-Endpunkt der Codeberg-API).

> **Wichtig:** Forgejos eingebauten **Push-Mirror** (Repo → Einstellungen → Spiegeleinstellungen)
> hierfür **nicht** zusätzlich aktivieren – sonst wird doppelt (und ungegated) gespiegelt.

Der `mirror`-Job spiegelt nur Git-Refs (Commits/Branches/Tags), **keine** Releases/ZIP-Assets
(die liegen in Gitea/Forgejo in der DB, nicht im Git). Das Deploy-ZIP wird deshalb separat vom
`release`-Job zusätzlich nach Codeberg geladen: Er pusht den Tag, aktiviert am Codeberg-Repo bei
Bedarf die **Releases-Unit** (`has_releases`) und hängt das ZIP idempotent an ein Codeberg-Release.
Dafür braucht der `CODEBERG_TOKEN` den Scope **`write:repository`**. Alle Codeberg-Pushes und
-API-Aufrufe sind gegen transiente **502/504** mit Retry (Backoff) abgesichert.

## Benötigte Secrets / Variablen (Repo- oder Org-Ebene)

- `secrets.GITHUB_TOKEN` – wird von Forgejo automatisch bereitgestellt (Forgejo-Release + Checkout).
- `secrets.CODEBERG_TOKEN` – Codeberg Access-Token mit Scope `write:repository` (Spiegelung im `mirror`-Job **und** Codeberg-Release/ZIP im `release`-Job).
- `vars.CODEBERG_USER` – Codeberg-Owner = Org/Benutzer (hier `Docker-Stacks`).
- `vars.CODEBERG_REPO` – *optional*: abweichender Repo-Name auf Codeberg (Override).

Fehlen `CODEBERG_TOKEN` / `CODEBERG_USER`, überspringt der `mirror`-Job sich selbst – die
Pipeline bleibt grün.

## Release auslösen

```bash
git tag v1.1
git push origin v1.1
```

## Hinweis

Vor jedem Push die Jobs lokal 1:1 nachstellen – nicht „blind" pushen und testen.
<!-- CICD-Actions.md - Traefik - ENDE -->
