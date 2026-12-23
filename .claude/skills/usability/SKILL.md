---
name: usability
description: Ansichten der Werkzeuge ruhig und lesbar gestalten – ruhiger Aufbau in Ablauf-Reihenfolge, Diagramme wachsen, das Licht führt; Animationen für Knöpfe, Schalter, Menüs, Suche und Ziehen. Nutzen bei neuen oder geänderten Ansichten, Reiterwechseln, Dashboards, Diagrammen, Knöpfen, Menüs, Lösch-Abfragen oder wenn Maik „zu viel auf einmal“, „unruhig“ oder „Usability“ sagt.
---

# Usability

Maik (21.12.2026): „Ein Switch des Bildschirms ist zu viel Info.“ Eine Ansicht soll sich so aufbauen, wie man sie erfassen soll – eins nach dem anderen. Vorlage: Mockup „Ruhiger Aufbau der Ansichten“ (`/ruhiger-aufbau/index.html` in den Projektdateien), umgesetzt im Produktiv-Dashboard des Arbeitsplatzes (`APAufbau` in `Arbeitsplatz/index.html`) und in den Werkzeugen (gemeinsamer Block `WBAufbau`, siehe unten).

## Die Regeln

1. **Reihenfolge wie im Ablauf.** Zuerst das, woran ich gerade arbeite (Kopf, aktives Issue, Uhr), dann wo ich im Ablauf stehe (Schritte 1–11), dann wer Zeit hat (Auslastung), dann Planung (Woche, BC), zuletzt Notizen und Ideen. In Werkzeugen entsprechend der Kette: L1 → L2 → L3 → L4 → Tests.
2. **Eine Sache zur Zeit.** Kacheln kommen nacheinander, rund 0,15–0,3 s versetzt, je Kachel 0,5–0,8 s. Gesamtaufbau etwa 2,5–3 s. Nur `opacity`, `translate`, `scale`, `filter` animieren (Web Animations API, `fill:'backwards'`), nie `transform` oder `width` überschreiben.
3. **Diagramme wachsen.** Balken fahren von 0 hoch (`scale:'0 1'`, `transform-origin:left`), Zahlen zählen hoch (Ease-out), Ketten und Abläufe bauen Schritt für Schritt auf, Verbindungslinien zuletzt.
4. **Das Licht führt.** Der Begleiter aus Licht (`window.APLicht.setze(modus, ziel)`) fliegt zu dem, was gerade erscheint. Am Ende umkreist er den wichtigsten Punkt und sagt **einen** Satz, worauf es ankommt (z. B. „3 Personen sind diese Woche über 100 % verplant“). Gibt es nichts Wichtiges, sagt er nichts. Führt gerade „Guter Start“ oder die Begrüßung, bleibt das Licht dort.
5. **Nur beim ersten Öffnen.** Einmal je Sitzung und Ansicht (sessionStorage, im Arbeitsplatz `wb-ap-aufbau`, in den Werkzeugen `wb-aufbau-<id>`). Rückkehr zeigt die Ansicht sofort.
6. **Nie im Weg.** Tippen oder eine Taste zeigt sofort alles. Bei „Bewegung reduzieren“ kein Aufbau. Nie von selbst scrollen: Was unterhalb liegt, baut sich erst auf, wenn es ins Bild kommt (IntersectionObserver), und der Schluss-Satz erscheint nur, wenn sein Ziel im Bild ist.
7. **Erst gefüllt, dann zeigen.** Beim Laden warten, bis die Daten gerendert sind (`load` + kurz), vorher die Fläche leer halten statt halbe Kacheln zu zeigen.
8. **Wenig Text.** Ein Satz, kein Absatz. Begriffe wie Maik: Issue, Workitem, BC, FC, L1–L4, SWE.x.

## Bewegung an Bedienelementen

Maik (21.12.2026) zu einer Liste von zehn Website-Animationen: „Lerne diese Button Möglichkeiten und nutze sie wenn es Sinn macht.“ Zum Ausprobieren mit Code: Mockup `/animationen/index.html` in den Projektdateien. Eine Bewegung macht Sinn, wenn sie zeigt, was gerade passiert, woher etwas kommt, oder einen Fehler verhindert. Nur zur Zierde: weglassen.

