---
name: werkzeug-durchgehen
description: Ein Werkzeug des Arbeitsplatzes mit Maik durchgehen – Ist-Stand zeigen, prüfen was die Kette L1–L4 braucht, Maik wählt, dann bauen. Nutzen bei „Werkzeug durchgehen“, „X an die Kette“ oder „was fehlt in X“.
---

# Werkzeug durchgehen

So haben wir Anforderungsbuch, Schaltplan, Funktionsentwurf, CodeCompare und TestcaseManager an die Kette gebracht. Immer in diesen vier Schritten, und nichts bauen, bevor Maik gewählt hat.

## 1. Ist-Stand zeigen

- Repo klonen, die Datei(en) lesen. Regeln in `.claude/rules/` beachten (Kette, Schritte 1–11, gemeinsame Blöcke, Beispielmodus).
- Werkzeug mit Playwright öffnen, **mit Beispieldaten**, einmal allein und einmal im Arbeitsplatz (`?im=arbeitsplatz`). Screenshots der wichtigsten Ansichten machen (deviceScaleFactor 2) und in `/mnt/project-files/<werkzeug>-durchgang/` ablegen, falls der Ordner vorhanden ist.
- Kurz beschreiben: Welcher Schritt (1–11) gehört dazu? Was liest das Werkzeug (Lesekopien), was schreibt es? Wie kommt man vom aktiven Issue (`wb-aktiver-auftrag`) zur Arbeit?

## 2. Was die Kette braucht

Für jeden Punkt prüfen und mit Code-Stelle belegen:

- Kennt das Werkzeug das aktive Issue und seine L1?
- Sieht es die L2/L3/L4 dieses Issues (aus `wb-anforderungsbuch-data`)? Nutzt es den Funktions-Tag `fn` der L4?
- Nutzt es Signale und Signalgruppen (= SystemInterfaces) statt eigener Listen?
- Fließt sein Ergebnis zurück (Eingang ins Anforderungsbuch, Stand für KP/Prozessleiste, Befund ⚑)?
- Springt es per Verweis in beide Richtungen zum Nachbarwerkzeug (z. B. `wb-anf-zeige`, `sp-rq-zeige`)?
- Zeigt die Prozessleiste den richtigen Schritt, und hält der KapazitätenPlaner den Schritt offen, solange etwas fehlt?

Daraus eine **nummerierte Liste von Vorschlägen** (höchstens etwa 5), je Vorschlag: was Maik davon hat, welche Repos sich ändern, wie groß.

## 3. Maik wählt

- Vorschläge kompakt zeigen, mit Bild oder kleinem Mockup, wo es um Oberfläche geht.
- Bei Vorschlägen mit echter Wahl (z. B. Ort der Zuordnung, Variante A/B) eine Entscheidungskarte stellen und eine Option empfehlen.
- Maiks Antwort wörtlich nehmen: „1/3/4 passt“ heißt nur diese. Rückfragen zu einem Punkt beantworten, bevor er gebaut wird.

## 4. Bauen

- Je Repo ein Branch und ein PR, gegenseitig verlinkt. Gemeinsame Blöcke in allen Dateien gleich ändern.
- Prüfen wie in `.claude/rules/arbeitsweise.md` (allein + im Arbeitsplatz, Beispiel + echt, hell/dunkel). Screenshots „umgesetzt“ dazulegen.
- KapazitätenPlaner berührt → `CHANGELOG.md` mit neuer Version.
- **Nicht mergen, bevor Maik „Merge“ schreibt.** Danach mergen und den neuen Stand im Projektgedächtnis festhalten (welche PRs, welche neuen Schlüssel).
