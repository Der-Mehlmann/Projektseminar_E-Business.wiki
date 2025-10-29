# **Work in Progress**

# CODEOWNERS

Dieses Dokument erklärt Zuständigkeiten. CODEOWNERS regelt, wer automatisch als Reviewer vorgeschlagen wird, wenn Dateien in bestimmten Pfaden geändert werden.

Wichtig: GitHub CODEOWNERS gilt für das Code‑Repo, nicht für das Wiki. Wir dokumentieren die Zuständigkeiten hier; die technische Umsetzung im Code‑Repo erfolgt über `.github/CODEOWNERS`.

## Aktuelle Zuständigkeiten (alle Beteiligten)
Standard‑Owner für alles:
```
* @Der-Mehlmann @Richard12434 @linusknauer
```

Feinere Aufteilung (bei Bedarf anpassen/erweitern):
```
# HTML
*.html            @Der-Mehlmann @Richard12434 @linusknauer

# Styles
*.css             @Der-Mehlmann @Richard12434 @linusknauer

# Scripts
*.js              @Der-Mehlmann @Richard12434 @linusknauer

# Assets
resources/**      @Der-Mehlmann @Richard12434 @linusknauer
```

Hinweise:
- Reihenfolge zählt: spezifische Regeln vor generischen (top‑down).
- Mehrere Owner pro Zeile möglich: `@user1 @user2`
- Teams sind möglich: `@org/team`

Wenn weitere Mitwirkende hinzukommen: Handles hier ergänzen und (optional) auch in `.github/CODEOWNERS` im Code‑Repo aktualisieren.