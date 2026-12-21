# Beispielmodus

> Gleiche Datei in allen Werkzeug-Repos. Wer sie ändert, ändert sie überall gleich.

- Alle Werkzeuge **außer NoteOS** zeigen Beispieldaten, bis echte Daten geladen sind.
- Beispieldaten **nie** in den echten Speicher schreiben und nie mit echten mischen. Der erste echte Import ersetzt sie komplett.
- Gemeinsames Band `WBBeispiel` (Block vor `</head>` zwischen „WBBeispiel-Start/-Ende“): `WBBeispiel.setzen(an,{text,laden,leeren})`, gelb unten links mit „Eigene Daten laden“ / „Ausblenden“. Aus im Schaufenster (`WBTor.beispiel`).
- Im Arbeitsplatz kein eigenes Band: das Werkzeug meldet `postMessage({typ:'wb-beispiel', an, text, laden, leeren})`, der Arbeitsplatz zeigt eine Pill im Reiterkopf und ruft `WBBeispiel.tun('laden'|'leeren')`. Setzt `html.wbb-an`.
- Arbeitsplatz: `APBeispiel` liefert Demo-Lesekopien per `getItem`-Overlay, solange keine echte Lesekopie existiert; Schreiben nur im Speicher. Ausblenden = sessionStorage `wb-beispiel-aus`.
- KapazitätenPlaner: Skript `KPB` sperrt Schreiben auf `ptool_*`/`wb-kapa*` im Beispielmodus.
- Neue Funktionen immer auch mit Beispieldaten zeigen (Maik nutzt sie für Präsentationen).
