# Arbeitsplatz

> Gemeinsame Regeln aller Werkzeuge stehen in `.claude/rules/` (Kette L1–L4, Schritte 1–11, gemeinsame Blöcke, Beispielmodus, Arbeitsweise). Werkzeug mit Maik durchgehen: Skill `werkzeug-durchgehen`. Ruhiger Aufbau und Lesbarkeit: Skill `usability`.

## Was es ist

Startseite der Werkzeugkette (`index.html`, eine Datei, GitHub Pages). Bereiche oben „Produktiv | Büro · Dashboard“; jedes Werkzeug ist ein Reiter im Dock (iframe mit `?im=arbeitsplatz`). Die Werkzeuge liegen in eigenen Repos: KapazitaetenPlaner (inkl. Zeiterfassung `zeit.html`), Anforderungsbuch, Schaltplan, Funktionsentwurf, CodeCompare, TestcaseManager, Auswertung, NoteOS, IdeaHub, Belegungsplan.

## Wichtige Stellen in `index.html`

- `VF_SCHRITTE`: die Schritte 1–11 des Produktiv-Dashboards, einzige gültige Nummerierung.
- Erklärreiter „Ablauf“ (`s-ablauf`, `EA_PHASEN`/`EA_MIT`): Phasen A–E; bei Änderungen an Werkzeugen mitpflegen.
- Tour im Reiter „Ablauf“ (`EA_TOUR`, `eaTour`, Bilder in `tour/`): Anleitung mit allen Funktionen je Werkzeug, auch den versteckten. Neue oder geänderte Funktion: Punkt (Titel, Text, Stelle `r`) ergänzen und das Bild hell und dunkel neu aufnehmen (1425 × 900, mit Beispieldaten).
- Uhr im Dashboard (`WBZeit.einbetten`), Stopp mit Workitem → `wb-zeit-eingang`; aktives Issue → `wb-aktiver-auftrag`.
- Unterpunkte am Dock (Modul `UP`, Wasserfeld): Werkzeuge mit `unterpunkte:true` liefern `window.wbUnterpunkte` {liste, zeige, tafel, daten, datenTun}.
- Avatar-Vormerkungen → `wb-produktiv-zuordnung`, der KapazitätenPlaner legt Workitems an.
- „Kann starten“ (`APFrei`): liest `frei` aus der Lesekopie des KapazitätenPlaners, markiert das Workitem im Ablauf, das Licht sagt es mit „Auf die Uhr“. Eigene Workitems, der Product Owner (Rolle `po`) alle.
- `APBeispiel`: Demo-Lesekopien per `getItem`-Overlay, solange keine echte Planungsdatei geladen ist.
- Dock-Reihenfolge/Farben: `wb-arbeitsplatz-dock-reihe` / `-dock-farben`; Reiterwechsel per `zuSlide` (Seite fließt in die Dock-Kugel).

## Maiks Vorlieben hier

- Werkzeuge bekommen die volle Breite und maximale Höhe; Navigation und Fußzeile schmal und mittig.
- Kein Werkzeug zeigt im Arbeitsplatz eine eigene Kopfzeile.
- Übergänge ruhig (Reiterwechsel 1,5 s, Kacheln blenden nacheinander ein).
- Produktiv baut sich beim ersten Öffnen der Sitzung in Ablauf-Reihenfolge auf (`APAufbau`, sessionStorage `wb-ap-aufbau`), das Licht (`window.APLicht`) führt und sagt am Ende einen Satz.

## Immer

- Gemergt wird erst nach Maiks ausdrücklichem „Merge“.
- Allein geöffnet und im Arbeitsplatz (`?im=arbeitsplatz`) prüfen, mit Beispieldaten und mit echten Daten.
