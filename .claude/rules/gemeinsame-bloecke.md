# Gemeinsame Blöcke und Datenaustausch

> Gleiche Datei in allen Werkzeug-Repos. Wer sie ändert, ändert sie überall gleich.

## Bauweise

- Jedes Werkzeug ist **eine einzelne HTML-Datei** auf GitHub Pages (`maikunverricht.github.io/<Repo>/`), ohne Build und ohne Server. Kein Framework, keine Abhängigkeiten nachladen; CSP-Meta im Kopf beachten (`connect-src`).
- Werkzeuge reden nur über `localStorage`/`IndexedDB` derselben Herkunft und `postMessage` mit dem Arbeitsplatz. Daten bleiben lokal.

## Gemeinsame Blöcke

Diese Blöcke stehen wortgleich in mehreren Dateien, zwischen Kommentar-Markern `<Name>-Start` / `<Name>-Ende`. Eine Änderung an einem Block gehört in **alle** Dateien, die ihn tragen, im selben Durchgang (je Repo ein PR):

| Block | Zweck |
|---|---|
| `WBBeispiel` | Band „Beispieldaten“ (siehe `beispielmodus.md`) |
| `WBMarke` | Prozessleiste ①–⑪, folgt dem aktiven Issue (`wb-aktiver-auftrag`) |
| `WBTor` / `WBLizenz` | Lizenzprüfung (signiert, `wb-lizenz`); ohne Lizenz kein Speichern |
| `WBZeit` | Zeit-Uhr, Eingang `wb-zeit-eingang` an die Zeiterfassung |
| `WBBefund` | ⚑ am Befund → Notiz (`wb-schnellnotizen`) oder Workitem-Vormerkung (`wb-produktiv-zuordnung` mit `befund`) |
| `WBDockUnterpunkte` | Ansichten als Unterpunkte im Dock des Arbeitsplatzes (`window.wbUnterpunkte`) |
| `WBAblage` | Teilen über Ablage-Ordner (`wb-ablage`, `wb-ablage-cfg`) |
| `WBGedaechtnis` | Issue-Gedächtnis, IndexedDB `wb-gedaechtnis` |
| `WBHalten` | Halten zum Bestätigen und Dialog für große Folgen, statt `confirm()` (Skill `usability`) |
| `WBAufbau` | Ruhiger Aufbau, gleitende Markierung, Menüs aus dem Knopf; Aufruf mit den Auswahlen des Werkzeugs darunter |
| `WBWeich` | Jede Aktion geht weich über: Öffnen, Schließen, Verschieben, Ansichtswechsel (Skill `usability`); auch im Arbeitsplatz |

## Im Arbeitsplatz eingebettet

- Der Arbeitsplatz lädt jedes Werkzeug mit `?im=arbeitsplatz`. Das Werkzeug setzt dann `html.im-ap`, zeigt **keine eigene Kopfzeile** (Marke, Uhr, Hell/Dunkel, Freischalten, Werkbank aus) und folgt `wb-theme` per `storage`-Event.
- **Kein großer Titel im Inhalt**: Der Name steht schon in der Kopfzeile, allein wie im Arbeitsplatz. Die `h1` bleibt nur für Vorleseprogramme (`.nur-vorlesen`). Sätze, die etwas aussagen („2 offene Fragen“), dürfen groß stehen.
- Allein geöffnet bleibt alles wie bisher. Jede Änderung in beiden Fällen prüfen.
- Neue Werkzeuge ziehen dieses Muster nach.

## Lesekopien und Eingänge (Auswahl)

| Schlüssel | schreibt | liest |
|---|---|---|
| `wb-kapazitaetenplaner-auftraege`, `wb-kapa-bc`, `wb-kapa-woche`, `wb-kapa-stand` | KapazitätenPlaner | alle |
| `wb-aktiver-auftrag` | Arbeitsplatz (Uhr) | alle |
| `wb-anforderungsbuch-data` | Anforderungsbuch (FE/CC ergänzen `fn` sofort) | SP, FE, CC, TCM, KP |
| `wb-anf-fn`, `wb-anf-neu`, `wb-anf-zeige` | FE, CC, Schaltplan | Anforderungsbuch |
| `wb-schaltplan-data`, `wb-wirkkette-ergebnis`, `sp-sysif` | Schaltplan | Anf, FE, TCM, CC |
| `wb-sif-neu`, `sp-rq-zeige` | Anforderungsbuch | Schaltplan |
| `wb-funktionsentwurf-stand` | Funktionsentwurf | CC, KP |
| `wb-codecompare-stand` | CodeCompare | TCM, KP |
| `wb-testcasemanager-data`, `-stand` | TestcaseManager | KP (SWE.4–6), AP |
| `wb-produktiv-zuordnung` | AP, Anf, TCM | KP legt Workitems an |
| `wb-zeit-eingang` | AP, alle mit WBZeit | Zeiterfassung (`zeit.html`) |
| `ptool_*` | KapazitätenPlaner / Zeiterfassung | nur lesen |

Neuen Schlüssel einführen: Präfix `wb-<werkzeug>-…`, Form im PR beschreiben, Leser im selben Durchgang nachziehen.
