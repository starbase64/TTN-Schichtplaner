# TTN Schichtplaner · Änderungsprotokoll

## 0.5.8 · Build 42 · 25.12.2026

- Die untere Leiste berücksichtigt beim Messen die Randabstände. Das behebt einen Darstellungsfehler, der die rechten Reiter ab „Dokumente“ abschneiden konnte.
- Die Pergamentrolle wird direkt über der Beschriftung „Dokumente“ gezeichnet.
- **Kalender auf der Übersicht** · Wische auf der Monatsüberschrift zwischen den Ansichten im Stapel. Auf den Einträgen blätterst du nach links vor und nach rechts zurück, je nach Ansicht um sieben Tage, drei Tage oder einen Monat. „Heute“ führt zum aktuellen Zeitraum zurück. Im Bearbeitungsmodus wechselt die gesamte Karte den Stapelinhalt.

## 0.5.6 · Build 40 · 25.12.2026

- Der Reiter **Dokumente** in der unteren Menüleiste zeigt die Pergamentrolle in einem eigenen Bildfeld über der Beschriftung. Die gesamte Fläche bleibt antippbar. Die Dokumentenkachel im Menü verwendet dasselbe Symbol.

## 0.5.5 · Build 39 · 25.12.2026

- Beim Tippen auf **Nach Updates suchen** bleibt die Info-Seite an ihrer Position. Nur die Bedienelemente der Updatesuche ändern sich. Auch beim Umschalten der automatischen Prüfung bleiben die Kacheln an ihrem Platz.
- Die manuelle Suche zeigt die gefundene und installierte Version oder einen Fehlerhinweis. Sie vergleicht zwei GitHub-Abrufwege und verwendet den höheren Build. Die automatische Suche nutzt bei Abruffehlern ebenfalls den zweiten Weg.
- Bei Downloadfehlern oder unpassenden Paketen versucht die App die zweite Adresse. Paketname, Version und Signatur werden vor der Installation geprüft.
- Eine Pergamentrolle kennzeichnet den Bereich **Dokumente** in der unteren Leiste und im Menü.

## 0.5.3 · Build 37 · 25.12.2026

- Sprache und Texteingabe erkennen freie Zeiträume und Schichtblöcke. Beispiele stehen unter ⓘ bei der Eingabe.
- „Vom 28. bis 31. habe ich frei“ umfasst beide Grenztage. Ohne Monat gilt der laufende oder der nächste passende Monat. Bei Monatswechsel beide Monate nennen. Bis zu 62 Kalendertage pro Zeitraum.
- „Beim nächsten Block habe ich die Früh- und die Spätschichten frei“ setzt nur passende geplante Schichten auf Frei. „Beim nächsten Block arbeite ich nur die Nachtschichten“ behält die Nächte und stellt andere reguläre Schichten frei.
- Ein Block folgt dem eingerichteten Rhythmus zwischen freien Tagen. Auch der letzte, laufende und übernächste Block sind möglich.
- Vorschau mit Datum und Schicht prüfen. Frei ohne Kontobuchung. Bestehende Abwesenheiten und erfasste Einsätze bleiben erhalten. Bei Feiertagen die Vergütung vor dem gemeinsamen Speichern wählen. Schichtwecker werden neu geplant.
- Keine Änderung am Sicherungsformat.
- Kalenderansicht auf der Startseite korrigiert, damit die unteren Rundungen der Tagesfelder sichtbar bleiben.

## 0.5.2 · Build 36 · 25.12.2026

