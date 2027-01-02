# Dashboard

Eine einzelne HTML-Seite für Phasen, Aufgaben, Entscheidungen, Lerngruppen und Klassenorganisation. Sie ist für Claude Artifacts gebaut: Die Daten liegen in der Datenbank des Artifacts, nicht in der Datei. Lokal im Browser geöffnet zeigt die Seite deshalb keine Daten an.

## Einrichten

Gib Claude `index.html` und diese Datei und schreibe dazu:

> Veröffentliche diese Seite als Artifact mit Datenbank und trage die Startdaten ein.

Ersetze danach in `index.html` den Platzhalter `STEUERZENTRALE_LINK` durch den Link zu deiner Steuerzentrale.

## Datenfelder

| Sammlung | Felder |
| --- | --- |
| `phases` | `order`, `name`, `status` (Offen, In Arbeit, Wartet auf Lehrkraft, Erledigt) |
| `tasks` | `who` (lehrkraft oder claude), `text`, `done`, `order`; für Unterricht zusätzlich `group` (Id der Lerngruppe), `date` (Tag der Stunde, JJJJ-MM-TT), `lesson` (z. B. „Stunde 4“); `doneAt` (Zeitpunkt des Abhakens, setzt die Seite selbst) |
| `decisions` | `question`, `options`, `decision`, `order` |
| `groups` | `name`, `subject`, `levels`, `book`, `planUrl`, `logUrl`, `pilot`, `order` |
| `links` | `name`, `where`, `url`, `order` |
| `klasse` | `area` (klassenrat, ausflug, nacharbeit, newsletter), `text`, `due` (JJJJ-MM-TT), `done`, `order` |
| `meta/info` | `updated`, `next` |

## Startdaten

[`startdaten.json`](startdaten.json) enthält die fünf Phasen und erfundene Beispieleinträge zum Überschreiben.
