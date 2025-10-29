# Contributing (Mitarbeit)

Danke für deinen Beitrag! Diese Seite beschreibt, wie du am Code und am Wiki mitarbeitest, inkl. Branch-/Commit-Regeln und PR-Flow.

## Bereiche
- Code: HTML/CSS/JS im Repo
- Wiki: Diese Dokumentation (Seiten bearbeiten/ergänzen)

## Voraussetzungen
- GitHub Account; optional Git
- Editor (VS Code empfohlen)
- Für Codebearbeitung: Siehe [[Code]] für Schritt-für-Schritt (ohne Terminal möglich)

## Wiki bearbeiten
- Direkt im Browser: Tab „Wiki“ → Seite öffnen → „Edit“ → speichern (Commit‑Nachricht nicht vergessen).
- Fortgeschritten: Wiki als Git‑Repo klonen
  - Das Wiki ist ein separates Repo: <repo>.wiki.git
  - Beispiel:
    ```bash
    git clone https://github.com/Der-Mehlmann/Projektseminar_E-Business.wiki.git
    cd Projektseminar_E-Business.wiki
    ```
  - Neue Seite anlegen: Neue .md-Datei erstellen; interne Links via `[[Seitenname]]`.

Bitte halte Seiten konsistent und verlinke verwandte Inhalte (z. B. [[Issues-und-PRs]], [[Labels]], [[Meilensteine]]).

## Branching (Code)
- main ist stabil.
- Feature: `feature/kurzbeschreibung`
- Fix: `fix/kurzbeschreibung`
- Docs: `docs/kurzbeschreibung`

Beispiel:
```bash
git checkout -b docs/labels-guidelines
```

## Commit-Messages
- Kurz halten (optional Beschreibung) -> Ansonsten gern mit Copilot erstellen der macht das gut und verständlich aus Erfahrung
- Beispiele:
  - `feat: add product card`
  - `fix: handle empty cart state`
  - `docs: add labels guidance to wiki`
  - (kann auch auf deutsch sein)

## Pull Requests
- Vorlage nutzen: Siehe [[Issues-und-PRs]]
- Checkliste:
  - Motivation + Was wurde geändert
  - Screenshots für UI
  - Verlinke Issues via „Closes #123“
  - Labels setzen gemäß [[Labels]]
  - Falls relevant, Milestone wählen (siehe [[Meilensteine]])

## Reviews & Zuständigkeiten
- CODEOWNERS: Siehe [[CODEOWNERS]] für Zuständigkeitsbereiche.
- Mindestens 1 Review von jemand anderem (Branchschutz optional aktivieren).
- bei Copilot mindestens ein Review welcher nicht mit Copilot interagiert hat

## Definition of Done
- Akzeptanzkriterien erfüllt
- Keine offenen TODOs
- Relevante Doku im Wiki aktualisiert
- Labels/Milestone korrekt gesetzt
- PR‑Checks grün (falls konfiguriert)

## Lizenz
Beiträge stehen unter der MIT‑Lizenz des Repos.