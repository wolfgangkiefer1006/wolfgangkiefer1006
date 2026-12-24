# AGENTS.md – Profil-Repo

<!-- brain:kern:start -->
## Kern (aus Repo `brain`, nicht hier bearbeiten)

_Wird von `brain/werkzeuge/brain_sync.py` geschrieben. Änderungen nur in `brain/kern/AGENTS.md`._

### Zusammenarbeit
- Kommunikation auf Deutsch, in der Du-Form. Rückfragen als Auswahl (Multiple Choice, mit Empfehlung).
- **Anforderungen zuerst sammeln und klären** – nichts umsetzen, committen oder pushen, bis das „Go“ kommt.
- **„Go“ heißt umsetzen UND veröffentlichen** (Zweig, Tests, Doku, Merge nach `main`, Release-Lauf überwachen) –
  ohne zweite Freigabe. Die Auswahl einer Option ist kein Go. Auch Korrekturen an gerade Veröffentlichtem brauchen
  ein eigenes Go.
- Immer auf einem eigenen Zweig arbeiten; nach `main` erst nach Freigabe. Ein Push auf `main` mit geänderter
  `VERSION` veröffentlicht in vielen Repos automatisch.

### Versionen
- Zu jeder Version: `VERSION`, `CHANGELOG.md` und `README.md` anpassen (plus was das Repo zusätzlich verlangt).
- Hat die `.brain.yml` ein `anwendung:`: bei Anlage und vor jeder Version `k42_sync.py --check` (Design Kit + brain);
  Neues auflisten, Pflicht einarbeiten, Offenes fragen, Ergebnis ins CHANGELOG, dann `k42_sync.py` (Skill `k42-skill-app-profil`).

### Daten und Geheimnisse
- Keine echten Personen, Domains, IPs, Ports, Seriennummern in Doku, Tests und Screenshots – Platzhalter
  (`example.com`, `192.0.2.x`) bzw. Demo-Daten.
- Schlüssel, Tokens, Passwörter gehören niemals ins Repository, in Logs oder Chats.

### Wissen
- Das Gedächtnis liegt **nur in den Repos**, nichts lokal. Was ein Repo braucht, steht in seiner `AGENTS.md`
  (`CLAUDE.md` bindet sie mit `@AGENTS.md` ein); gemeinsame Themen liegen im Repo `brain`.
- AGENTS.md knapp halten: sie sagt, **wo** Wissen steht (z. B. „bei Änderungen an X lies `docs/…`“), nicht alles selbst.
- Neue Entscheidungen, Schnittstellen und Regeln im Repo festhalten und committen. Verbindlich ist der Stand im Repo.
- Wissen, das mehr als ein Repo braucht, gehört als Thema nach `brain/themen/` – nicht kopieren.

### Themen und Ausnahmen (`.brain.yml`)
- Welche Themen ein Repo nutzt, steht in seiner `.brain.yml` (Aufbau: `brain/docs/brain-yml.md`).
- **Fehlt dort ein Eintrag zu einem Thema mit Voreinstellung `fragen`** und die Aufgabe berührt das Thema: einmal
  fragen (an / aus mit Begründung / eigenes Wissen), Antwort in `.brain.yml` eintragen und committen. Danach nicht
  erneut fragen. Ohne Antwortmöglichkeit (automatischer Lauf) gilt die Voreinstellung `ohne_antwort`.
- Themen mit `an` sind Pflicht: vor passender Arbeit den Skill bzw. die Themen-Datei laden.
- Aufträge an Sub-Agents nach Skill `k42-skill-app-subagenten`.
<!-- brain:kern:ende -->

<!-- brain:themen:start -->
## Themen (aus `.brain.yml`, nicht hier bearbeiten)

- Corporate Design KIEFER42.de: gilt hier nicht – Keine Gestaltung im Repo
- Apple-Plattform (Bedienung und Verhalten): noch nicht festgelegt (Voreinstellung `fragen`, ohne Antwort `aus`) – siehe Kern, Abschnitt „Themen und Ausnahmen“.
- Sub-Agents (Aufträge, Rückmeldung, Abnahme): noch nicht festgelegt (Voreinstellung `fragen`, ohne Antwort `an`) – siehe Kern, Abschnitt „Themen und Ausnahmen“.
- Anwendungsprofil (Art, allgemeine Funktionen, Designverwaltung): noch nicht festgelegt (Voreinstellung `fragen`, ohne Antwort `an`) – siehe Kern, Abschnitt „Themen und Ausnahmen“.
<!-- brain:themen:ende -->


## Projekt

GitHub-Profilseite: `README.md` erscheint öffentlich auf der Profilseite. **Öffentlich**, auf Englisch.

## Regeln des Projekts
- Nur `README.md` ist sichtbarer Inhalt; kurz halten, Links auf öffentliche Projekte (z. B. omada-inside).
- Keine privaten Repos, Kunden, Server oder Kontaktdaten nennen.
