---
id: ssf.tenant-recordings
title: Aufzeichnungen im Amt konfigurieren
pageType: setup
---

# Aufzeichnungen im Amt konfigurieren

Auf dieser Seite legen Sie fest, unter welchen Bedingungen eine Aufnahme angefordert werden kann, wie lange sie aufbewahrt wird und was beide Gesprächsseiten bei der Freigabe lesen.

## Was bewirken die Einstellungen?

- **Aufnahmen für diesen Mandanten aktivieren** erlaubt Anfragen mit einer vollständigen Richtlinie. Für die tatsächliche Aufnahme braucht das Amt einen aktiven Organisationsschlüssel und die aufzeichnende Person einen persönlichen Schlüssel.
- **Rechtsgrundlage** legt fest, ob Gäste um Einwilligung gebeten oder über die gesetzliche Grundlage informiert werden. Prüfen Sie dazu den Wortlaut, den Ihre Organisation verwenden möchte.
- **Unterschrift** legt fest, ob Gäste unterschreiben können oder müssen. Bei **Erforderlich** können Gäste, die nicht unterschreiben können, dies ausdrücklich angeben. SSF hält diesen Fall fest.
- **Identitätsprüfung** betrifft die Prüfung durch Mitarbeitende. Bei **Erforderlich** müssen sie vor der ersten Aufnahme bestätigen, dass sie die Identität geprüft haben.
- **Verifikation erforderlich** hält fest, ob die Übersetzungen einer Aufzeichnung fachlich geprüft werden sollen. Der Schalter beauftragt niemanden und sperrt keine Aufnahme. Eine Prüfung für eine konkrete Aufzeichnung wird gesondert in SSF angefordert.
- Der **Passphrase-Datei-Export und -Import** erlaubt die lokale Ablage der persönlichen Passphrase in einer unverschlüsselten Textdatei. Bewahren Sie sie privat auf. Die Datei enthält weder die Aufnahmen noch den privaten Organisationsschlüssel.

Für einen Zuständigkeitswechsel finden Sie die [Übertragung des Aufzeichnungszugriffs](/pages/ssf.tenant-access-transfers) auf einer eigenen Seite.

## Wer darf eine Übersetzung prüfen?

Öffnen Sie in der [Benutzerverwaltung das Konto der prüfenden Person](/pages/admin.users.detail). Prüfen Sie deren **Kompetenzsprachen** und unter **Berechtigungen** die wirksamen Rechte. Für eine fachliche Prüfung gibt es das Recht **Aufnahmen prüfen**. **Aufnahmen vereidigt prüfen** ist eine gesonderte Berechtigung. Die Auswahl der Gastsprachen im Amt ersetzt diese Angaben nicht.

## Aufbewahrung und Technik

Geben Sie die Aufnahmefrist in ganzen Stunden an. **Wirksame Frist und Vorlage** zeigt beim Bearbeiten, welcher Wert gerade gilt, welchen Sie entwerfen und welcher nach einem Zurücksetzen gelten würde. Speichern Sie, damit die neue Frist gilt. Die Frist für Prüfprotokolle muss mindestens so lang sein wie die Aufnahmefrist. Für den Zeitstempeldienst tragen Sie die vorgesehene HTTPS-Adresse ein.

## Einwilligungen und Freigaben

**Texte zu Aufnahmebeginn und Wiederaufnahme** enthält die erste Anfrage und den Wortlaut für die Fortsetzung einer gestoppten Aufnahme. **Einwilligungen und Aufnahmefreigaben** enthält gesonderte Textgruppen für Einwilligungen, Freigaben beider Gesprächsseiten und Statusmeldungen. Beide Bereiche haben ihre eigene Sprachauswahl. Prüfen Sie Originalsprache, Version und benötigte Übersetzungen vor dem Speichern. Eine Textänderung erteilt keine Zustimmung für ein Gespräch.

**Modus 2** betrifft die Einwilligung in eine Dokumentationsaufnahme. **Modus 3** hält den Wortlaut für Qualitätssitzungen vor. SSF zeigt dessen Überschrift und Wortlaut in der Rechtsinformation. Die Beschriftungen für Zustimmung und Ablehnung werden für Modus 3 derzeit nicht verwendet.
