# 15. Journey: Die Versammlungsleitung (Änderungsanträge abstimmen)

Die Versammlungsleitung (J10) ruft einen Hauptantrag auf und stellt fest, dass es dazu drei Änderungsanträge (J9) gibt.
Bevor über den Hauptantrag abgestimmt wird, wird nun jeder Änderungsantrag einzeln zur Debatte und Abstimmung gestellt.
Die Versammlungsleitung erfasst das Ergebnis für jeden einzelnen Änderungsantrag (z.B. "ÄA-1 angenommen", "ÄA-2 abgelehnt").
Erst danach wird über den Hauptantrag in der (möglicherweise) geänderten Fassung abgestimmt.

## Ablauf

### Phase 1: Identifikation (Innerhalb J10)

- Tim (Versammlungsleitung, J10) hat den Hauptantrag (z.B. "F1") in seiner "Regie-Ansicht" (Dashboard) aufgerufen.
- Das System zeigt ihm auf dieser Seite prominent an, dass zu diesem Hauptantrag _drei_ Änderungsanträge (ÄA) vorliegen (z.B. F1-Ä1, F1-Ä2, F1-Ä3), die noch nicht abgestimmt sind.
- Tim (im Saal): "Wir kommen zu Antrag F1. Es liegen drei Änderungsanträge vor. Wir stimmen diese zuerst einzeln ab."

### Phase 2: Der "ÄA-Abstimmungs-Loop" (Wird pro ÄA wiederholt)

- **(Start ÄA-1):**
- Tim klickt im Tool auf den ersten Änderungsantrag: "F1-Ä1".
- Er ändert den Status _dieses Änderungsantrags_ auf "Wird debattiert".
- **(Live-Update):** Alle Nutzer (wie Klaus, J3), die den Hauptantrag F1 oder den ÄA-1 ansehen, sehen diesen Status live.
- (Die Debatte und Abstimmung zu F1-Ä1 findet im Saal statt.)
- Tim stellt das Ergebnis fest.
- Im Tool erfasst Tim das Ergebnis _nur für F1-Ä1_ und klickt auf den Button "Angenommen" (oder "Abgelehnt").
- **(System-Aktion):** Das System speichert "F1-Ä1 \= Angenommen".
- **(Start ÄA-2):**
- Tim (im Saal): "Wir kommen zu Änderungsantrag F1-Ä2."
- Er klickt im Tool auf "F1-Ä2", ändert den Status auf "Wird debattiert".
- (Abstimmung im Saal findet statt.)
- Tim erfasst das Ergebnis für "F1-Ä2" (z.B. "Abgelehnt").
- **(System-Aktion):** Das System speichert "F1-Ä2 \= Abgelehnt".
- **(Start ÄA-3):**
- (Prozess wiederholt sich für F1-Ä3... Ergebnis z.B. "Angenommen".)

### Phase 3: Handover zurück an J10 (Schlussabstimmung)

- **(System-Aktion):** Alle ÄAs sind nun "behandelt". Das System weiß: F1-Ä1 und F1-Ä3 sind angenommen, F1-Ä2 ist abgelehnt.
- Tim (im Saal): "Wir kommen nun zur Schlussabstimmung über den Hauptantrag F1 in der soeben geänderten Fassung."
- Tims Ansicht im Tool zeigt ihm nun den Hauptantrag F1 (oder signalisiert ihm), dass dieser bereit zur finalen Abstimmung ist.
- **(Hier verlässt die Journey 15 und geht zurück zu J10, Phase 3):** Tim erfasst das finale Ergebnis für den (geänderten) Hauptantrag F1.
