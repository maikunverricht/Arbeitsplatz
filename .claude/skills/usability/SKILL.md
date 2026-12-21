---
name: usability
description: Ansichten der Werkzeuge ruhig und lesbar gestalten – ruhiger Aufbau in Ablauf-Reihenfolge, Diagramme wachsen, das Licht führt. Nutzen bei neuen oder geänderten Ansichten, Reiterwechseln, Dashboards, Diagrammen oder wenn Maik „zu viel auf einmal“, „unruhig“ oder „Usability“ sagt.
---

# Usability

Maik (21.12.2026): „Ein Switch des Bildschirms ist zu viel Info.“ Eine Ansicht soll sich so aufbauen, wie man sie erfassen soll – eins nach dem anderen. Vorlage: Mockup „Ruhiger Aufbau der Ansichten“ (`/ruhiger-aufbau/index.html` in den Projektdateien), umgesetzt zuerst im Produktiv-Dashboard (`APAufbau` in `index.html`).

## Die Regeln

1. **Reihenfolge wie im Ablauf.** Zuerst das, woran ich gerade arbeite (Kopf, aktives Issue, Uhr), dann wo ich im Ablauf stehe (Schritte 1–11), dann wer Zeit hat (Auslastung), dann Planung (Woche, BC), zuletzt Notizen und Ideen. In Werkzeugen entsprechend der Kette: L1 → L2 → L3 → L4 → Tests.
2. **Eine Sache zur Zeit.** Kacheln kommen nacheinander, rund 0,15–0,3 s versetzt, je Kachel 0,5–0,8 s. Gesamtaufbau etwa 2,5–3 s. Nur `opacity`, `translate`, `scale`, `filter` animieren (Web Animations API, `fill:'backwards'`), nie `transform` oder `width` überschreiben.
3. **Diagramme wachsen.** Balken fahren von 0 hoch (`scale:'0 1'`, `transform-origin:left`), Zahlen zählen hoch (Ease-out), Ketten und Abläufe bauen Schritt für Schritt auf, Verbindungslinien zuletzt.
4. **Das Licht führt.** Der Begleiter aus Licht (`window.APLicht.setze(modus, ziel)`) fliegt zu dem, was gerade erscheint. Am Ende umkreist er den wichtigsten Punkt und sagt **einen** Satz, worauf es ankommt (z. B. „3 Personen sind diese Woche über 100 % verplant“). Gibt es nichts Wichtiges, sagt er nichts. Führt gerade „Guter Start“ oder die Begrüßung, bleibt das Licht dort.
5. **Nur beim ersten Öffnen.** Einmal je Sitzung und Ansicht (sessionStorage, im Arbeitsplatz `wb-ap-aufbau`). Rückkehr zeigt die Ansicht sofort.
6. **Nie im Weg.** Tippen oder eine Taste zeigt sofort alles. Bei „Bewegung reduzieren“ kein Aufbau. Nie von selbst scrollen: Was unterhalb liegt, baut sich erst auf, wenn es ins Bild kommt (IntersectionObserver), und der Schluss-Satz erscheint nur, wenn sein Ziel im Bild ist.
7. **Erst gefüllt, dann zeigen.** Beim Laden warten, bis die Daten gerendert sind (`load` + kurz), vorher die Fläche leer halten statt halbe Kacheln zu zeigen.
8. **Wenig Text.** Ein Satz, kein Absatz. Begriffe wie Maik: Issue, Workitem, BC, FC, L1–L4, SWE.x.

## Vorgehen bei einer Ansicht

1. Ansicht ansehen und die Reihenfolge des Erfassens festlegen (Regel 1). Bei sichtbaren Änderungen erst Mockup zeigen, Maik wählt.
2. Choreografie als Liste von Stufen schreiben: Element, Art (Kachel, Balken, Zahl, Kette), Start, Dauer, Licht-Ziel. Schluss-Satz aus den echten Daten ableiten.
3. Bauen. Im Werkzeug selbst nur, wenn es allein geöffnet ist oder im Arbeitsplatz als Reiter das erste Mal erscheint; das Licht gibt es nur im Arbeitsplatz.
4. Prüfen mit Playwright: Screenshots in Abständen (z. B. 0,3 / 0,9 / 1,7 / 2,6 / 4 s), hell und dunkel, Handy-Breite, mit Beispieldaten und ohne Daten (leere Kacheln), Tippen überspringt, zweites Öffnen ohne Aufbau, keine JS-Fehler.
5. Die gemeinsamen Regeln in `.claude/rules/` gelten weiter (Merge nur nach Maiks „Merge“).
