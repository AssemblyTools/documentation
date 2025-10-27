# 19. Journey: Die Versammlungsleitung (Antrag vertagen/verschieben)

Die Versammlungsleitung (J10) stellt fest, dass die Debatte zu einem Antrag sehr komplex ist und die Zeit drängt.
Auf einen erfolgreichen Geschäftsordnungsantrag hin wird der Antrag vertagt.
Die Versammlungsleitung wählt im Tool den Status "Vertagt" (oder "Zurück an Kommission verwiesen").
Der Antrag wird damit von der aktuellen Tagesordnung genommen, bleibt aber im System gespeichert und wird im Protokoll (J11) als "vertagt" ausgewiesen.

## Ablauf

### Phase 1: Trigger (Unterbrechung der Debatte)

- Tim (Versammlungsleitung, J10) leitet gerade die Debatte zu einem sehr komplexen oder zeitaufwändigen Antrag (z.B. "F1").
- (Im Saal): Aufgrund der fortgeschrittenen Zeit (oder weil Klärungsbedarf besteht) stellt ein Delegierter einen Geschäftsordnungsantrag (GO-Antrag) auf "Vertagung" (oder "Rücküberweisung an die Antragskommission").
- (Im Saal): Die Versammlung stimmt diesem GO-Antrag zu. Die Debatte zu F1 ist damit beendet.

### Phase 2: Erfassung des Ergebnisses im Tool (Regie-Ansicht)

- Tim muss diese Entscheidung nun im Tool abbilden.
- Er befindet sich in seiner "Regie-Ansicht" (J10) auf der Detailseite des Antrags "F1".
- Er klickt auf den Button "Status ändern" / "Ergebnis eintragen" (denselben Button, den er für "Beschlossen" oder "Abgelehnt" nutzen würde).
- In der Liste der verfügbaren Status-Optionen wählt er nun **"Vertagt"** (oder "An Kommission zurückverwiesen").
- Er klickt auf "Bestätigen" (ggf. nach einer Sicherheitsabfrage).

### Phase 3: Systemreaktion & Konsequenzen

- **(System-Aktion 1: Status):** Der Status des Antrags "F1" wird sofort auf "Vertagt" gesetzt.
- **(Feedback 1: Live-Update):** Alle Nutzer (wie Klaus, J3), die die Antragsliste oder die Detailseite von F1 ansehen, sehen nun diesen neuen Status.
- **(Feedback 2: Aus Agenda entfernt):** Der Antrag F1 wird aus der aktiven Abarbeitungsliste von Tims Dashboard entfernt. Er gilt für _diese_ Versammlung als "behandelt" (im Sinne von "von der aktuellen Tagesordnung genommen").
- **(Konsequenz J11):** Wenn der Vorstand später das offizielle Protokoll (J11) exportiert, wird Antrag F1 nicht im Abschnitt "Beschlossene Anträge" auftauchen. Stattdessen wird er in einem separaten Abschnitt (z.B. "Vertagte Anträge") gelistet, um seinen Verbleib zu dokumentieren.
