# TTN Schichtplaner

[Android-App herunterladen · 0.1.0](https://github.com/starbase64/TTN-Schichtplaner/raw/refs/heads/main/TTN-Schichtplaner.apk)

Erste Testversion für Android ab 11. Die App verbindet einen rollierenden Schichtkalender mit einer freiwilligen Anwesenheitserkennung. Die Stichproben zeigen, ob das Telefon am festgelegten Arbeitsort war. Sie belegen weder die genaue Arbeitsdauer noch die Anwesenheit einer bestimmten Person.

## Einrichtung

1. Im Kalender die Schichtgruppe prüfen. Vorgabe ist Gruppe 2. Der Rhythmus umfasst zweimal Früh, zweimal Spät, zweimal Nacht und vier freie Tage. Die Gruppen sind um zwei Tage versetzt. Am 1. September 2026 beginnt für Gruppe 2 die erste Spätschicht.
2. Direkt am Arbeitsplatz unter **Arbeitsort → Hier ist mein Arbeitsort** die genaue Position erlauben und den Ort bestätigen. Der voreingestellte Radius beträgt 300 Meter. Den Mittelpunkt möglichst im Arbeitsbereich setzen. „Standort testen“ zeigt Abstand und Genauigkeit, ohne eine Buchung anzulegen.
3. Für die Erkennung bei geschlossener App unter **Android-Berechtigungen → Berechtigungen → Standort** den genauen Standort und **Immer zulassen** wählen. Dann in der App **Automatik einschalten**. Der Schichtplan ist auch ohne Standortfreigabe nutzbar.
4. Standardmäßig werden nur geplante Arbeitszeiten geprüft. Für tägliche Stichproben einschließlich freier Tage **Auch Zusatzschichten erkennen** einschalten. Das umfasst dann alle drei Zeitfenster, auch in der Freizeit. Alternativ eine einzelne Zusatzschicht im Kalender eintragen.
5. Unter **Heute** die letzte automatische Prüfung kontrollieren. Für den ersten Praxistest das Handy während der Schicht wie gewohnt verwenden und nach einigen Stunden die Treffer ansehen. Bei fehlenden Prüfungen Standortfreigabe, Gerätestandort und die Akku-Beschränkung der App kontrollieren.

## So zählt die App

Früh ist 06–14 Uhr, Spät 14–22 Uhr und Nacht 22–06 Uhr, jeweils in deutscher Ortszeit. Die Nacht zählt zum Datum des Schichtbeginns. Kurz nach Mitternacht zeigt „Heute“ deshalb den Schichttag des Vorabends.

Android plant etwa alle 45 Minuten eine Gelegenheit zur Prüfung ein. Der Zeitpunkt kann sich verschieben. Ein Treffer erfordert eine frische Position mit ausreichender Genauigkeit innerhalb des Radius. Drei verschiedene Halbstundenfelder mit mindestens zwei Stunden zwischen erstem und letztem Treffer bestätigen „Gearbeitet“. Die App prüft danach weiter. Fehlende Messungen lassen den Eintrag offen. Ein vorbeifahrendes Telefon oder ein einzelner kurzer Besuch reicht nicht aus.

Im Kalender auf ein Datum tippen, dann das Zeitfenster auswählen und bei Bedarf manuell korrigieren. Manuelle Einträge haben Vorrang. „Automatik verwenden“ entfernt die Korrektur. Der Monats-CSV-Export enthält drei Zeilen je Kalendertag mit Plan, Zeitfenster, Status und Trefferzahl. Er enthält keine Koordinaten.

## Datenschutz und Updates

Die Erkennung ist anfangs ausgeschaltet. Auf dem Gerät bleiben der Arbeitsort, Radius, Schichtplan, Korrekturen, belegte Zeitfelder, erster und letzter Treffer pro Schicht sowie der letzte Prüfstatus. Es entsteht kein GPS-Streckenprotokoll. Die App sendet keine Standort- oder Schichtdaten an GitHub oder einen Arbeitgeber. Android-Standortdienste können eigene Netzwerkdienste verwenden. Automatik und Arbeitsort sind getrennt abschaltbar bzw. löschbar. Unter Info lassen sich die lokalen Daten löschen. Exporte bleiben bestehen.

Unter **Info** kannst du das Design wechseln und die Updateprüfung steuern. Die App fragt beim Start nach frühestens 24 Stunden seit der letzten erfolgreichen Prüfung eine kleine Versionsdatei von GitHub ab. GitHub erhält dabei technische Verbindungsdaten. Eine neuere Version lässt sich im Browser herunterladen und über Android bestätigen. Der manuelle Updatecheck bleibt verfügbar.

Dieses Repository enthält die signierte APK, die Versionsinformation und diese Anleitung. Keine Zeiterfassung des Arbeitgebers und keine Entgeltabrechnung.
