# 21. Journey: Der Vorstand (Admin) muss die Versammlung editieren

Michael vom Vorstand bemerkt nach dem Anlegen der Versammlung (J6), dass die Antragsfrist zu knapp bemessen ist und um zwei Tage verschoben werden muss.
Gleichzeitig hat ein bereits benanntes Mitglied der Antragskommission (AK) kurzfristig abgesagt und muss ersetzt werden.
Michael loggt sich daher erneut in den Admin-Bereich ein und wählt die bestehende Versammlung zur Bearbeitung aus.
Er korrigiert das Datum der Antragsfrist und tauscht die E-Mail-Adresse in der AK-Besetzung aus, um die Konfiguration zu aktualisieren.

## Ablauf

### Phase 1: Login & Navigation zum Admin-Dashboard

- Michael (Vorstand, Admin) stellt fest, dass eine Einstellung der bereits angelegten Versammlung (J6) falsch ist (z.B. die Antragsfrist).
- Er loggt sich über den Standard-SSO-Prozess in das Antragstool ein.
- Aufgrund seiner Admin-Rolle sieht er den Navigationspunkt "Adminbereich" und klickt darauf.

### Phase 2: Auswahl der Versammlung zum Bearbeiten

- Im Adminbereich sieht er eine Liste der "Bestehenden Veranstaltungen".
- Er findet die Versammlung, die er korrigieren muss (z.B. "Landesparteitag Sachsen 2025"), und klickt auf den dazugehörigen "Bearbeiten" (oder "Editieren") Button.

### Phase 3: Änderungen im Konfigurations-Formular vornehmen

- Das System leitet ihn zu einem Formular weiter, das dem "Anlege-Formular" (aus J6) sehr ähnlich ist, nur dass alle Felder bereits ausgefüllt sind.
- **Fall A (Frist ändern):** Michael scrollt zum Abschnitt "Fristen & Hürden". Er klickt in das Datumsfeld "Antragsfrist" und ändert das Datum (z.B. vom 20.10. auf den 22.10.).
- **Fall B (AK-Mitglied ersetzen):** Michael scrollt zum Abschnitt "Personen & Rollen". In der Liste der "Antragskommission" löscht er die E-Mail-Adresse des ausgefallenen Mitglieds (klickt auf "X") und tippt die E-Mail-Adresse des neuen Mitglieds in das Feld.
- Er klickt am Ende der Seite auf den Button "Änderungen speichern".

### Phase 4: Bestätigung & Systemreaktion

- **(Feedback 1: Dialog):** Eine Sicherheitsabfrage erscheint: "Sie sind dabei, die Konfiguration einer aktiven Versammlung zu ändern. Sind Sie sicher?"
- Michael klickt auf "Ja, bestätigen".
- **(System-Aktion 1):** Die neuen Einstellungen sind sofort wirksam. Die Antragsfrist (Fall A) ist nun offiziell verlängert.
- **(System-Aktion 2 \- bei Fall B):** Das System sendet automatisch eine E-Mail an das _neu hinzugefügte_ AK-Mitglied ("Sie wurden zur AK berufen...", wie in J6).
- **(Feedback 2: Visuell):** Michael wird zur Admin-Übersicht (Phase 2\) zurückgeleitet und sieht eine Erfolgsmeldung (z.B. "Versammlung erfolgreich aktualisiert").