| Animation | Wann | So |
|---|---|---|
| Halten zum Bestätigen (Hold to confirm) | Löschen und Verwerfen eines einzelnen Eintrags, statt `confirm()` | 1 s halten, Knopf füllt sich rot; Loslassen bricht ab und sagt es. Danach „Rückgängig“, wo es geht |
| Knopf wird Fortschritt (Button to progress) | Datei laden, einlesen, exportieren | Knopf behält seine Breite und nennt den echten Schritt; keine erfundenen Prozente. Ende: ✓ oder der Fehler |
| Markierung gleitet (Tab pill glide) | Umschalter mit 2–5 Werten, z. B. „Produktiv \| Büro“ | Eine Markierung wandert, 0,45 s; Farbe des Ziels |
| Gerüst geht in Inhalt über (Skeleton handoff) | Erstes Laden eines Werkzeugs, wenn es über etwa 0,4 s dauert | Gerüst liegt genau dort, wo der Inhalt erscheint, und blendet zeilenweise über. Ersetzt den leeren Platz aus Regel 7, nie zusätzlich zum ruhigen Aufbau |
| Menü wächst aus dem Knopf (Origin-aware menu) | Jedes Menü an einem Knopf | `transform-origin` auf den Knopf, auf 0,3 s, zu 0,15 s |
| Schalter gibt nach (Toggle squash) | Jeder Schalter (`role="switch"`) | Knauf wird beim Drücken breiter; sonst nichts |
| Suche klappt auf (Search expand) | Nur schmale Leisten und Handy | Fokus springt ins Feld, Esc schließt, mit Text bleibt sie offen. Wo ständig gesucht wird, bleibt das Feld offen |
| Karte neigt sich (Velocity tilt) | Nur während des Ziehens (Workitem, Avatar, Kanban) | Nach Tempo, höchstens 6°, beim Ablegen wieder gerade |
| Füllt sich wie Wasser (Liquid heart) | Nur wenn ein Schritt 1–11 fertig wird | Einmal, 1,3 s, dann Haken; nicht beim erneuten Öffnen |
| Symbol erklärt sein Werkzeug | Nur im Dock: beim Öffnen und nach 0,14 s Verweilen mit der Maus | Einmal, höchstens 0,45 s; Teile mit `sb-`Klassen, `SymbolBewegung(svg)`. Jedes Symbol hat einen eigenen Umriss, der bei 22 px erkennbar ist |
| Knopf folgt der Maus (Magnetic button) | Nicht einsetzen | Unruhig in dichten Ansichten, ohne Wirkung auf dem Tablet |

Gemeinsame Blöcke, wortgleich in allen Dateien, die sie tragen (siehe `gemeinsame-bloecke.md`):

- **`WBHalten(knopf, tun)`** bindet das Halten samt CSS. `WBHalten.in(bereich, auswahl, tun)` für Listen, die neu gezeichnet werden; in React über `ref`. `WBHalten.fragen({titel, text, knoepfe})` ist der Dialog für große Folgen und ersetzt `confirm()`.
- **`WBAufbau({id, flaeche, stufen, balken, gleiten, menues, spaeter})`** im `<head>` jedes Werkzeugs: ruhiger Aufbau in der Reihenfolge von `stufen`, gleitende Markierung in `gleiten`, Menüs aus dem Knopf in `menues`. Neue Kacheln, Umschalter und Menüs dort eintragen. Das Licht führt in den Werkzeugen noch nicht.
- **`WBWeich({ansichten, aus})`** nach `WBAufbau` (seit 23.12.2026, Maik: „Jede Aktion sollte weich und harmonisch übergehen“). Greift von selbst: Neues blendet ein (0,3 s), Geschlossenes blendet aus (0,18 s), Verschobenes gleitet, gewachsene Kacheln rollen auf. In `ansichten` stehen die Knöpfe, die eine ganze Ansicht tauschen; dort blenden alt und neu ineinander. In `aus` stehen Bereiche mit eigener Bewegung. Neue Ansichtswechsel dort eintragen, keine eigene Ein- oder Ausblendung bauen. Beginnt eine eigene große Bewegung, vorher `WBWeich.halt()` rufen.
- **Beginn abwarten:** Bewegungen per Skript erst nach dem ersten gezeichneten Bild starten und nach Bildern weiterzählen (höchstens 34 ms je Bild), nicht nach der Uhr. Sonst verschluckt ein langsames Gerät den Anfang und es ruckt.