- **Backup erstellen** unter Info → Sicherung → Vollständiges Backup erstellen. Alle sieben Datenbereiche sind enthalten. Originaldokumente, GPS-Protokolle, verknüpfte Konten und Android-Freigaben bleiben ausgenommen. Der Dateiname enthält App-Name, Datum und Uhrzeit. Der Speicherort ist `TTN_Apps/TTN_Schichtplaner` im internen Speicher.
- **Verschlüsselung** ist vorausgewählt und kann abgeschaltet werden. Bei Passwortverlust ist die verschlüsselte Sicherung unwiederbringlich verloren. Wer Zugriff auf eine unverschlüsselte Datei hat, kann auch Lohn-, Krankheits- und Standortdaten lesen.
- **Import** über „Öffnen mit“ oder „Teilen“ bei JSON-Dateien. Falls der Dateimanager den Schichtplaner nicht anbietet, unter Info → Sicherung → Sicherung importieren die Datei auswählen.
- **Vergleich** vor dem Import. Beim intelligenten Zusammenführen bleiben bestehende Einträge bei Konflikten erhalten, solange du keinen Haken setzt. „Nur neue Daten“ schützt vorhandene Tages- und Beleggruppen. „Nur bisher fehlende Historie“ lässt Einstellungen und zukünftige Kalendertage aus.
- **Überschreiben** kann zusammengehörige Tages- und Ortsangaben ersetzen. „Bereiche vollständig ersetzen“ entfernt auch lokale Werte, die in den ausgewählten, mitgelieferten Bereichen fehlen. Prüfe die Vorschau und sichere deine Daten vorher separat.
- **Import rückgängig machen** unter Info → Sicherung. Die letzten fünf lokalen Sicherungen vor Importen sind gerätegebunden. Sie gehen bei einer Deinstallation verloren. Nach der Wiederherstellung Kalenderabgleich und Standortprüfung kontrollieren.
- **Kompatibilität** mit verschlüsselten und unverschlüsselten Sicherungen der Formate 1 und 2. Neue Backups nutzen Format 2 mit App-Version, Build, Erstellungszeit und Anzahl der Werte. Ältere App-Versionen können Format 2 nicht lesen.

## 0.5.0 · Build 34 · 25.12.2026

