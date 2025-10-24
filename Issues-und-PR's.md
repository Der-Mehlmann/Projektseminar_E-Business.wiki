# Issues und Pull Requests: So nutzt ihr die vorhandenen Templates


## Kurzüberblick
- Issue-Templates führen euch durch die wichtigsten Felder (z. B. Repro-Schritte, Erwartung, Browser).
- PR-Templates sorgen für konsistente Beschreibungen (Motivation, Testplan, Checkliste).
- Pflichtfelder sind mit einem Stern markiert. Ohne sie könnt ihr nicht absenden.
- Screenshots, Logs und Links könnt ihr einfach per Drag & Drop oder Copy & Paste einfügen.

---

## Issues mit Templates erstellen

1) Navigiert zu „Issues“ → „New issue“.
2) Wählt das passende Template:
   - Bug melden
   - Feature Request
3) Füllt die Formularfelder aus:
   - Kontext/Seite: Wo tritt es auf?
   - Schritte zur Reproduktion: 1) … 2) … 3) …
   - Erwartetes vs. tatsächliches Verhalten
   - Schweregrad/Priorität (Dropdown)
   - Browser/Umgebung (z. B. Chrome, iOS, Gerät)
   - Checkliste abhaken (z. B. „Duplikate geprüft“)
4) Anhänge hinzufügen:
   - Screenshots, Fehlertexte, Konsole/Netzwerk-Logs
5) Issue abschicken:
   - Labels werden ggf. automatisch gesetzt.
   - Bei Bedarf könnt ihr noch Assignees/Labels ergänzen.

Tipps:
- Packt relevante URLs und ggf. Beispiel-Daten direkt ins Issue.
- Verlinkt verwandte Issues mit „#Nummer“.

---

## Pull Requests mit Templates erstellen

1) Erstellt/updated euren Feature- oder Fix-Branch und pusht ihn.
2) Klickt auf „Compare & pull request“ oder „New pull request“.
3) Template nutzen
4) Beschreibung ausfüllen:
   - Kurzbeschreibung: Was ändert der PR?
   - Motivation & Kontext: Warum ist das nötig? (am besten mit Issue-Verweis)
   - Änderungstyp (Bugfix/Feature/Refactoring/Doku)
   - Testplan: Wie getestet? Schritte, Screenshots/GIFs
   - Checkliste abhaken (Tests, Doku, Breaking Changes)
   - Verlinkt Issues mit Schlüsselwörtern, z. B. „Closes #123“ (Issue wird beim Merge automatisch geschlossen)
5) Optional:
   - Reviewer vorschlagen, Labels/Assignees setzen
   - Als Entwurf markieren („Convert to draft“), wenn noch Work-in-Progress
6) PR erstellen und auf Feedback reagieren:
   - Review-Kommentare abarbeiten, ggf. nachpushen
   - Statuschecks prüfen

Hinweise:
- Das PR-Template kommt immer aus dem Ziel-Repository (Base), nicht aus eurem Fork.
- PR-Templates können keine Labels oder Assignees automatisch setzen.

---

## Best Practices (knapp)
- Issues:
  - Repro-Steps, Erwartung vs. Ist, Severity – immer ausfüllen.
  - Logs/Screenshots sparen Zeit.
- PRs:
  - Aussagekräftiger Titel und klare Motivation.
  - Testschritte, die Reviewer leicht nachstellen können.
  - „Closes #…“ verwenden, um Issues sauber zu schließen.
  - Checkliste ernst nehmen (Tests/Doku).

---

## Häufige Fragen
- Ich sehe kein Template?
  - Stellt sicher, dass ihr im richtigen Reiter seid („New issue“ bzw. „New pull request“).
  - Bei PRs: Das Template wird in der Beschreibung sichtbar; ggf. „Choose a template“ klicken.

Bei Fragen meldet euch.