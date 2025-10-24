# Kurzanleitung: Code in VS Code holen & als Pull Request (ohne Terminal)

Repository: `Der-Mehlmann/Projektseminar_E-Business`  
(Ziel: Code lokal in Visual Studio Code bearbeiten und eine Pull Request (PR) an das Haupt-Repo senden.)

---

## Variante A
**Benötigt:** GitHub Desktop (kostenlos) und Visual Studio Code (VS Code).

1. **Fork nicht nötig** — direkt am Original-Repo arbeiten (falls du Push-Rechte hast).  
2. **Repo mit GitHub Desktop öffnen**
   - Auf der Repo-Seite auf GitHub oben rechts auf **Code** → **Open with GitHub Desktop** klicken (oder GitHub Desktop öffnen und über *File → Clone repository* das Repo wählen).
3. **Klonen & in VS Code öffnen**
   - In GitHub Desktop auf **Clone** klicken.
   - Nach dem Klonen oben auf **Repository** → **Open in Visual Studio Code** klicken.
4. **Neuen Branch erstellen (in VS Code oder GitHub Desktop)**
   - In GitHub Desktop: Button **Current Branch** → **New Branch**.  
   - Oder in VS Code: in der unteren Leiste auf den Branch-Namen klicken → **Create new branch**.
   - Name z. B. `feature/kurze-beschreibung` oder `fix/typo`.
5. **Änderungen in VS Code vornehmen**
   - Dateien bearbeiten. VS Code zeigt links im Bereich **Source Control** die geänderten Dateien.
6. **Änderungen speichern, committen und pushen (nur Klicks)**
   - In VS Code: Nachricht oben im Source Control Feld eintippen → **Commit** klicken.  
   - In GitHub Desktop: Änderungen auswählen → Commit message eingeben → **Commit to <branch>** → **Push origin**.
7. **Pull Request erstellen**
   - Nach dem Push zeigt GitHub Desktop/VS Code meist eine Taste **Create Pull Request** an.  
   - Alternativ: Repo im Browser öffnen → **Pull requests** → **New pull request** → deinen Branch auswählen → **Create pull request**.
8. **Kurz beschreiben & absenden**
   - PR-Titel + kurze Beschreibung (Was wurde gemacht? Warum?). Dann **Create Pull Request**.

## Kurze PR-Checkliste (für alle)
- ✅ Klarer Branch-Name (`feature/...` / `fix/...`)  
- ✅ Kurzer Commit-Text, der sagt, was geändert wurde  
- ✅ In der PR-Beschreibung: *Was* und *Warum* (1–2 Sätze) 