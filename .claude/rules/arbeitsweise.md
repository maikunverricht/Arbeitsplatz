# Arbeitsweise mit Maik

> Gleiche Datei in allen Werkzeug-Repos. Wer sie ändert, ändert sie überall gleich.

## Freigabe und Merge

- Jede Änderung als **eigener Branch und PR je Repo**. Betrifft sie mehrere Werkzeuge, je Repo ein PR im selben Durchgang, in der Beschreibung gegenseitig verlinkt.
- **Gemergt wird erst nach Maiks ausdrücklichem „Merge“.** Ein „Ja“, „passt“ oder „Fortsetzen“ gibt den Bau frei, nicht den Merge.
- Größere oder sichtbare Änderungen: erst Ist-Stand und Mockup zeigen, Maik wählt, dann bauen. Kleine Fehlerbehebungen direkt.
- Unklare Regel: die wahrscheinlichste Lesart bauen, im PR sagen, welche.

## Sprache und Oberfläche

- Oberfläche, Kommentare, Commits und PRs auf **Deutsch**, in Maiks Begriffen (Issue, Workitem, BC, FC, L1–L4, SWE.x).
- Wenig Text in der Oberfläche, kompakt. Übergänge ruhig, nicht ruckartig. Hell und Dunkel prüfen, Handy-Breite prüfen.
- Keine zweite Nummerierung neben den Schritten 1–11 (siehe `werkzeugkette.md`).

## Prüfen vor dem PR

- Lokal mit Playwright (Chromium ist vorinstalliert): alle beteiligten Repos klonen, `maikunverricht.github.io/<Repo>/` per `page.route` auf die Klone umleiten.
- Lizenz für Tests: in einer **Kopie** den Schlüssel `PUB_B64` durch einen eigenen ersetzen oder `lizenzIds` auf `{alle:true}` patchen. Nie im Repo.
- Beide Fälle prüfen: allein geöffnet und im Arbeitsplatz (`?im=arbeitsplatz`), mit Beispieldaten und mit echten Daten.
- Screenshots von vorher/nachher an den PR bzw. in die Antwort.

## Versionen

- KapazitätenPlaner (`index.html`, `zeit.html`) führt `CHANGELOG.md`: neue Version vX.Y.0 oben, Eintrag endet mit „(Maik)“. Version im Code mitziehen. Bei parallelen PRs die nächste freie Nummer nehmen.
- Andere Repos: README nur anpassen, wenn sich etwas Sichtbares ändert.