Nur im Arbeitsplatz (`Arbeitsplatz/index.html`, Abschnitt „Bewegung an Bedienelementen“) und dort Vorlage: `berWahlGleiten`, `menueUrsprung` mit `.ans-panel`, `fortschritt` in `WBPlan`, `.ger` im Ladeschleier, `pdNeigen`, `pdWasser`. Aufklappende Suche: im Arbeitsplatz keine passende Stelle.

Dabei gilt immer:

- **Höchstens eine Bewegung je Handgriff**, 0,15–0,45 s (Ausnahmen: Halten und Wasser). Die Aktion wirkt sofort und wartet nie auf die Animation.
- **Tastatur und Screenreader:** Halten geht auch mit Enter oder Leertaste; ein Klick ohne Zeiger (`detail === 0`) fragt mit einem zweiten Auslösen nach. Zustände über `aria-pressed`, `aria-expanded`, `role="status"`.
- **Bewegung reduzieren:** alles sofort. Nur die Füllung beim Halten bleibt, weil sie die Zeit anzeigt.
- **Große Folgen brauchen Text:** „Alle Stände löschen“ oder „Bestand durch Sicherung ersetzen“ behalten einen Dialog, der sagt, was verloren geht; der Knopf darin wird gehalten.
- Nur `translate`, `scale`, `opacity` und `clip-path` bewegen. Einzige Ausnahme zu Regel 2: die Breite der gleitenden Markierung.

## Tiefe, Flächen und Farbe

Aus der Prüfung eines Windows-11-Bilds (23.12.2026, Maik wählte „Elemente und Lesbarkeit“). Vorher/Nachher: `/designelemente/index.html` in den Projektdateien.

- **Drei Höhen:** flach (nur Kontur), Kachel (`--shadow`), schwebend (`--shadow-lg`). Je zwei Lagen, eine enge und eine weite. Keine eigenen Schatten erfinden.
- **Ruhende Kacheln sind deckend** mit heller Oberkante (`--pd-flaeche`, `--pd-kante`). Durchscheinendes Glas nur für Schwebendes wie Menüs und Dock.
- **Schichten unter der Dock-Kugel** heißen: Dieses Werkzeug hat Unterpunkte. Nirgends als Schmuck verwenden.
- **Signalfarben nur als Signal.** Rot und Koralle heißen „über 100 %“ oder „Verzug“, nie Dekoration.
- **Schrift in Signalfarbe** nimmt in Hell den dunkleren Ton (`--rot-text`, `--amber-text`, `--teal-text`, in den Werkzeugen auch `--over-text`; im Arbeitsplatz-Skript `pdSchrift`). Mindestkontrast 4,5 : 1, ab 24 px 3 : 1. Vergangenes entsättigen statt durchscheinend machen.
- **Weglassen:** 3D-Symbole, Stoff- und Papiertexturen, schräge Perspektive.

## Vorgehen bei einer Ansicht

1. Ansicht ansehen und die Reihenfolge des Erfassens festlegen (Regel 1). Bei sichtbaren Änderungen erst Mockup zeigen, Maik wählt.
2. Choreografie als Liste von Stufen schreiben: Element, Art (Kachel, Balken, Zahl, Kette), Start, Dauer, Licht-Ziel. Schluss-Satz aus den echten Daten ableiten.
3. Bauen. Im Werkzeug selbst nur, wenn es allein geöffnet ist oder im Arbeitsplatz als Reiter das erste Mal erscheint; das Licht gibt es nur im Arbeitsplatz.
4. Prüfen mit Playwright: Screenshots in Abständen (z. B. 0,3 / 0,9 / 1,7 / 2,6 / 4 s), hell und dunkel, Handy-Breite, mit Beispieldaten und ohne Daten (leere Kacheln), Tippen überspringt, zweites Öffnen ohne Aufbau, keine JS-Fehler.
5. Die gemeinsamen Regeln in `.claude/rules/` gelten weiter (Merge nur nach Maiks „Merge“).
