# TTN Schichtplaner

[Änderungsprotokoll](CHANGELOG.md)

[Android-App herunterladen · 0.1.10](https://github.com/starbase64/TTN-Schichtplaner/raw/refs/heads/main/TTN-Schichtplaner.apk)

Testversion für Android ab 11 auf ARM64, ARMv7 und x86_64. Die App verbindet Schichtkalender, freiwillige Standortstichproben und eine optionale Nettovorschau. Die Stichproben zeigen, ob das Telefon am festgelegten Arbeitsort war. Sie belegen weder die genaue Arbeitsdauer noch die Anwesenheit einer bestimmten Person.

## Standortdiagnose · 0.1.10

Unter **Orte → Standortdiagnose und CSV** oder **Info → Standortdiagnose und CSV** sind die automatischen Aufrufe der letzten 24 Stunden zusammengefasst. Das lokale Protokoll ist ab dem Update eingeschaltet. Die Standortautomatik selbst bleibt freiwillig und muss unter Orte aktiv sein. Vor dem Test den genauen Standort und „Immer zulassen“ prüfen. Im Protokoll lassen sich die Aufzeichnung ausschalten und die Einträge löschen.

Über **CSV exportieren** stehen Automatik einschließlich Nachprüfung für 24 Stunden sowie alle Quellen für 24 Stunden oder sieben Tage zur Wahl. Die Zeiträume reichen vom Exportzeitpunkt zurück, auch über Mitternacht hinweg. Auf dem Gerät werden bei Zugriff Einträge über sieben Tage entfernt. Für Test und Live zusammen bleiben maximal 2.500 Einträge. Exportierte Dateien bleiben bestehen.

- Eine Zeile je Aufruf. Start und Ende sind Ortszeiten für Berlin mit UTC-Versatz. Schichttag ist das Datum des Schichtbeginns. Der Zeitraum 00–06 Uhr zählt zur Nachtschicht des Vortags.
- Automatik, Nachprüfung, manueller Test und Live-Vorschau sind getrennt. Auch übersprungene Aufrufe, fehlende Positionen und Abbrüche sind erkennbar. Wenn Android die App nicht aufruft, entsteht keine Zeile. Bei laufenden oder unterbrochenen Prüfungen kann der Abschluss fehlen.
- Die Messzeit gehört zum gewählten Positionswert. Alter und Dauer sind in Millisekunden angegeben. Genauigkeit in Metern ist die Schätzung des Standortdienstes. Kleinere Werte bedeuten geringere geschätzte Unsicherheit. Der Randabstand ist innen positiv und außen negativ. Bei Live zählt der angezeigte Bereich, sonst die gespeicherten Arbeitsorte mit Ausschlussbereich. Trefferfelder zählen belegte halbstündige Zeitfenster.
- Die CSV verwendet UTF-8, Semikolon und Dezimalkomma. Fehlende Messwerte bleiben leer. Es werden keine Koordinaten oder Ortsnamen protokolliert. Die Angaben können dennoch Arbeitszeiten erkennen lassen. Die Standortdiagnose ist von der Einstellungssicherung getrennt.

## Widget für die Schnelleingabe

Über **Info → Widget hinzufügen** oder im Widget-Menü des Startbildschirms **TTN Schicht ändern** auswählen. Tippen öffnet das Eingabefeld, das Mikrofon startet die deutsche Spracheingabe des Geräts. Die App bevorzugt Offline-Erkennung. Der installierte Sprachdienst kann Audio online verarbeiten. Bei fehlender Spracherkennung bleibt die Texteingabe verfügbar. Die App speichert weder Tonaufnahmen noch eine Befehlshistorie.

Eine Änderung pro Eingabe, zum Beispiel „Morgen habe ich frei“, „Freitag Spätschicht“, „Heute bin ich krank“, „Am 24.12. habe ich Urlaub“ oder „Morgen nach Plan“. Die Vorschau zeigt Datum und bisherige sowie neue Schicht. Erst **Speichern** übernimmt die Tagesänderung und aktualisiert die Weckplanung. Der Rhythmus und bestehende manuelle Buchungen bleiben erhalten. „Nach Plan“ entfernt die Tagesabweichung. Bei aktivierter automatischer Kalendersynchronisierung gelten die bereits gewählten Einstellungen.

„Heute“ und „morgen“ beziehen sich auf das Kalenderdatum in Berlin, auch während einer Nachtschicht. Ein Wochentag meint den nächsten passenden Tag einschließlich heute. Ein Datum ohne Jahr meint das nächste Vorkommen einschließlich heute. Für eine zurückliegende Nachtschicht nach Mitternacht das Startdatum oder „gestern“ angeben. Unklare Eingaben werden nicht gespeichert.

## Karte und Live-Standort · 0.1.9

Unter **Orte** den gespeicherten Arbeitsbereich öffnen und **Live-Standort** wählen. Die Vorschau benötigt den genauen Standort und läuft nur bei geöffneter Karte. Der blaue Punkt zeigt die Position des Telefons, der Kreis die gemeldete Genauigkeit. **Zu mir** verschiebt den Kartenausschnitt zur aktuellen Position. Dabei ruft die App die passenden Kartenkacheln vom ausgewählten Anbieter ab.

Die Anzeige bewertet die aktuell geöffnete Fläche. Sie nennt den Abstand zur nächsten Grenze und zeigt **Innerhalb**, **Außerhalb** oder **Unsicher**. Bei einem zu alten Messwert verschwindet der Punkt. Der Arbeitsbereich bleibt während der Vorschau fest. **Live beenden** führt zur Bearbeitung zurück. **Schließen** verlässt die Karte. Die Vorschau speichert keine Standortmessungen und erzeugt keine Arbeitstreffer. Die getrennte Hintergrundprüfung bezieht alle gespeicherten Orte und den optionalen Ausschlussbereich Zuhause ein und läuft nach den bisherigen Regeln.

Die Karte folgt dem ausgewählten Design. **Deckkraft** regelt die Sichtbarkeit der Füllung. Der Wert wird lokal gespeichert und ist Teil der Sicherung unter Design und Datenquellen. Die Flächenangabe in Quadratmetern und Hektar ist eine Näherung für den dargestellten Arbeitsbereich einschließlich aller Teilflächen und abzüglich der Aussparungen. Mit **Ansicht ▾ → Bearbeiten** werden die Eckpunkte sichtbar.

## Arbeitsbereich zeichnen · 0.1.8

1. **Arbeitsort** öffnen, einen Ort bearbeiten oder auf der Karte wählen. Die Suche akzeptiert auch Breite und Länge mit Dezimalpunkt. Ab Zoom 13 kannst du zeichnen. In NRW zeigt **Luftbild NRW** die amtlichen Orthophotos. Außerhalb der Abdeckung zur Straßenkarte wechseln.
2. **Erkennen** wählen und in das Werk tippen. In NRW zuerst **NRW · Nutzungsfläche** probieren. **NRW · Gebäude** sucht stattdessen eine einzelne Gebäudegrenze. Alternativ sucht OpenStreetMap nach passenden Flächen. Nur nach Zustimmung wird der angetippte Punkt bzw. ein kleiner Ausschnitt abgefragt. Kartierte Flächen können mehrere Firmen umfassen. Den Vorschlag vor der Übernahme prüfen.
3. Über das Menü **Kreis ▾** lassen sich auch direkt Eckpunkte setzen oder ein Freihandumriss zeichnen. Die letzte Kante schließt automatisch. Im Modus **Bearbeiten** Punkte ziehen oder auf eine Kante tippen, um einen Punkt einzufügen. Für mehrere Konturen im Menü die passende auswählen. Mit **Punkt löschen** einen Eckpunkt antippen.
4. **+ Fläche** erweitert den Umriss oder fügt ein getrenntes Werksteil hinzu. **− Fläche** schneidet Teile am Rand oder im Inneren heraus. Tippen oder ziehen wirkt wie ein Pinsel. Für große Flächen den Finger zum Ausgangspunkt zurückführen. Für feinere Pinselstriche näher heranzoomen. Über das Werkzeugmenü wieder **Ansicht** wählen. **Rückgängig** nimmt bis zu 40 Änderungen zurück.
5. Mit **Übernehmen** bestätigen und den Ort speichern. Maximal 512 Eckpunkte und 17 Konturen je Ort. Bei zu vielen Punkten den Umriss vereinfachen. Bereits gespeicherte Kreise bleiben beim Update erhalten. Ein neuer Umriss ersetzt den Kreis des bearbeiteten Ortes. Weitere gespeicherte Arbeitsorte zählen zusätzlich.
6. **Standort testen** prüft ohne Buchung. Eine ungenaue Messung an der Grenze ist kein sicherer Treffer. Die angezeigte Genauigkeit ist eine Schätzung, besonders in Hallen. Die Auflösung der Karte verbessert die GPS-Messung nicht.

**Gelände teilen** · Unter Arbeitsort beim gewünschten Gelände **Exportieren** wählen. Die unverschlüsselte JSON-Datei enthält nur die Geometrie, bei Kreisen Mittelpunkt und Radius. Sie offenbart den Ort. Auf dem anderen Telefon **Gelände importieren** wählen, die Karte prüfen und als zusätzlichen Ort speichern. Für die vollständige Sicherung unter Info den Bereich **Orte und Umrisse** aktivieren. Dieser enthält auch gespeicherte Privatorte. Die Standortprüfung danach erneut einschalten.

## Erster Start

Bei einer Neuinstallation fragt der Assistent die Einstellungen einzeln ab. Bei einem Update bleiben die bisherigen Angaben erhalten. Unter **Info → Einrichtungsassistent starten** kannst du ihn jederzeit öffnen. Antworten werden schrittweise gespeichert. „Zurück“ ermöglicht Änderungen. Ohne Nettovorschau werden die Steuerfragen übersprungen.

## Einrichtung sichern und übertragen · 0.1.7

Unter **Info → Sicherung → Daten exportieren** Bereiche auswählen und die JSON-Datei an einem privaten Ort speichern. Sie ist unverschlüsselt und kann Lohn- und Steuerangaben enthalten. Orte und eigene Tageswerte lassen sich gesondert auswählen. Dokumente, GPS-Treffer, verbundene Kalenderkonten und Android-Freigaben werden nicht übertragen.

Beim ersten Start oder unter **Info → Sicherung → Sicherung importieren** die Datei wählen, Vorschau und Bereiche prüfen und mit **Übernehmen** bestätigen. Eine Sicherung mit ausgewähltem Schichtrhythmus beendet den Einrichtungsassistenten. Vorhandene Werte mit gleichem Schlüssel werden ersetzt, andere bleiben erhalten. Datierte Regeln und externe Schichtpläne können Vorrang haben. Lege vor dem Import eine eigene Sicherung an. Es werden nur TTN-Sicherungen im Format 1 bis 2 MiB akzeptiert.

Wecker beim Import ausdrücklich auswählen und Berechtigungen prüfen. Beim Übertragen von Orten die Standortprüfung neu aktivieren. Nach Übernahme von Plan, Lohnregeln, Datenquellen oder Kalendereinträgen den automatischen Kalenderabgleich bei Bedarf nach einer neuen Vorschau einschalten.

Unter **Lohn → Lärm und Temperatur** kann die Berechnung auf erfasste Stunden begrenzt werden. Im Kalender den Tag öffnen und **Zulagenstunden** wählen. Je Zulage zählen höchstens acht Stunden pro Arbeitstag, ohne Eintrag null.

## Dokumente ab Version 0.1.6

Nach dem Einlesen schlägt die App eine Dokumentart vor. Bei Mischbelegen oder unklaren Formaten bitte den passenden Teil wählen und den Leistungsmonat prüfen. Bei früher importierten Dateien einmal „Vorschläge prüfen“ öffnen, um den Abgleich einzurichten.

- **Zeitnachweis** liest nach Möglichkeit Datum, Beginn, Ende, Pause oder Ist-Stunden. Für CSV eignen sich Spalten wie Datum, Kommen, Gehen, Pause, Code und Bezeichnung, getrennt mit Semikolon. Volle Datumsangaben wie 17.11.2026 verwenden. Zeitdauern können als 07:30 oder 7,50 angegeben werden. Ein Dienst über Mitternacht zählt zum Startdatum. Fehlende Pausen, mehrere Einträge pro Datum, unleserliche Zeilen oder andere Formate bitte selbst prüfen.
- **Monatsvergleich** vergleicht vergangene Monate mit dem derzeit eingestellten Kalender samt bestätigten Extras. Die App kennzeichnet abweichende Stunden, Startzeiten mit mehr als einer Stunde Differenz und fehlende Tage. Keine automatische Kalenderkorrektur. Das ist kein vollständiger Nachweis der Anwesenheit.
- **Entgeltabrechnung** zeigt mögliche Stundenwerte mit Originalzeile. Bitte den tatsächlichen Stundensatz wählen. Ein Monatsbetrag oder steuerlicher Grundlohn muss nicht der persönliche Stundenlohn sein. „Nur Beleg merken“ speichert einen Vergleichswert. „Ab diesem Monat anwenden“ ändert den Stundenlohn ab dem gewählten Monat. Frühere bestätigte Belegwerte dienen als Vergleich. Der Hinweis auf eine mögliche Erhöhung ist keine Bestätigung.
- **Schlüssel und Zulagen** unterstützt Listen mit Code und Bezeichnung. Bei passendem Monat vergleicht die App Zeitnachweis und Abrechnung. Gleiche Stunden bei unterschiedlichen Codes sind ein unsicherer Hinweis. Unklare Codes antippen und die Bedeutung prüfen. Bestätigte Zuordnungen gelten geräteweit für diesen App-Datenbestand. Verwende nur Unterlagen derselben Person und desselben Abrechnungssystems. Zum Entfernen den Code erneut antippen. Eine geänderte Zuordnung wird beim erneuten Prüfen berücksichtigt. Auch nach Löschen des Belegs bleiben bestätigte Regeln und Zuordnungen erhalten.

## Besonderheiten und Änderungen

Unter **Dokumente → Besonderheit oder Änderung beschreiben** oder während der Einrichtung eine Regel mit Startmonat eingeben. Die lokale Textklassifikation unterstützt ausgewählte einfache Änderungen wie „Ab 01/2027 beträgt der Nachtzuschlag 25 % vom Ecklohn“ und „Ab Januar 2027 beträgt mein Stundenlohn 24,50 €“. Sie kann keine beliebigen Tarifverträge auslegen. Bei unklaren Angaben bleibt der Text als Entwurf gespeichert. Ein Beleg kann ergänzend eingelesen werden. Danach den Entwurf mit den ermittelten Werten vervollständigen. Vorschläge müssen bestätigt werden. Datierte Änderungen lassen sich einzeln unter Dokumente entfernen.

**Hohe Feiertage** ist eine optionale betriebliche Einstellung unter Lohn. Im Modell zählen Neujahr, Oster- und Pfingstsonntag, der 1. Mai und der 25. Dezember. Bei aktivierter Regel werden Urlaub oder Krankheit an diesen Tagen als H ohne Lohn und ohne Urlaubstag gewertet. Über „Plan ändern“ lässt sich H auch für einen einzelnen solchen Tag wählen. Tatsächlich geleistete und gebuchte Arbeit bleibt vergütet. Fehlende Standorttreffer lösen keinen Abzug aus. Diese Zuordnung vor Verwendung mit dem eigenen Tarif abgleichen.

## Zulagen und Dokumente

Unter **Lohn → Zulagen Schritt für Schritt** oder bei der ersten Einrichtung kannst du einzelne Zuschläge festlegen oder später Dokumente einlesen. Überprüfe auch vorhandene Beispielsätze. Als Grundlage sind feste Euro je Stunde, Prozent vom persönlichen Stundenlohn oder Prozent vom Ecklohn möglich. Die Vorschau zeigt nur den Aufschlag. Bei ungewöhnlichen Eingaben fragt der Assistent nach. Die Prüfung ersetzt keinen Tarifvergleich.

### Lokale Texterkennung

Unter **Dokumente → Beleg fotografieren** die Kamera erlauben. Die App verwendet eine eigene Rückkameraansicht. Das Blatt gerade und gleichmäßig ausleuchten, möglichst nur den Tabellenbereich aufnehmen. In der Vorschau bei Bedarf drehen und **Lokal lesen** antippen. Das Foto wird nicht in die Galerie geschrieben.

Alternativ unter **Bild oder Dokument auswählen** ein Foto, einen PDF-Scan oder eine Textdatei öffnen. Die Erkennung ist auch während der Einrichtung verfügbar. Für lokale Dateien braucht die OCR keine Internetverbindung. Bei Dateien aus einem Cloud-Ordner kann der gewählte Dateianbieter das Original herunterladen. Für reine Offline-Nutzung eine bereits auf dem Gerät vorhandene Datei verwenden.

Unterstützt werden vom Gerät lesbare Fotos (z. B. JPEG und PNG), PDF, TXT und CSV. Grenzen sind 20 MB beim Dateiimport, bei Text 2 MB, bei PDF 30 Seiten. Ab Android 15 nutzt die App zuerst die PDF-Textebene und liest Seiten ohne erkannte Sätze als Bild. Auf älteren unterstützten Geräten liest sie jede Seite als Bild. Bei gespeicherten PDFs kann man die OCR für alle Seiten manuell starten.

Das deutsche Sprachmodell ist in der APK enthalten. Tesseract arbeitet direkt auf dem Smartphone. Fotos, PDF-Inhalte und erkannte Zeilen werden von der App nicht an Server gesendet. Unter Info stehen die Lizenzen. Karten- und Updatefunktionen verwenden weiterhin ihre eigenen Internetverbindungen.

Die App sucht pro Zeile eine Bezeichnung oder bekannte SAP-Lohnart zusammen mit genau einem Satz wie „Spätarbeit 12,5 % vom Ecklohn“ oder „Lärmzulage 0,21 €/h“. Die Zuordnung kann bei anderen Betrieben abweichen. Fehlt die Bezugsbasis, ist die Annahme markiert. Verteilte PDF-Spalten, reine Summen oder mehrere Sätze in derselben Zeile können eine manuelle Eingabe erfordern.

Bitte vor allem Dezimalstellen, Einheiten, Zuordnung und Berechnungsbasis mit dem Original vergleichen. Über **Erkannten Text prüfen** lassen sich Zahlendreher und Zeilenumbrüche vor einer erneuten Auswertung korrigieren. Die Korrektur ändert das Original nicht. Nur ausgewählte Vorschläge werden übernommen. Pro Zulagenart ist eine Alternative möglich. Nicht ausgewählte Einstellungen bleiben unverändert. Bei erkannten Dokumenten oder Codes speichert die App die vollständige Eingabe lokal, auch wenn du die Vorschläge verwirfst. Unter Dokumente kannst du die Datei erneut prüfen oder löschen. Übernommene Sätze bleiben beim Löschen einer Datei erhalten. Dokumente werden nicht hochgeladen.

## Kalender

Die App startet im aktuellen Monat. Den Tag antippen, um Plan oder Anwesenheit zu bearbeiten. F steht für Früh (06–14 Uhr), S für Spät (14–22 Uhr), N für Nacht (22–06 Uhr), der Strich für frei. Es gilt deutsche Ortszeit. Die Nacht zählt zum Datum des Schichtbeginns. Ein Haken zeigt erfasste Arbeit an, ein Punkt einzelne unbestätigte Treffer. Die Buchstaben zeigen weiter den Plan.

Unter dem Monat stehen Rückfragen und der Tagesstatus. Beim Monats-CSV-Export entstehen drei Zeilen je Kalendertag mit Plan, Zeitfenster, Status und Trefferzahl, ohne Koordinaten.

## Rhythmus

Die Vorgabe für Gruppe 2 ist zweimal Früh, zweimal Spät, zweimal Nacht und vier freie Tage. Die fünf Gruppen sind um zwei Tage versetzt. Am 1. September 2026 beginnt für Gruppe 2 die erste Spätschicht.

Unter **Eigenen Rhythmus anlegen** einen Namen und ein Referenzdatum wählen, dann die Tage der Reihe nach antippen. Die Folge wiederholt sich in beide Richtungen. Bis zu zehn eigene Folgen lassen sich speichern, bearbeiten, aktivieren und löschen. Es gilt jeweils ein Rhythmus für den ganzen Kalender. Tagesänderungen und manuelle Entscheidungen bleiben bestehen. Die Standortprüfung verwendet denselben Plan wie der Kalender.

## Netto am Monatsende

Unter **Lohn → Nettovorschau einrichten** die Angaben der Abrechnung übernehmen. Nach dem Speichern steht die geschätzte Auszahlung oben im Kalender. Antippen öffnet die Aufschlüsselung. Unter **Lohn** kann man die Vorschau ausschalten und das lokale Steuerprofil separat löschen. Der CSV-Export enthält keine Steuerdaten.

Die Berechnung verwendet für alle Monate den [Programmablaufplan des BMF 2026](https://www.bmf-steuerrechner.de/interface/pseudocodes.xhtml) für laufenden Arbeitslohn und reguläre gesetzliche Sozialversicherung. Steuerklasse, Faktor IV, Kirchensteuersatz, Kinderfreibeträge, Freibetrag und Hinzurechnung nach ELStAM eintragen. Für die Pflegeversicherung zählen Elternstatus, berücksichtigungsfähige Kinder unter 25 und Beschäftigung in Sachsen separat. Bei der Krankenkasse den vollen Zusatzbeitrag angeben. Beispielwert 2,9 %. Nettoabzüge und Nettozahlungen ändern nur die Auszahlung.

Die optionale Schätzung für [begünstigte Zuschläge](https://www.gesetze-im-internet.de/estg/__3b.html) rechnet mit den acht Planstunden, dem Stundenlohn als Grundlohn, NRW-Feiertagen und getrennten Grenzen für Steuer und [Sozialversicherung](https://www.gesetze-im-internet.de/svev/__1.html). Zuschläge für Spät- und Nachtarbeit werden nur innerhalb der Nachtzeiten berücksichtigt, Samstagszuschläge bleiben regulär abgabenpflichtig. Tatsächliche Arbeitszeiten und die Abrechnung des Betriebs können abweichen. Andere Steuerjahre, Mini- und Midijobs, private Krankenversicherung, Altersentlastung, Sonderzahlungen und zeitversetzt abgerechnete Zulagen sind nicht gesondert modelliert.

## Lohn

Zuerst den Beispielwert für den persönlichen Stundenlohn ändern. Den tariflichen Ecklohn separat einstellen. Über die Untermenüs lassen sich Urlaubszulage, Lärm, Temperatur, eigene Zulage, Schicht-, Wochenend-, Feiertags- und Mehrarbeitszuschläge ändern. Die Vorgaben sind Modellwerte. Basiswerte gelten für alle Monate. Datierte Änderungen haben ab ihrem Startmonat Vorrang.

Das Planbrutto geht von acht Stunden je Schicht aus. Es berücksichtigt geplante Tage und zugeordnete Zusatzschichten. Bei AZK entfallen acht Stunden zusätzlicher Grundlohn, die Mehrarbeitszuschläge bleiben bestehen. Der Zuschlag bei ausgezahlter Mehrarbeit ist anfangs ausgeschaltet. Ungeklärte Extras, kurze Wechsel, Wegestunden, Sonderzahlungen und Rückrechnungen sind nicht eingerechnet. Krankheit und Schulung sind vereinfacht angesetzt. Das Ergebnis ist eine unverbindliche Vorschau.

## Orte

1. **Auf Karte wählen** funktioniert auch von zu Hause. Eine Adresse oder Koordinaten mit Dezimalpunkt eingeben, Ziel antippen oder die Karte verschieben und ab Zoom 13 die Mitte übernehmen. Ort benennen und speichern. Die Adresse wird über den Geocoderdienst des Geräts gesucht. Bei fehlendem Dienst die Karte direkt bedienen. Alternativ am Arbeitsplatz GPS verwenden.
2. Bis zu fünf Arbeitsorte sind möglich. Kreise haben anfangs 300 m Radius und können einzeln angepasst werden. **Standort testen** prüft die gespeicherten Arbeitsbereiche ohne Buchung. Änderungen an den Arbeitsorten oder am Radius setzen offene Treffer zurück.
3. **Automatik einschalten** und der Erkennung zustimmen. Zuerst den genauen Standort erlauben, danach „Immer zulassen“ selbst auswählen. Je nach Android-Version unter App-Info → Berechtigungen → Standort. Die App prüft die Freigabe und startet bei erfolgreicher Rückkehr. Falls der Vorgang unterbrochen wurde, erneut „Automatik einschalten“ wählen.
4. Für Stichproben auch an freien Tagen **Auch Zusatzschichten erkennen** einschalten. Das umfasst dann alle drei Zeitfenster, auch in der Freizeit. Ohne diese Option prüft die App nur geplante Arbeitsschichten. Für eine Meldung am Handy Benachrichtigungen erlauben.
5. Unter Kalender → Tagesstatus die letzte automatische Prüfung kontrollieren. Bei fehlenden Prüfungen Gerätestandort, Berechtigungen und Akku-Beschränkungen prüfen.

Android plant etwa alle 45 Minuten eine Gelegenheit zur Prüfung ein. Der Zeitpunkt kann sich verschieben. Ein Treffer erfordert eine frische Position mit ausreichender Genauigkeit innerhalb eines Arbeitsbereichs. Überlappt der Genauigkeitskreis eine Grenze, versucht die App nach frühestens fünf Minuten eine weitere Messung. Android kann beide Termine verschieben. Bei geplanten Diensten bestätigen zwei sichere Treffer in verschiedenen Halbstunden mit mindestens 30 Minuten Abstand ohne erfassten Austritt die Schicht. Das belegt keine durchgängige Anwesenheit. Fehlende Messungen lassen den Eintrag offen.

## Ungeplante Schicht

Außerhalb des Plans reichen zwei Treffer in verschiedenen Halbstunden mit mindestens 30 Minuten Abstand für eine Rückfrage. Wird vorher ein Austritt gemessen, kann auch ein kurzer Besuch zur Prüfung erscheinen. Ohne Bestätigung gibt es keinen Arbeitshaken und keine zusätzliche Vergütung. Bei privatem Besuch „Nein“ auswählen. Bei einem erkannten Aufenthalt erscheint eine Rückfrage im Kalender und, wenn erlaubt, eine Benachrichtigung. Zeitfenster und Buchungsart prüfen, dann bestätigen. Zur Wahl stehen Auszahlung, Arbeitszeitkonto, Schichttausch, Schulung, sonstiger Einsatz und „Nicht gearbeitet“. Der Vorschlag wechselt nach zwei bereits zur Auszahlung zugeordneten früheren Extras desselben Monats zum Arbeitszeitkonto. Die Auswahl ist änderbar. „Später“ hält die Frage offen. Manuelle Entscheidungen haben Vorrang.

Eine Schulung kann über eine Rückfrage oder über **Kalender → Tag → Schulung erfassen** gebucht werden. Startfenster auswählen und 15 bis 480 bezahlte Minuten bestätigen. Für künftige Schulungen im Tagesplan „Schulung“ wählen. Im selben Zeitfenster ersetzt die Schulung die Schicht zum Grundlohn. Kurze Besuche können zwischen den Stichproben liegen. Längere Besuche können mehrere Rückfragen erzeugen. Die Gesamtdauer nur einmal erfassen.

Unter **Arbeitsort** kannst du freiwillig dein Zuhause als Ausschlussbereich speichern. Innerhalb von 100 m zuzüglich Messunsicherheit werden keine Arbeitstreffer gewertet. Bei überlappenden Orten diese Funktion weglassen.

## Info und Datenschutz

Unter Info stehen Systemdesign, Pearl und Obsidian, die Updateprüfung und das Löschen der lokalen Daten zur Verfügung. Beim Start fragt die App nach frühestens 24 Stunden seit der letzten erfolgreichen Prüfung eine kleine Versionsdatei von GitHub ab. Die Prüfung lässt sich deaktivieren. Installation nach Bestätigung über Android.

Die Standorterkennung ist anfangs aus. Lokal gespeichert werden Arbeitsorte, Radius, Lohnparameter, Schichtpläne, Korrekturen, Zeitfelder, erster und letzter Treffer pro Schicht sowie der letzte Prüfstatus. Kein GPS-Streckenprotokoll. Kein Zugriff auf ATOSS. Die Kartenansicht lädt bei Benutzung Kartenkacheln von [OpenStreetMap](https://www.openstreetmap.org/copyright) oder Luftbilder von Geobasis NRW und speichert sie zeitweise im Cache. Der Kartenanbieter erhält dadurch den angezeigten Ausschnitt und Verbindungsdaten. Adresssuchen können Anfragen an den Geocoderdienst auslösen. Android-Standortdienste können eigene Netzwerkdienste verwenden. An GitHub gehen bei Updateabrufen Verbindungsdaten, keine Arbeitsorte, Löhne oder Schichtpläne. Exportierte Dateien bleiben nach dem Löschen der App-Daten erhalten.

## Kartendaten und Lizenzen

- [OpenStreetMap-Mitwirkende](https://www.openstreetmap.org/copyright) · ODbL. Optionale Abfrage über [Overpass](https://overpass-api.de/) und bei Fehlern [Private.coffee](https://overpass.private.coffee/). Bei fehlender Kartierung oder nicht verfügbarem Dienst bitte selbst zeichnen.
- Geobasis NRW · [Digitale Orthophotos](https://www.wms.nrw.de/geobasis/wms_nw_dop?SERVICE=WMS&REQUEST=GetCapabilities) und [ALKIS vereinfacht](https://www.wfs.nrw.de/geobasis/wfs_nw_alkis_vereinfacht?SERVICE=WFS&VERSION=2.0.0&REQUEST=GetCapabilities) · [Datenlizenz Deutschland – Zero 2.0](https://www.govdata.de/dl-de/zero-2-0).
- [JTS Topology Suite 1.20.0](https://github.com/locationtech/jts) · Eclipse Distribution License 1.0, Lizenztext in der App unter Info.

Die Standortprüfung im Hintergrund berechnet die Lage lokal. Sie fragt keine Kartendienste ab.
