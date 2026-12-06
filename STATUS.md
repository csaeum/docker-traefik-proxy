---
name: docker-traefik-proxy-status
description: "Repo ist auf das neue Forgejo umgezogen; CI mit Release-Workflow läuft und dient als Vorlage für die anderen Docker-Stacks"
updated: 2026-12-06
---

## Aktueller Stand — 2026-12-06

**Aktives Issue:** keines
**Nächster Schritt:** Nichts offen; weitere Releases per Tag `vJJJJ-MM-X` (siehe `CICD-Actions.md`).
**Blocker / Offene Fragen:** keine
**Stolperfallen:**
- Der Push-Mirror löscht Branches, die es nur auf GitHub gibt. Dependabot-PRs sind nur Hinweise, Updates immer im Forgejo umsetzen.
- Die Historie wurde am 2026-12-06 neu begonnen; frühere Tags und Releases gibt es nur im alten Repo.

## Offene Themen

### Versionen der CI-Werkzeuge

Gitleaks, Trivy, Semgrep, die Semgrep-Constraints und das Job-Image sind in `.forgejo/` fest eingetragen.

**Warum:** Feste Versionen und Prüfsummen. Dependabot meldet diese Einträge nicht.
**Anwenden:** Von Hand aktualisieren, nur auf mindestens zwei Wochen alte Versionen, Prüfsummen mit anpassen.

## Streng beachten (prüft kein Test)

- `.env` ist ein Template mit Platzhaltern. Echte Zugangsdaten gehören nur in `.env.local` auf dem Server.
- Das Repo bleibt auf GitHub **privat**, solange es nicht ausdrücklich veröffentlicht wird.
