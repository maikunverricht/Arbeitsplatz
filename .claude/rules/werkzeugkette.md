# Werkzeugkette L1–L4 (gemeinsam für alle Werkzeug-Repos)

> Gleiche Datei in allen Werkzeug-Repos. Wer sie ändert, ändert sie überall gleich.

## Die Kette

- **L1 = Kundenanforderung**: Freitext aus dem Issue (Planungsdatei, Lesekopie `wb-kapazitaetenplaner-auftraege`). Wird im Anforderungsbuch klar formuliert und im Gedächtnis gesammelt. L1 dürfen in DOORS stehen.
- **L2 = System-Requirement**, **L3 = Cluster-/FC-Requirement**, **L4 = Funktions-Requirement**. In DOORS sind L2 zu L3/L4 verlinkt. Kern der Arbeit: die bestehende Kette L2–L4 zu einem Issue finden oder neu anlegen.
- **Funktions-Tag (`fn`) an der L4** ist die einzige Zuordnung L4 → Code. Gesetzt wird er im Anforderungsbuch; Funktionsentwurf („L4 zuordnen/lösen“) und CodeCompare schreiben ihn über den Eingang `wb-anf-fn` `[{id,auftrag,fn,zeit}]`, das Anforderungsbuch übernimmt ihn. CodeCompare prüft nur, ordnet nicht selbst zu.
- **Signalgruppen SIND die SystemInterfaces.** Signale (`r.sig`) und Gruppen (`ifs`) hängen an L2, L3 und L4. Neue Gruppe aus dem Anforderungsbuch → `wb-sif-neu`, der Schaltplan übernimmt sie in `sp-sysif`.
- **Export nach DOORS per CSV** (nicht ReqIF): L1-Zeilen, L2 mit Eltern = abgedeckte L1 (`deckt`), eigene Signalgruppen-CSV.
- Tests schließen die Kette: SWE.4 testet L4, SWE.5 L3, SWE.6 L2. Ein Schritt bleibt offen, solange eine Anforderung seiner Ebene keinen Test hat.

## Die Schritte 1–11

Einzige gültige Nummerierung ist die des Produktiv-Dashboards im Arbeitsplatz (`VF_SCHRITTE` in `Arbeitsplatz/index.html`). Die Prozessleiste (WBMarke) zeigt sie als ①–⑪. Keine eigenen Nummerierungen erfinden; Ablauf-Phasen heißen A–E.

| Nr. | Schritt | Werkzeug |
|---|---|---|
| – | Auftragseingang | KapazitätenPlaner |
| 1 | Impact-Analyse | KapazitätenPlaner |
| 2 | Aufwand je Schritt | KapazitätenPlaner |
| 3 | System L1·L2 (SWE.1) | Anforderungsbuch |
| 4 | Wirkkette (SWE.2) | Schaltplan |
| 5 | Interfaces · L3 · L4 (SWE.1) | Anforderungsbuch |
| 6 | Funktionen im Cluster (SWE.2) | Schaltplan |
| 7 | Feinentwurf (SWE.3), Review mit CodeCompare | Funktionsentwurf |
| 8 | C-Code | – |
| 9 | Unit-/Weakspottest (SWE.4) | TestcaseManager |
| 10 | Integrationstest (SWE.5) | TestcaseManager |
| 11 | Qualifikation (SWE.6) | TestcaseManager |

Wird ein Schritt oder Werkzeug geändert: `VF_SCHRITTE`, den Erklärreiter „Ablauf“ (`EA_PHASEN`/`EA_MIT`) und den WBMarke-Block in allen Werkzeugen mitziehen.

## Hierarchie in der Planung

BC → FC → Issue → Workitem. Workitems heißen „Präfix - Issue-Titel“ (echte CQ-Namen z. B. „SWE1_SW_Req_Review - ##[SupCh-…] Titel“). Ohne Issue → „Ohne Issue“.
