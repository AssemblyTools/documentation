## **22\. Journey : Der Antragsteller (Tippfehler-Korrektur)**

Maria (J1) hat ihren Antrag bereits eingereicht und 15 (von 20\) notwendigen Unterstützern gesammelt. Beim erneuten Durchlesen entdeckt sie einen peinlichen Tippfehler in der Überschrift, der die Intention leicht verfälscht. Sie möchte diesen Fehler korrigieren, ohne den Antrag komplett zurückziehen (J16) und alle Unterstützer (J13) erneut bitten zu müssen, da die Frist bald abläuft. Sie navigiert daher zu "Meine Anträge", wählt den Antrag aus und klickt auf eine spezielle "Bearbeiten"-Funktion, die nur vor Fristablauf verfügbar ist. Nach der Korrektur speichert sie die Änderung, wobei alle Unterstützer (und die AK) über die minimale Änderung benachrichtigt werden, um die Transparenz zu wahren.

#### Phase 1: Login & Navigation (Autoren-Ansicht)

- Maria loggt sich (vor Ablauf der Antragsfrist) über SSO ein.
- Sie navigiert zu ihrer persönlichen Übersicht "Meine Anträge".
- Sie sieht ihren eingereichten Antrag (Status: "Sammelt Unterstützung") und bemerkt den Tippfehler.

#### Phase 2: Editier-Modus starten

- Sie klickt auf den Antragstitel.
- Auf der Detailseite findet sie (als Autorin) einen Button "Antrag bearbeiten" (der neben "Antrag zurückziehen" (J16) existiert).
- Sie klickt auf "Antrag bearbeiten".

#### Phase 3: Korrektur & Protokollierung

- Das System öffnet das Eingabeformular (aus J1), das bereits mit ihrem Text gefüllt ist.
- Maria korrigiert den Tippfehler in der Überschrift.
- _(Optional, aber empfohlen):_ Das System zeigt ein (optionales) Textfeld an: "Grund für die Bearbeitung (für Transparenzprotokoll)".
- Maria tippt "Tippfehler in Überschrift korrigiert" in das Feld.
- Sie klickt auf "Änderungen speichern".

#### Phase 4: Systemreaktion & Transparenz-Benachrichtigung

- **(Feedback 1: Dialog):** Eine Sicherheitsabfrage erscheint ("Ihre Änderungen werden gespeichert und protokolliert. Bestehende Unterstützer werden benachrichtigt."). Maria bestätigt.
- **(System-Aktion 1: Speichern):** Der Antragstext wird aktualisiert. Die gesammelten Unterstützer (15) bleiben erhalten.
- **(System-Aktion 2: Protokoll):** Im System wird ein "Änderungsprotokoll" (eine Versionshistorie) für diesen Antrag angelegt, das für alle (oder zumindest die AK) sichtbar ist.
- **(System-Aktion 3: E-Mails):** Das System sendet automatisierte E-Mails an:
  - Alle 15 bestehenden Unterstützer (wie Lisa, J13): "Der Antrag \[Titel\] wurde von der Antragstellerin minimal bearbeitet. Grund: Tippfehler..."
  - Die Antragskommission (J7): "Antrag \[Titel\] wurde editiert."
