# 17. Journey: Der Antragsteller (Änderungsantrag annehmen)

Maria (J1) sieht sich einen Änderungsantrag (J9) an, der zu ihrem Hauptantrag gestellt wurde.
Sie erkennt, dass dieser Änderungsantrag eine sinnvolle Ergänzung ist und die Zustimmung auf dem Parteitag erleichtern würde.
Um die Debatte zu verkürzen, nutzt sie die Funktion "Änderungsantrag als Antragsteller annehmen".
Der Hauptantrag wird im System automatisch mit dem Text des Änderungsantrags aktualisiert, und der Änderungsantrag selbst wird als "vom Antragsteller übernommen" markiert.

## Ablauf

### Phase 1: Benachrichtigung & Navigation

- Maria (Antragstellerin, J1) erhält eine E-Mail-Benachrichtigung (aus J9), dass ein Änderungsantrag (ÄA) zu ihrem Hauptantrag eingereicht wurde.
- Sie klickt auf den Link in der E-Mail.
- Nach dem SSO-Login landet sie direkt auf der **Detailseite des Änderungsantrags** (z.B. "F1-Ä1").
- (Alternativ: Sie loggt sich normal ein, geht zu "Meine Anträge", sieht ihren Hauptantrag und eine Benachrichtigung "1 neuer Änderungsantrag".)

### Phase 2: Prüfung & Entscheidung

- Maria sieht auf der ÄA-Detailseite die "Diff-Ansicht" (die rot/grün markierten Textänderungen).
- Sie liest die Begründung des ÄA-Stellers (David, J9).
- Sie erkennt, dass der Vorschlag sinnvoll ist und beschließt, ihn zu übernehmen, um die Debatte im Plenum (J15) abzukürzen.
- Da sie die _Antragstellerin des Hauptantrags_ ist, sieht sie auf dieser Seite einen Button, den andere Nutzer nicht sehen: **"Änderungsantrag übernehmen"**.

### Phase 3: Aktion "Übernehmen" & Bestätigung

- Maria klickt auf den Button "Änderungsantrag übernehmen".
- **(Feedback 1: Dialog):** Eine Sicherheitsabfrage erscheint: "Möchten Sie diesen Änderungsantrag wirklich übernehmen? Der Text Ihres Hauptantrags wird dadurch unwiderruflich geändert."
- Maria klickt auf "Ja, jetzt übernehmen".

### Phase 4: Systemreaktion & Konsolidierung

- **(System-Aktion 1: Status ÄA):** Der Änderungsantrag (F1-Ä1) ändert seinen Status sofort auf "Vom Antragsteller übernommen". Er wird nun in den Übersichten als "erledigt" oder "übernommen" markiert und _nicht_ mehr separat zur Abstimmung (J15) gestellt.
- **(System-Aktion 2: Text Hauptantrag):** Das System wendet die Änderungen (den "Diff") aus F1-Ä1 automatisch auf den Text des Hauptantrags (F1) an. Der Hauptantrag existiert nun im System in dieser neuen, geänderten Fassung.
- **(System-Aktion 3: E-Mails):**
  - David (J9) erhält eine E-Mail: "Ihr Änderungsantrag F1-Ä1 wurde von der Antragstellerin übernommen."
  - Die Antragskommission (J7/J14) erhält eine Benachrichtigung, dass der Hauptantrag F1 inhaltlich geändert wurde (damit sie ggf. ihre Beschlussempfehlung anpassen können)
