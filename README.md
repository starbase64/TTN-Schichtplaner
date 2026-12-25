# TTN Schichtplaner

[Änderungsprotokoll](CHANGELOG.md)

[Android-App herunterladen · 0.5.8](https://github.com/starbase64/TTN-Schichtplaner/raw/refs/heads/main/TTN-Schichtplaner.apk)

Testversion für Android ab 11 auf ARM64, ARMv7 und x86_64. Die App verbindet Schichtkalender, freiwillige Standortstichproben und eine optionale Nettovorschau. Die Stichproben zeigen, ob das Telefon am festgelegten Arbeitsort war. Sie belegen weder die genaue Arbeitsdauer noch die Anwesenheit einer bestimmten Person.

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
- Für aktuelle Sicherungsoptionen siehe Version 0.5.2.
- Bei einer Neuinstallation die neueste lesbare Sicherung prüfen oder den Ordner erneut freigeben. Verschlüsselte Dateien werden nach Passworteingabe überprüft. Alternativ eine Datei wählen oder ohne Backup die Einrichtung starten. Frühere unverschlüsselte Sicherungen bleiben importierbar. Alte Versionen können neue Sicherungen nicht öffnen. Vor dem Import Bereiche und Ersetzungen prüfen. Bei unvollständiger Einrichtung verbleibende Schritte abschließen.
- Seit 0.3.2 außerdem erweiterte Sprachbefehle mit Vorschau, Schichtverlegung, Zeitkonten, SAT, Sonderurlaub, Arbeitszeitregelungen, Winterurlaubsprüfung und Rückrechnungsvergleich. Ansprüche und Entgeltwerte vor Übernahme prüfen.

## Schichtfarben · 0.3.2

Nach der Schichtauswahl zeigt der Assistent die nächsten zehn Tage des Rhythmus ab heute. Einzelne Abweichungen wie Urlaub bleiben in der Kalenderansicht sichtbar. **OK** übernimmt die angezeigte Zuordnung. Für eine spätere Änderung öffne **Menü → Schichtrhythmus → Schichtfarben**. Ein Neustart der Einrichtung ist dafür nicht nötig.

1. **Bearbeiten** antippen und die gewünschte Schicht auswählen.
2. Farbvorschlag wählen, Farbton, Sättigung und Helligkeit einstellen oder den Hex-Code antippen. Der Streifen zeigt die Originalfarbe, das Beispiel darüber die lesbare Kalenderdarstellung.
3. **Übernehmen** drücken, bei Bedarf weitere Farben ändern und mit **Speichern** bestätigen. **Abbrechen** verwirft den Entwurf. **Standard** setzt eine Farbe zurück, **Alle Standardfarben** die gesamte Auswahl.

Früh-, Spät- und Nachtschicht, Frei, Urlaub, Krank, Schulung, Mehrarbeit, Schichttausch und unbezahlter hoher Feiertag haben eigene Farben. Die Wochen- und Monatsansicht markieren erfasste Schulungen mit L, Mehrarbeit mit M und die gemeinsame Kategorie Schichttausch / regulär mit T. Bei M und T bleibt das Plankürzel vor dem Punkt stehen. Bei mehreren Zuordnungen hat Schulung Vorrang vor Mehrarbeit und dann Tausch. Die Tagesdetails zeigen die einzelnen Einträge.

Schichtfarben gelten unabhängig von der Akzentfarbe für alle Rhythmen und beide Designs. Das Backup enthält sie unter **Design und Datenquellen**.

## Akzentfarbe und Kacheln · 0.3.1

Unter **Menü → Akzentfarbe** oder **Info → Akzentfarbe** öffnet sich die eigene Übersicht mit Farbreglern. Wähle eine der sieben Farben oder verschiebe Farbton, Sättigung und Helligkeit. Ein Tipp auf den Farbcode öffnet die Eingabe für einen eigenen Wert wie `#2368ED`. Die Vorschau zeigt die Änderungen sofort. Die angezeigten Karten sind währenddessen zur Ansicht gesperrt.

**Speichern** übernimmt die Auswahl, **Abbrechen** verwirft sie. Für die ursprüngliche Farbe auf **Standard** und dann **Speichern** tippen. Die Auswahl gilt für Pearl, Obsidian und den Systemmodus. Die App passt die Helligkeit für den Kontrast an. Schichtfarben und Warnungen behalten ihre Bedeutung. Die Sicherung enthält die Akzentfarbe unter **Design und Datenquellen**.

Im Menü und unter Info führen Kacheln mit Symbolen und kurzen Beschreibungen zu den Einstellungen. Auch die Schichtauswahl im Einrichtungsassistenten zeigt Kacheln. Bei großer Schrift oder schmalem Bildschirm werden weniger Spalten angezeigt.

## Übersicht und Widget-Stapel · 0.3.0

Die untere Leiste lässt sich seitlich verschieben. Ein Tipp auf einen Bereich zentriert ihn. Das Menü links neben der Übersicht bündelt die Einstellungen. Rechts öffnet der Kalender den ganzen Monat.

Die neue Vorlage zeigt den geplanten Schichtfortschritt, einen Stapel mit Woche, drei Tagen und Monat, die optionale Auszahlung mit Info, Wecker, letzten Standortstatus und Schnelleingabe. Die Zeit bezieht sich auf den Plan. Bei einer laufenden Nachtschicht bleibt der Vortag bis 06 Uhr maßgeblich. Die Standortkarte zeigt den letzten Prüfzeitpunkt.

**Vorhandenes Layout behalten oder wechseln** — Ein gespeichertes Layout hat Vorrang. Unter **Bearbeiten → Optionen → Vorlage · Übersicht 0.3** lässt sich die neue Anordnung ausprobieren. Abbrechen verwirft den Entwurf. Wer die bisherige individuelle Anordnung später wiederherstellen möchte, kann sie vor dem Speichern über Info sichern.

Ein Tipp auf einen Tag öffnet die Schichtauswahl. Erst nach Bestätigung wird gespeichert. Schulung, Mehrarbeit und Tausch führen zur weiteren Eingabe. Mehrarbeit wird ab Schichtbeginn erfasst. Über **Tagesdetails und Korrekturen** oder langes Drücken im Kalender bleiben die bisherigen Funktionen erreichbar. Im Monatsraster wechselt Wischen den Monat, am Titel den Stapel. Das Mikrofon öffnet die Spracheingabe.

Unter **Menü** liegen Tagesstatus, Schnelleingabe, Dokumente, Monats-CSV sowie die Einstellungen für Schichtrhythmus, Lohn, Wecker, Orte und Datenquellen. **Info** enthält unter anderem Backup, Design und Updates. Die bisherige Schnellzugriffskarte zeigt jetzt die heutige Schicht. Antippen öffnet die Schnelleingabe.

1. Oben auf **Bearbeiten** tippen. Die Übersicht bleibt sichtbar.
2. Eine Karte kurz antippen, um Farbe, Position oder bei geeigneten Karten die Breite zu ändern.
3. Eine Karte gedrückt halten und ein Widget zum Stapel hinzufügen. „Verschieben“ übernimmt ein bereits sichtbares Widget mit seiner Farbe aus der bisherigen Position.
4. Zum Wechseln im Stapel seitlich wischen. Auch im Kalenderraster wechselt die Wischgeste beim Bearbeiten das Widget. Kurz antippen bearbeitet die gerade sichtbare Seite. „Im Stapel zuerst“ legt die Startseite des Stapels fest.
5. Mit **+ Widget** eine ausgeblendete Karte separat hinzufügen. Unter **Optionen** gibt es Rückgängig und Vorlagen. **Speichern** übernimmt den Entwurf.

Außerhalb des Bearbeitungsmodus gilt Folgendes. Im Stapel über die Überschrift wischen oder sie antippen. Im Monatsraster wechselt Wischen den Monat. Die Drei-Tage-Ansicht beginnt im aktuellen Monat mit heute, sonst am Monatsersten. „Nächste Schicht“ richtet sich immer nach dem heutigen Datum. Auf der Startseite erscheint die untere Leiste nach einer kurzen Scrollpause wieder.

Das Layout gehört zum Sicherungsbereich „Design und Datenquellen“. Alte Sicherungen bleiben lesbar. Das separate Android-Widget für die Schnelleingabe bleibt unverändert.

## Formulare und Karten · 0.2.4

Die Karte passt den Platz für Werkzeuge dem Inhalt an. Bei geringer Bildschirmhöhe lässt sich der Werkzeugbereich nach oben wischen. Zoom und Übernehmen bleiben unten erreichbar.

Bei der Sicherung zeigt „Lohnwerte anzeigen“ die einzelnen Beträge und Zuschläge. Ein- und Ausklappen ändert die Auswahl der zu sichernden Bereiche nicht. In langen Formularen lässt sich der Inhalt unabhängig von den Schaltflächen bewegen. Auf schmalen Bildschirmen können die Aktionen untereinander stehen.

## Aktualisieren und Sicherungen finden · 0.2.3

**Von älteren Versionen wechseln** · Oben die APK laden und über die vorhandene App installieren. Vorher unter Info eine Sicherung anlegen. Bei abweichender Signatur die alte App behalten und zuerst die Herkunft der APK prüfen.

**Ab 0.2.3** · Beim Öffnen prüft die App auch während der Ersteinrichtung die Versionsdatei auf GitHub. Eine zuvor abgeschaltete automatische Prüfung bleibt aus. Unter Info kann man jederzeit manuell prüfen. Die Einrichtung funktioniert auch offline. GitHub erhält bei den Abrufen die Verbindungsdaten.

Bei einem Angebot „Herunterladen“ wählen und ggf. in Android die Installation für TTN Schichtplaner freigeben. Die App prüft Paketnamen, Version und Signatur und startet die Android-Installation. Eine Systemabfrage bitte bestätigen. Nach erfolgreichem Update versucht die App wieder zu öffnen. Falls Android das verhindert, die Benachrichtigung antippen oder die App selbst öffnen.

**Sicherung importieren** · Unter Info → Sicherung oder beim Erststart die Sicherung wählen und die Bereiche vor Übernahme prüfen.

## Kartenstart · 0.2.2

Unter „Wo arbeitest du?“ auf „Auf Karte wählen“ und danach „Karte öffnen“ tippen. Bei einem abgefangenen Kartenfehler kehrt die App zur Einrichtung zurück. „Fehler kopieren“ übernimmt Version, Schritt, Fehlerklasse und Codepositionen in die Zwischenablage. Alternativ „Später“ wählen und über „Orte“ fortfahren.

## Stundenlohn · 0.2.1

Im Assistenten „Stundenlohn eingeben“ wählen. Persönlichen Bruttostundenlohn ohne Zuschläge und danach die Wochenstunden laut Vertrag eingeben. Die App schätzt den festen Monatslohn im vorhandenen Modell mit Stundenlohn × Wochenstunden × 152 ÷ 35. Ein gerundeter Stundenlohn kann kleine Abweichungen verursachen. Der direkte Monatsbetrag bleibt wählbar. Bei vorhandener Einrichtung unter Lohn → Festlohn aus Stundenlohn berechnen. Änderungen erst nach Bestätigung.

## Kurzstart für Kollegen und Kalender-Info · 0.1.15

Beim ersten Start Schicht 1 bis 5 wählen oder eine Sicherung importieren. „Nur Kalender“ überspringt Lohn und Steuern. Die freiwillige Standortprüfung lässt sich später unter Orte einrichten. Ein vorhandener Geländeexport kann importiert werden. Persönliche Standorte und Schichtnummern sind nicht voreingestellt.

Die Neuinstallation verwendet den Zehntagesrhythmus, NRW, das Festlohnmodell und die hinterlegten Schicht- und Mehrarbeitssätze mit 18 € Ecklohn (Stand 2026). Der Assistent fragt persönliche Wochenstunden und Festlohn ab. Arbeitsplatzzulagen sind nur bei individuell eingetragenen Stunden und Sätzen berücksichtigt. Die Wegeregel für Schulungen an freien Tagen ist auf höchstens zwei Zusatzstunden bei maximal acht Stunden insgesamt voreingestellt. Abweichungen unter Lohn prüfen. Individuelle Feiertagsausfälle, Bereitschaft und Sonderfälle werden im Kurzstart nicht pauschal angenommen.

Der Assistent richtet die nächste Oktoberzahlung ein, ab November also die des Folgejahrs. Die Schätzung verwendet den bestätigten Satz, geplante reguläre Schichten Januar–Juni und vollen Anspruch. Für andere Grundlagen oder frühere Jahre **Lohn → Sonderzahlungen** öffnen. Design folgt zunächst dem System. Design und Datenquellen lassen sich unter Info ändern. Bestehende Installationen behalten ihre Einstellungen.

Im Kalender öffnet **Info** neben der Überweisung die Einzelbeträge. Die Jahressonderzahlung wird brutto ausgewiesen und ist im Gesamtbrutto enthalten. Die Planansicht führt Abzüge einzeln auf. Bei einer importierten Abrechnung zeigt die App die Differenz zwischen Gesamtbrutto und gesetzlichem Netto als Summe. Die Jahressonderzahlung aus dem Beleg stammt aus den Lohnarten 6440 und 644J desselben Leistungsmonats. Bei fehlenden Einzelzeilen wird kein Betrag aus dem Plan als Belegwert ausgegeben. Wenn die Nettovorschau ausgeschaltet ist, bleibt der Kalender ohne Beträge.

## Stahl NRW und Jahreszahlungen · 0.1.14

Die neue Auswahl „Schicht 1“ bis „Schicht 5“ erhält deinen bisherigen Rhythmus. Eine bestehende Einrichtung bleibt beim Update im bisherigen Stundenmodell. Wähle unter **Lohn → Festlohn Stahl NRW einrichten** den festen Bruttomonatslohn und die vertragliche Wochenzeit. Der angezeigte Monat ist der Startmonat. Der persönliche Stundensatz P ergibt sich aus dem Monatslohn geteilt durch (Wochenstunden × 152 / 35). Der Ecklohn bleibt separat einstellbar. Für Zeiten und Urlaub gelten die spezifischen Hinweise dieses Abschnitts vor den älteren Versionsbeschreibungen.

Unter **Lohn → Monatswerte und Verrechnung** kannst du den vollen Satz § 20, § 7.2, steuerlichen Grundlohn, Soll, unbezahlte Stunden, Nettoverrechnung, bestätigte 2160-Stunden und kumuliertes laufendes Steuerbrutto ergänzen. Ein vorliegender Beleg hat Vorrang. Beim Festlohn bleiben Urlaub und Krankheit im Grundbetrag enthalten. Nur der Aufschlag aus § 20 kommt hinzu. Ohne aktuelle Belegwerte schätzt die App den Aufschlag aus den letzten beiden verfügbaren Differenzen D minus P mit Gewichten 3 zu 1. Für Z nutzt sie bis zu sechs Differenzen Z minus P aus zwölf Vormonaten. Bei fehlendem Soll bleibt eine Kürzung offen. Die Schätzung kennt keinen automatischen Anspruch auf den betrieblichen Feiertagszuschlag.

Unter **Lohn → Sonderzahlungen → Jahressonderzahlung** wählst du Jahr und Zahlmonat. Die freiwilligen Fragen zur IG Metall beziehen sich auf die betriebliche Stichtagsregel vom 11.07.2025 gemäß bereitgestellter Zusammenfassung des Sanierungstarifvertrags vom 01.12.2025, § 3 Nr. 5.1. Bei Unsicherheit kannst du den Vorschlag 100 % anpassen. Die Meldung beim Arbeitgeber ist eine Orientierung für die Abwicklung. Die App prüft keine Anspruchsberechtigung und speichert keine Antworten zur Mitgliedschaft. Änderungen gelten je Jahr. Ältere Dauereinstellungen gelten weiter, bis eine Auswahl für das betreffende Jahr vorliegt.

Für die tarifliche Berechnung werden die anrechenbaren Verdienste und Stunden von Januar bis Juni ohne Mehrarbeit, der Anspruchsanteil und die vertragliche Wochenzeit benötigt. Unter 40 Stunden ist ein Vergleichsbetrag erforderlich. Alternativ sind ein Festbetrag, ein manueller Bezugsbetrag oder bei Festlohn eine Näherung aus dem Schichtplan mit vollem Anspruch möglich. Die Planschätzung nutzt die im ausgewählten Monat eingestellten Sätze. Weitere Zahlungen wie Urlaubsgeld behalten die jährliche Wiederholung.

**Belege und Diagnose** – Die Überweisung eines importierten Hauptbelegs erscheint bei aktivierter Nettoanzeige im Kalender. Unter Lohn stehen Beleg, Verrechnung, sonstiger Nettosaldo und Planrechnung getrennt. „Abrechnung erfassen“ erfasst einen Monatskopf manuell. Strukturierte Sicherungen können zusätzlich ausgewählte Buchungszeilen pro Abrechnungsmonat enthalten. Erneuter Import ersetzt den gewählten Monatsbestand und addiert ihn nicht erneut. Die Detailansicht saldiert nach Leistungsmonat. OCR liefert weiterhin Vorschläge. Eine automatische Vollrekonstruktion beliebiger R-PDFs ist nicht enthalten. Die erste Vorschau beim Öffnen des aktuellen Monats mit Lohndaten vor einem Belegimport wird lokal festgehalten. Bei späterem Erststart ist das keine rückwirkende Prognose zum Monatsersten.

**Grenzen** – Die Vorschau verwendet den BMF-Rechenstand 2026 auch außerhalb dieses Jahres. Für Sonderzahlungen bleiben die Hochrechnung des Steuerbruttos und die Beitragsgrenzen geschätzt. Regelmäßige Schichten folgen dem 06/14/22-Uhr-Raster in Europe/Berlin einschließlich Sommerzeitwechsel. Individuelle Pausen und beliebige Istintervalle werden noch nicht vollständig in die Vergütung übernommen. Kurzarbeit, Rufbereitschaft, besondere Zeitkonten und weitere lokale Ausnahmen erfordern gesonderte Prüfung. Keine persönlichen Belege oder Signierschlüssel in das öffentliche Projekt übernehmen.

## Live-Karten unter Orte · 0.1.13

Öffne **Orte** und erlaube den genauen Standort. Die beiden Karten zeigen denselben blauen Standortpunkt mit Genauigkeitskreis. Die grüne Fläche entspricht dem ausgewählten Arbeitsort, der violette Kreis dem 100-Meter-Bereich um Zuhause. Im Modus **Übersicht** passen Ort und Standort gemeinsam ins Bild. **Gelände** oder **Zuhause** zeigt den gespeicherten Bereich im Detail. **Bei mir** zeigt die unmittelbare Umgebung deiner Position. In einer Detailansicht kann der andere Ort außerhalb des Bildes liegen.

**Innerhalb** bedeutet, dass auch der Genauigkeitskreis in die Fläche passt und die gemeldete Genauigkeit höchstens 150 m beträgt. **Außerhalb** bedeutet, dass der gesamte Kreis außerhalb liegt. An der Grenze kann **Unsicher** erscheinen. Die Meterangabe misst die Entfernung zum nächsten Rand, auch an Aussparungen. Die Kopfzeile berücksichtigt alle Arbeitsorte und den Ausschlussbereich Zuhause. Eine positive Live-Messung löst keine Zeitbuchung aus.

Die Vorschau fragt zwölf Sekunden nach Abschluss einer Messung erneut ab und blendet über 45 Sekunden alte Positionen aus. Unter **Pausieren** oder beim Verlassen von Orte endet die Vorschau. Die Hintergrundprüfung läuft unabhängig nach ihrer eigenen Einstellung. Bei aktiver Diagnose erscheinen Vorschauen als „Orte live“ im CSV.

Die lokale Ansicht zeichnet die Flächen auf einem Raster. **Straßenkarte** aktiviert nach Zustimmung für beide Ansichten OpenStreetMap. Dabei gehen angeforderte Kartenausschnitte und die IP-Adresse an den Kartenanbieter. Die Auswahl bleibt auf dem Gerät erhalten. **Karte aus** wechselt zum Raster.

## Kalender und Sonderzahlungen · 0.1.12

Wische im Kalender nach links zum Folgemonat und nach rechts zum Vormonat. „Heute“ führt zum aktuellen Monat. Über „Monat wählen“ kannst du direkt zu einem Datum springen.

Weitere Sonderzahlungen lassen sich unter Lohn einrichten. Öffne bei bestehender Einrichtung „Lohn → Sonderzahlungen“. Wähle Jahressonderzahlung, Urlaubsgeld oder eine weitere Zahlung. Bestimme monatlich wiederkehrende Zulagen separat. Urlaubsgeld und weitere Zahlungen gelten jeweils einmal im ausgewählten Monat ab dem Startjahr und wiederholt sich jährlich. Für diese zwei Zahlungen ersetzt eine neue Einstellung auch frühere Planannahmen. Bei jährlichem Urlaubsgeld prüfe, ob dieselbe Leistung bereits im Stundensatz der Urlaubszulage enthalten ist.

Gib den festen Bruttobetrag oder den Prozentsatz und den zu 100 % gehörenden Bruttobetrag ein. Ohne Bezugsbetrag bleibt der Eintrag offen. Die Zahlung verändert keine Arbeitsstunden. Die Abschätzung nutzt die Berechnung sonstiger Bezüge im BMF-Programmablaufplan 2026 mit zwölf gleichen laufenden Monatsverdiensten und berücksichtigt frühere konfigurierte Zahlungen. Für Beitragsgrenzen wird ein durchgehendes Arbeitsverhältnis ab Januar mit gleichbleibendem laufendem Monatsverdienst angenommen. Vorjahreszuordnung, unterjährige Wechsel, Rückrechnungen und schwankende Verdienste können zu Abweichungen führen. In der Sicherung gehören die Einstellungen zu Lohn und Zulagen.

## Schulungen und Wegestunden · 0.1.11

Unter **Lohn → Schulung am freien Tag** kann eine betriebliche Regel aktiviert werden. Sie gilt auch für bereits eingetragene Schulungen. Die Grundeinstellung ist aus. Bei der anteiligen Variante bezahlt die App bis zu zwei zusätzliche Stunden und begrenzt die Summe auf acht Stunden. Die zweite Variante berücksichtigt zwei volle Wegestunden ausschließlich bei höchstens sechs Stunden Schulung. Maßgeblich ist der persönliche Stundenlohn. Die Zeitnachweise enthalten nur die Schulungsdauer. Im Lohn erscheint die Wegvergütung separat.

Im Widget funktioniert beispielsweise „Morgen habe ich eine Schulung von 8 bis 14 Uhr“. Die Zeitspanne zählt als bezahlte Dauer ohne Pausenabzug. Möglich sind 15 Minuten bis acht Stunden am selben Kalendertag. Bei expliziter Angabe „mit zwei Wegestunden“ gilt bei deaktivierter Automatik für diesen Termin die anteilige Variante. Prüfe das Datum, die vergüteten Minuten und den bisherigen Plan vor dem Speichern. Die automatische Regel setzt einen vorher freien Tag voraus. Nach Bestätigung über den Kalender ersetzt die erfasste Dauer die geplante Schulungszeit. Für mehrere Schulungsabschnitte am selben Tag gilt die Wegeregel einmal auf die summierte Dauer.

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

Für verschlüsselte Sicherungen siehe 0.5.0. Dokumente, GPS-Treffer, verbundene Kalenderkonten und Android-Freigaben werden nicht übertragen.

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

Die Vorgabe für Schicht 2 ist zweimal Früh, zweimal Spät, zweimal Nacht und vier freie Tage. Die fünf Gruppen sind um zwei Tage versetzt. Am 1. September 2026 beginnt für Schicht 2 die erste Spätschicht.

Unter **Eigenen Rhythmus anlegen** einen Namen und ein Referenzdatum wählen, dann die Tage der Reihe nach antippen. Die Folge wiederholt sich in beide Richtungen. Bis zu zehn eigene Folgen lassen sich speichern, bearbeiten, aktivieren und löschen. Es gilt jeweils ein Rhythmus für den ganzen Kalender. Tagesänderungen und manuelle Entscheidungen bleiben bestehen. Die Standortprüfung verwendet denselben Plan wie der Kalender.

## Netto am Monatsende

Unter **Lohn → Nettovorschau einrichten** die Angaben der Abrechnung übernehmen. Nach dem Speichern steht die geschätzte Auszahlung oben im Kalender. Antippen öffnet die Aufschlüsselung. Unter **Lohn** kann man die Vorschau ausschalten und das lokale Steuerprofil separat löschen. Der CSV-Export enthält keine Steuerdaten.

Die Berechnung verwendet für alle Monate den [Programmablaufplan des BMF 2026](https://www.bmf-steuerrechner.de/interface/pseudocodes.xhtml) für laufenden Arbeitslohn und reguläre gesetzliche Sozialversicherung. Steuerklasse, Faktor IV, Kirchensteuersatz, Kinderfreibeträge, Freibetrag und Hinzurechnung nach ELStAM eintragen. Für die Pflegeversicherung zählen Elternstatus, berücksichtigungsfähige Kinder unter 25 und Beschäftigung in Sachsen separat. Bei der Krankenkasse den vollen Zusatzbeitrag angeben. Beispielwert 2,9 %. Nettoabzüge und Nettozahlungen ändern nur die Auszahlung.

Die optionale Schätzung für [begünstigte Zuschläge](https://www.gesetze-im-internet.de/estg/__3b.html) rechnet mit den acht Planstunden, dem Stundenlohn als Grundlohn, NRW-Feiertagen und getrennten Grenzen für Steuer und [Sozialversicherung](https://www.gesetze-im-internet.de/svev/__1.html). Zuschläge für Spät- und Nachtarbeit werden nur innerhalb der Nachtzeiten berücksichtigt, Samstagszuschläge bleiben regulär abgabenpflichtig. Tatsächliche Arbeitszeiten und die Abrechnung des Betriebs können abweichen. Andere Steuerjahre, Mini- und Midijobs, private Krankenversicherung, Altersentlastung und zeitversetzt abgerechnete Zulagen sind nicht gesondert modelliert.

## Lohn

Zuerst den Beispielwert für den persönlichen Stundenlohn ändern. Den tariflichen Ecklohn separat einstellen. Über die Untermenüs lassen sich Urlaubszulage, Lärm, Temperatur, eigene Zulage, Schicht-, Wochenend-, Feiertags- und Mehrarbeitszuschläge ändern. Die Vorgaben sind Modellwerte. Basiswerte gelten für alle Monate. Datierte Änderungen haben ab ihrem Startmonat Vorrang.

Das Planbrutto geht von acht Stunden je Schicht aus. Es berücksichtigt geplante Tage und zugeordnete Zusatzschichten. Bei AZK entfallen acht Stunden zusätzlicher Grundlohn, die Mehrarbeitszuschläge bleiben bestehen. Der Zuschlag bei ausgezahlter Mehrarbeit ist anfangs ausgeschaltet. Ungeklärte Extras, kurze Wechsel, Wegestunden bei telefonischem Abruf und Rückrechnungen sind nicht eingerechnet. Krankheit und Schulung sind vereinfacht angesetzt. Das Ergebnis ist eine unverbindliche Vorschau.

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

Unter Info stehen Systemdesign, Pearl und Obsidian, die Updateprüfung und das Löschen der lokalen Daten zur Verfügung. Bei jedem Öffnen fragt die App standardmäßig eine kleine Versionsdatei von GitHub ab. Die Prüfung lässt sich deaktivieren. Installation nach Bestätigung über Android.

Die Standorterkennung ist anfangs aus. Lokal gespeichert werden Arbeitsorte, Radius, Lohnparameter, Schichtpläne, Korrekturen, Zeitfelder, erster und letzter Treffer pro Schicht sowie der letzte Prüfstatus. Kein GPS-Streckenprotokoll. Kein Zugriff auf ATOSS. Die Kartenansicht lädt bei Benutzung Kartenkacheln von [OpenStreetMap](https://www.openstreetmap.org/copyright) oder Luftbilder von Geobasis NRW und speichert sie zeitweise im Cache. Der Kartenanbieter erhält dadurch den angezeigten Ausschnitt und Verbindungsdaten. Adresssuchen können Anfragen an den Geocoderdienst auslösen. Android-Standortdienste können eigene Netzwerkdienste verwenden. An GitHub gehen bei Updateabrufen Verbindungsdaten, keine Arbeitsorte, Löhne oder Schichtpläne. Exportierte Dateien bleiben nach dem Löschen der App-Daten erhalten.

## Kartendaten und Lizenzen

- [OpenStreetMap-Mitwirkende](https://www.openstreetmap.org/copyright) · ODbL. Optionale Abfrage über [Overpass](https://overpass-api.de/) und bei Fehlern [Private.coffee](https://overpass.private.coffee/). Bei fehlender Kartierung oder nicht verfügbarem Dienst bitte selbst zeichnen.
- Geobasis NRW · [Digitale Orthophotos](https://www.wms.nrw.de/geobasis/wms_nw_dop?SERVICE=WMS&REQUEST=GetCapabilities) und [ALKIS vereinfacht](https://www.wfs.nrw.de/geobasis/wfs_nw_alkis_vereinfacht?SERVICE=WFS&VERSION=2.0.0&REQUEST=GetCapabilities) · [Datenlizenz Deutschland – Zero 2.0](https://www.govdata.de/dl-de/zero-2-0).
- [JTS Topology Suite 1.20.0](https://github.com/locationtech/jts) · Eclipse Distribution License 1.0, Lizenztext in der App unter Info.

Die Standortprüfung im Hintergrund berechnet die Lage lokal. Sie fragt keine Kartendienste ab.
