<!-- CICD-Actions.md - Traefik - START -->
# CI/CD – Traefik Stack

Self-hosted Forgejo, möglichst ohne externe Actions (Runner-Abhängigkeiten gering halten).
Pipeline nur als echtes Gate – kein Job-Theater.

## Pipeline (`.forgejo/workflows/ci.yml`)

Läuft bei jedem Push, bei Pull Requests auf `main` und bei Release-Tags. Checkout per
`git clone` (kein `uses:`).

- **`security`:** Gitleaks (komplette Historie), Trivy und Semgrep mit festen Versionen und
  Prüfsummen. Fehlalarme nur gezielt ausnehmen, mit Begründung (siehe `AI-Rules-MD` → `git.md`).
- **`validate`:** `docker compose config -q` (ohne Docker-Daemon) und `yamllint` (relaxed).
- **`release`:** nur bei einem Tag `vJJJJ-MM-X` und erst nach grünem `security` und `validate`.
  Baut ein Deploy-ZIP (`docker-compose.yml`, `.env`, `README.md`, `Projekt.md`, `LICENSE`,
  `configs/`) und legt ein **Forgejo-Release** an. Die Release-Notes erzeugt
  `.forgejo/scripts/release-notes.sh` aus den Conventional-Commits seit dem vorigen Release-Tag
  (Neu, Behoben, Abhängigkeiten und Images, Weitere Änderungen).

## GitHub (zweite Prüfstufe)

`.github/workflows/release.yml` läuft nur bei Release-Tags (CodeQL, nur bei öffentlichem Repo).
`.github/dependabot.yml` meldet neue Images (`docker-compose`) und Action-Versionen. Dependabot-PRs
sind nur Hinweise, Updates setzt du auf Forgejo um (der Push-Mirror löscht GitHub-Branches).

## Secrets / Variablen

Keine eigenen nötig. `secrets.GITHUB_TOKEN` stellt Forgejo automatisch bereit (Checkout und Release).

## Release auslösen

Nach dem Merge in `main`:

```bash
git fetch --tags
git tag --list "v$(date +%Y-%m)-*" --sort=-version:refname
git tag -a v2026-12-2 -m "Release v2026-12-2"
git push origin v2026-12-2
```

Die Nummer am Ende zählt die Releases im Monat und beginnt jeden Monat neu bei 1.

## Hinweis

Vor jedem Push die Jobs lokal 1:1 nachstellen – nicht „blind" pushen und testen.
<!-- CICD-Actions.md - Traefik - ENDE -->