- **Statistik** neben Lohn oder über das Menü öffnen. Nach rechts zum Vorjahr und nach links zum neueren Jahr wischen. Jahresauswahl, Monatsverdienst, gesetzliches Netto, Überweisung, Rentenpunkt, Krankheit, Abzüge, Kalender und Konten.
- Unter **Monatswerte** einen Monat antippen. Brutto, Netto, Überweisung und RV-Brutto (kumulierte Jahressumme bis zum Monat) erfassen. Unter Dokumente → Entgeltabrechnung → Statistikwerte prüfen lassen sich Vorschläge übernehmen. Einträge in der Statistik ändern die Lohnberechnung nicht. Fehlende Werte bleiben leer.
- Die Rentenlinie zeigt das Durchschnittsentgelt. Der grüne Punkt kennzeichnet den ersten belegten Monat ab einem Punkt. Schätzung nach [§ 70 SGB VI](https://www.gesetze-im-internet.de/sgb_6/__70.html) und [Durchschnittsentgelten](https://www.gesetze-im-internet.de/sgb_6/anlage_1.html). Vergleichswerte 2020–2027, 2025 ab Januar 2027 aktualisiert. Kein amtlicher Rentenbescheid.
- Die Krankheitsansicht bleibt offen. KS, AU, eAU und eindeutige ausgeschriebene Krankheitsangaben im ATOSS-Abwesenheitsfeld prüfen. Einzelne Zuschlagsbuchungen erzeugen keine Krankheitstage. Nur erfasste Tage fließen in die Quote ein.
- **Info → Sicherung → Daten exportieren** speichert eine verschlüsselte JSON-Datei unter `/TTN_Apps/TTN_Schichtplaner` im internen Speicher. Einmal den Ordner TTN_Apps anlegen oder auswählen und freigeben. Die App legt den Unterordner an. Die gewünschten Bereiche auswählen, auch Kalender und Orte bei Bedarf. Passwort mit mindestens 12 Zeichen separat verwahren. Ohne Passwort ist keine Wiederherstellung möglich. AES-256-GCM, PBKDF2-HMAC-SHA256 mit 600.000 Durchläufen und zufälligem Salz.
- Bei einer Neuinstallation die neueste lesbare Sicherung prüfen oder den Ordner erneut freigeben. Verschlüsselte Dateien werden nach Passworteingabe überprüft. Alternativ eine Datei wählen oder ohne Backup die Einrichtung starten. Frühere unverschlüsselte Sicherungen bleiben importierbar. Alte Versionen können neue Sicherungen nicht öffnen. Vor dem Import Bereiche und Ersetzungen prüfen. Bei unvollständiger Einrichtung verbleibende Schritte abschließen.
- Seit 0.3.2 außerdem erweiterte Sprachbefehle mit Vorschau, Schichtverlegung, Zeitkonten, SAT, Sonderurlaub, Arbeitszeitregelungen, Winterurlaubsprüfung und Rückrechnungsvergleich. Ansprüche und Entgeltwerte vor Übernahme prüfen.

## 0.3.2

- Zehn unabhängig wählbare Schicht- und Ereignisfarben mit Vorschau im Assistenten und unter Schichtrhythmus.
- Vorschau des persönlichen Zehn-Tage-Ausschnitts, Farbvorschläge, Regler, Hex-Code und Zurücksetzen.
- Farbige Wochen- und Monatsansicht mit Kürzeln sowie farbliche Kennzeichnung in den Schichtkarten.
- Speicherung im Design-Backup. Die Lohnberechnung und der Schichtplan bleiben unverändert.
- Automatisierte Modelltests und Signaturprüfung. Ein Gerätetest steht noch aus.

## 0.3.1

- Frei wählbare Akzentfarbe mit sieben Vorlagen, drei Reglern und Hex-Eingabe.
- Live-Vorschau auf der eigenen Übersicht mit Speichern, Abbrechen und Rückkehr zur Standardfarbe.
- Akzentfarbe im Backup und automatische Kontrastanpassung für beide Designs.
- Kacheln mit Piktogrammen für Menü, Design und Einrichtung sowie die Auswahl von Schicht 1 bis 5.
- Modelltests für Farbe, Kontrast, Sicherungen und Updatefilter. Gerätetest steht aus.

## 0.3.0

- Seitlich verschiebbare Navigation mit zentrierter Auswahl und eigenem Monatskalender.
- Neue Vorlage für Pearl und Obsidian mit Schichtfortschritt, Wochenansicht, Stapeln und direkter Spracheingabe.
- Tagesauswahl mit neun Aktionen und Zugriff auf die bisherigen Korrekturen.
- Balken für die Aufschlüsselung des Bruttos im Info-Dialog der Auszahlung.
- Gespeicherte Layouts bleiben aktiv. Wechsel unter Bearbeiten → Optionen → Vorlage · Übersicht 0.3.
- Automatisierte Modelltests und Signaturprüfung. Ein Gerätetest steht noch aus.

## 0.2.5

- Übersicht, Menü und Info mit farbiger Markierung im Stil von TTN WorldView.
- Karten direkt auf der Übersicht anpassen. Gedrückt halten fügt Widgets zum Stapel hinzu. Seitliches Wischen wechselt das sichtbare Widget auch beim Bearbeiten.
- Einstellungen und Monats-CSV im Menü. Die Karte Heute zeigt die Schicht und öffnet die Schnelleingabe.
- Bestehendes Layoutformat bleibt erhalten.

## 0.2.4

- Flexibler Platz für Beschriftungen und Werkzeuge auf der Karte.
- Viele Formulare übernehmen die Farben von Pearl und Obsidian. Die Aktionsleiste berücksichtigt die Textbreite, die Tastatur und die Systemleisten.
- Lohnwerte beim Import und Export separat aufklappbar.

## 0.2.3

- Updateprüfung bei jedem Öffnen, auch im Einrichtungsassistenten.
- Download in der App, Versions- und Signaturvergleich, Installation über Android und anschließender Startversuch.
- Importliste mit geprüften Sicherungen aus bekannten Dateien und einem freigegebenen Ordner. Einzelne Dateien bleiben auswählbar.

## 0.2.2

- Kartenstart nach dem Aufbau der Ansicht, vereinfachte Aufteilung der Werkzeuge und Abbruch ausstehender Kartenabrufe beim Schließen.
- Kopierbarer Fehlerhinweis bei abgefangenen Start- und Zeichenfehlern. Gespeicherte Orte bleiben bei Abbruch unverändert.

## 0.2.1

- Stundenlohn und Wochenstunden als Eingabe im Kollegen-Assistenten und unter Lohn. Direkte Monatslohneingabe bleibt möglich.

## 0.2.0

- Acht Karten, zwei Vorlagen, drei Farbstile, Vorschau und Rückgängig im Editor.
- Stapel über Ziehen oder Menü bilden und per Wischen oder Antippen wechseln.
- Monatskalender und Drei-Tage-Ansicht im Standardstapel. Automatisch einblendende Navigation.
- Neues optionales Layout in der Sicherung. Paketname und Signatur bleiben erhalten.

## 0.1.15

- Kurze Einrichtung mit Schicht 1 bis 5 und gemeinsamen NRW-Vorgaben für neue Installationen.
- Wahlweise nur Kalender, persönliche Lohnvorschau und freiwillige Standortprüfung.
- Info neben dem Überweisungsbetrag mit Aufschlüsselung von Brutto, Abzügen und Verrechnungen.
- Oktoberzahlung getrennt sichtbar, Belegwerte und Prognosen getrennt ausgewiesen.

## 0.1.14

- Schicht 1 bis 5 im Assistenten und im Kalender.
- Neues Festlohnmodell mit getrennten Stundensätzen, Urlaub und Krankheit, Zeitwechsel und bestätigten Feiertagsstunden.
- Geführte Jahressonderzahlung je Jahr mit optionalen Fragen zur Stichtagsregel und anpassbarem Vorschlag.
- Abrechnungswerte, Rückrechnungen, Plan und Auszahlung getrennt. ATOSS-Zuordnung für 25 SAP-Gruppen.
- Laufende und einmalige Beiträge getrennt gerundet. Berechnungsstand 2026.

## 0.1.13

- Zwei Live-Karten unter Orte zeigen Arbeitsgelände und Zuhause mit derselben Messung.
- Übersicht, Nahansicht, Abstand zum Rand, Genauigkeitskreis und Wechsel des Arbeitsortes ergänzt.
- Die Vorschau berücksichtigt Aussparungen und den Ausschlussbereich Zuhause. Messungen erscheinen bei aktiver Diagnose als „Orte live“ ohne Buchung.
- Optionaler Straßenhintergrund mit OpenStreetMap nach Zustimmung.

## 0.1.12

- Im Kalender mit horizontalen Wischgesten wechseln, über „Heute“ zurückspringen oder einen Monat auswählen.
- Jahressonderzahlung, Urlaubsgeld und eine weitere jährliche Zahlung im Assistenten und unter Lohn einrichten.
- Festbetrag oder Prozent mit separatem Bezugsbetrag, Auszahlungsmonat und Startjahr speichern. Offene Beträge bleiben aus der Prognose.
- Brutto, Nettoschätzung und Sicherung um Sonderzahlungen ergänzt.

## 0.1.11

- Schulungen mit Beginn und Ende über das Widget eintragen.
- Optionale Wegestunden für Schulungen an freien Tagen mit acht Stunden Obergrenze.
- Getrennte Anzeige von Schulungsdauer und Wegvergütung. Neue Einstellungen und Zeiten in der Sicherung.

## 0.1.10

- Lokale Standortdiagnose mit Aufrufzeiten, Messalter, geschätzter Genauigkeit, Lage, Trefferfeldern und übersprungenen Prüfungen.
- CSV-Export für die letzten 24 Stunden oder sieben Tage. Automatik und Nachprüfungen sind separat exportierbar.
- Homescreen-Widget „TTN Schicht ändern“ mit Textfeld, optionalem Diktat und Vorschau für einzelne Tagesänderungen.

## 0.1.9

- Einheitliche Kartenschaltflächen in Pearl und Obsidian, mehr Abstand zur Android-Navigation und scrollbar angeordnete Werkzeuge bei wenig Platz.
- Ruhige Ansicht nach der Erkennung. Die Größe der Eckpunkte passt sich beim Bearbeiten an den Zoom an.
- Fläche in m² und ha, einstellbare Deckkraft und Sicherung der Anzeigeeinstellung.
- Live-Standort mit blauem Punkt, Genauigkeitskreis, Grenzabstand und Status für die geöffnete Fläche. Die Vorschau bucht keine Schichten.

## 0.1.8

- Betriebsflächen als Kreis, Freihandzeichnung oder Umriss mit verschiebbaren Punkten festlegen.
- Luftbilder und amtliche Nutzungs- oder Gebäudeflächen für NRW. Optionale Umrisssuche über OpenStreetMap.
- Plus- und Minusstift, getrennte Teilflächen, Aussparungen und Rückgängig.
- Standorttest mit Genauigkeit und drei Zuständen. Bei Unsicherheit ein erneuter Versuch nach frühestens fünf Minuten.
- Neue geplante Schichten benötigen zwei sichere Treffer mit mindestens 30 Minuten Abstand. Für ungeplante Besuche bleibt die Bestätigung erforderlich.
- Einzelne Gelände als JSON austauschen und Umrisse in die Sicherung aufnehmen.

## 0.1.7

- Einrichtung als JSON sichern und beim ersten Start oder unter Info wiederherstellen.
- Sieben Bereiche einzeln auswählen und Werte vor der Übernahme prüfen.
- Lärm- und Temperaturzulagen wahlweise nach erfassten Stunden je Arbeitstag berechnen.

## 0.1.6

Datenquellen, Kalenderabgleich mit Vorschau und Wecker.

## 0.1.5

Zeitnachweise, Schlüsselabgleich und Tarifänderungen.

## 0.1.4

lokale OCR für Kamera, Bilder und PDF-Scans.

## 0.1.3

Einrichtung, Dokumente, Zulagen und Schulungsdauer.

## 0.1.2

Nettovorschau und persönliche Abzüge.

## 0.1.1

Kalenderstart, Rhythmen, Lohn, Karte und Schichtrückfragen.

## 0.1.0

Android-Testversion und Anleitung.
