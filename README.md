# Unterrichtsfabrik

Ein Setup, mit dem eine Lehrkraft ihren Unterricht für ein Schulhalbjahr gemeinsam mit Claude plant: vom Stoffverteilungsplan über die einzelne Stunde bis zu Material, Lösungen und Präsentation. Die Lehrkraft entscheidet, Claude schlägt vor, begründet und setzt um.

Dieses Repository enthält nur das **Setup**: Regeln, Fachmodule, leere Vorlagen und das Dashboard. Fertige Stunden, Tests, Pläne, Angaben zu Lerngruppen und Verlagsmaterial sind nicht enthalten.

## Die Idee

Die Planung läuft wie in einer kleinen Fabrik durch feste Stationen, und jede Entscheidung bleibt nachvollziehbar.

```
Stundenpaket erstellen → Prüfstation → Freigabe durch die Lehrkraft → Unterricht → Reflexion → Plan anpassen
```

Dabei gelten drei Grundsätze:

1. **Der Ablauf ist für alle Fächer gleich.** Fachspezifisch ist nur ein Fachmodul pro Fach.
2. **Nichts steht doppelt.** Was sich bewegt (Aufgaben, Entscheidungen, Status), steht nur im Dashboard. Regeln stehen nur in den Projektanweisungen, Fachmodule und Profile nur in den Projektdateien. Die Steuerzentrale enthält Aufbau, Termine und Übersichten und verweist auf den Rest.
3. **Aus jeder Rückmeldung wird eine Regel.** So wird das Setup mit jeder Stunde passender.

## Inhalt

| Datei | Wofür |
| --- | --- |
| [`projektanweisungen.md`](projektanweisungen.md) | 90 Regeln für das Claude-Projekt. Das Herzstück. |
| [`steuerzentrale.md`](steuerzentrale.md) | Vorlage für das Nachschlage-Dokument: Aufbau, Lerngruppen, Termine |
| [`klassenorganisation.md`](klassenorganisation.md) | Regeln für Klassenrat, Ausflüge, Newsletter und Nacharbeiten |
| [`fachmodule/`](fachmodule) | Französisch, Gesellschaft, Geographie, Kunst und eine leere Vorlage |
| [`vorlagen/`](vorlagen) | Lerngruppenprofil, Stoffverteilungsplan, Logbuch, Verlaufsplan, interkultureller Kalender |
| [`skills/`](skills) | Abläufe für Claude: Halbjahresplan, Arbeitsplan, Stundenpaket, Materialsichtung, Leistungsnachweis, Prüfstation, Reflexion, Klassenpost, Was ist offen?, Rückblick |
| [`dashboard/`](dashboard) | Übersichtsseite für Aufgaben, Entscheidungen, Lerngruppen und Klassenorganisation, mit Rückgängig-Pfeil |

## So wird es eingerichtet

1. **Projekt anlegen.** Lege in Claude ein Projekt an, zum Beispiel „Unterrichtsfabrik“.
2. **Regeln anpassen.** Ersetze in `projektanweisungen.md` alle Angaben in `[eckigen Klammern]`, streiche, was nicht zu dir passt, und füge den Text in die Anweisungen des Projekts ein.
3. **Grundlagen hochladen.** Dazu gehören Bildungsplan, schulinternes Curriculum, Termine und eigene Beispielblätter. Beachte die Hinweise zu Urheberrecht und Datenschutz unten.
4. **Steuerzentrale und Dashboard anlegen.** Bitte Claude, aus `steuerzentrale.md` ein Dokument und aus `dashboard/index.html` ein Artifact zu machen. Trage beide Links in die Projektanweisungen ein.
5. **Mit einer Lerngruppe beginnen.** Fülle das Lerngruppenprofil aus und lass zuerst den Stoffverteilungsplan entwerfen. Erst nach deiner Freigabe folgt die erste Stunde.
6. **Reflektieren.** Sag Claude nach jeder Stunde kurz, was gut lief und was nicht. Daraus entstehen neue Regeln und Änderungen am Plan.

Weitere Fächer kommen erst dazu, wenn der Ablauf mit der ersten Lerngruppe funktioniert.

## Datenschutz

- Keine Namen, Fotos oder anderen personenbezogenen Daten von Schüler:innen eingeben. Wo es nötig ist, stehen Nummern wie „S07“, und die Zuordnung kennt nur die Lehrkraft.
- Keine Diagnosen oder Gesundheitsangaben, nur Angaben zum Lernstand.
- Kläre vorab, welche Vorgaben deine Schule und dein Bundesland für KI-Werkzeuge machen.
- Lege ausgefüllte Profile, Pläne und Logbücher nicht in ein öffentliches Repository. Die mitgelieferte `.gitignore` schließt typische Ordner und Dateitypen aus, ersetzt aber nicht den eigenen Blick.

## Urheberrecht

Lehrwerke, Lehrkräftefassungen, Arbeitshefte, Klausurvorschläge und gekaufte Materialien sind geschützt und gehören nicht in dieses Repository. Prüfe auch, ob du sie in ein KI-Werkzeug hochladen darfst. Das Setup verweist nur mit Lehrwerk, Seite und Aufgabe darauf. Genannte Produkt- und Verlagsnamen gehören ihren Inhabern, es besteht keine Verbindung zu ihnen.

## Nutzung

Alle Rechte vorbehalten. Dieses Repository steht bewusst unter keiner freien Lizenz: Du kannst es ansehen, für eine Weiterverwendung oder Veröffentlichung brauchst du vorher eine Erlaubnis. Ausnahme: Der Skill `rueckblick` ist angeregt durch `retro` von Matt Pocock, dessen MIT-Lizenz in [`skills/rueckblick/LICENSE-retro.txt`](skills/rueckblick/LICENSE-retro.txt) liegt.

## Stand

Das Setup ist aus der Praxis entstanden und wird weiter erprobt. Didaktische Vorgaben beziehen sich auf Hamburg und müssen für andere Bundesländer angepasst werden.
