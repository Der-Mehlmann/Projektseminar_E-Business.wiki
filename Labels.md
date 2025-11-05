# Labels

Ein einheitliches Label‑Set beschleunigt Triage, Priorisierung und Suche.

## Empfohlene Labels
| Label | Farbe | Beschreibung |
| :--- | :--- | :--- |
| `Status: To Do` | `#1d76db` | Confirmed issue, ready to be worked on. |
| `Status: In Progress` | `#f8c31b` | Someone is actively working on this. |
| `Status: Waiting for Review` | `#d93f0b` | Code is complete and waiting for review. |
| `Status: Blocked` | `#000000` | Cannot be continued; waiting on dependencies. |
| `Type: Bug` | `#d73a4a` | A bug or error in the application. |
| `Type: Feature` | `#0075ca` | A completely new feature. |
| `Type: Enhancement` | `#a2eeef` | An improvement to an existing feature. |
| `Type: Documentation` | `#c2e0c6` | Relates to the README or other documents. |
| `Type: Refactor` | `#8E44AD` | Code cleanup without changing behavior. |
| `Type: Design` | `#d876e3` | Relates to UI/UX design or visual aspects. |
| `Type: Test` | `#fef2c0` | Adding or adjusting tests. |
| `Type: Discussion` | `#f9d0c4` | Ideas, brainstorming, or clarification needed. |
| `Priority: High` | `#b60205` | Urgent, needs to be addressed next. |
| `Priority: Medium` | `#fbca04` | Standard urgency. |
| `Priority: Low` | `#c2e0c6` | Low urgency, "Nice-to-have". |
| `Resolution: Done` | `#0e8a16` | Successfully implemented and completed. |
| `Resolution: Duplicate` | `#cfd3d7` | This issue already exists elsewhere. |
| `Resolution: Wontfix` | `#ffffff` | Will not be fixed or addressed. |
| `Resolution: Invalid` | `#e4e669` | The report is invalid or not reproducible. |

Farben sind Hex‑Codes.

## Triage‑Workflow
1. Eingang sichten
2. Mindestens ein `type:*` vergeben
3. Priorität setzen (`priority:*`)
4. Optional und/oder `status:*`
5. Falls blockiert → `blocked`
6. Milestone zuordnen (siehe [[Meilensteine]])

## Tipps
- In PRs Labels spiegeln den Änderungstyp (z. B. `type:feature`).


# **IN WORK**