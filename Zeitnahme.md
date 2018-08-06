## Startnummer-Modus

Der nachfolgende Screenshot zeigt die Zeitnahme im Startnummer-Modus.

![](https://github.com/lessi2306/TriaZeit/blob/master/wiki-img/trzshot.gif)

Auf der Tastatur eingegebene Ziffern werden in das obere Startnummer-Feld übertragen und bei Betätigung der Eingabe-Taste (alternativ auch Funktionstaste F5 oder "Zeitnahme"-Schaltfläche) zusammen mit der im benachbarten Feld angegebenen Uhrzeit in die Tabelle übernommen.
Der letzte Eintrag wird in der Tabelle hervorgehoben dargestellt.

Wird keine Startnummer eingetragen, weil dazu die Zeit fehlt oder die Startnummer nicht erkennbar ist, dann wird die aktuelle Zeit mit der Startnummer 0 gespeichert. Die richtige Nummer kann dann später in der Tabelle nachgetragen werden, z.B. durch Abgleich mit einer Startnummerndatei (siehe Startnummern abgleichen).
Unvollständige Einträge mit Startnummer 0 oder ohne Zeit werden beim Einlesen in Tria grundsätzlich ignoriert.

Durch Anklicken der Spaltenüberschriften in der Tabelle (oder dem Menüpunkt "Ansicht") können die Einträge in der Tabelle nach Startnummer oder Zeit sortiert werden, sowohl auf- als absteigend.

Unter dem Menüpunkt "Extras/Optionen" kann eine Zeitmessung in Sekunden, Zehntelsekunden oder Hundertstelsekunden gewählt werden.

In der Regel wird die aktuelle Tagesuhrzeit für die Zeitnahme verwendet. Sie entspricht der Systemzeit des Rechners und kann über die Uhr des Windows-Betriebssystems eingestellt werden.

In Tria werden die Teilnehmerzeiten aus der Differenz von mit TriaZeit gemessener Uhrzeit und in Tria einmal pro Startgruppe eingetragener Startzeit berechnet. Damit ist es möglich, bei komplexeren Veranstaltungen die Zeiten von Teilnehmern aus verschiedenen Startgruppen mit unterschiedlichen Startzeiten parallel an der gleichen Station zu erfassen.

Weil nur die Uhrzeit und kein Datum erfasst wird, ist die Zeitmessung mit TriaZeit (und Tria) auf maximal 24 Stunden begrenzt. Das gilt auch für Wettkämpfe, die nachts stattfinden. Wird die 24 Uhr-Grenze überschritten, dann addiert Tria automatisch 24 Stunden zur Differenz von Start- und Stopp-Uhrzeit.

## RFID-Modus

Im RFID-Modus werden die Teilnehmer nicht durch ihre Startnummern sondern durch RFID Chip Codes (Transponder-Nummer) identifiziert.

Diese RFID-Codes werden sinnvollerweise mit Hilfe eines USB RFID-Readers automatisch erzeugt. Dieser sollte eine Tastatur-Simulation unterstützen und als zweite Tastatur am Rechner angeschlossen werden. Beim Zieleinlauf generiert der Reader den in Tastaturzeichen umgewandelten RFID-Code gefolgt von einem abschließendem Enter. Wenn das entsprechende Eingabefeld in TriaZeit vorher fokussiert ist, wird dieser Code in dem Feld eingetragen und mit der aktuellen Uhrzeit in die Tabelle übernommen.

Damit ist eine voll-automatische Zeitnahme möglich.

Der nachfolgende Screenshot zeigt die Zeitnahme im RFID-Modus.

![](https://github.com/lessi2306/TriaZeit/blob/master/wiki-img/rfid.gif)

Eine nachträgliche Bearbeitung in der Tabelle ist wie im Startnummer-Modus möglich.
Die im nächsten Kapitel beschriebenen zusätzlichen Spalten mit Teilnehmernamen und Anzahl Zeitnahmen sind im RFID-Modus nicht verfügbar.

## Erweiterte Darstellung

Im Startnummer-Modus können zusätzlich zur Startnummer und der erfassten Zeit optional weitere Informationen dargestellt werden:
* Die Gesamtzahl der Einträge mit dieser Startnummer.
* Der Name des mit dieser Startnummer gemeldeten Teilnehmers. Diese Daten können aus einer mit Tria erstellten Startliste importiert werden.

Überschreitungen einer frei wählbaren Maximalzahl oder nicht registrierte Startnummern werden optisch und akustisch signalisiert.

Der nachfolgende Screenshot zeigt TriaZeit mit beiden zusätzlichen Spalten.

![](https://github.com/lessi2306/TriaZeit/blob/master/wiki-img/triazeit1.gif)

Diese Zusatzinformationen können dabei helfen, Zahlendreher in Startnummern schneller zu erkennen.

## Stoppuhr-Modus

Alternativ zur Zeitmessung mit der Tages-Uhrzeit kann unter "Extras/Optionen" einen Stoppuhr-Modus gewählt werden. Hierbei wird eine ab dem Start laufende Zeit verwendet.

Das folgende Bild zeigt diesen Modus in der Startposition, diesmal mit einer in Hundertstelsekunden dargestellten Zeit.

![](https://github.com/lessi2306/TriaZeit/blob/master/wiki-img/triazeit2.gif)

Durch Betätigung der Eingabe-Taste (alternativ Funktionstaste F3 oder Schaltfläche "Start") läuft die Uhr los und gleichzeitig wird diese Schaltfläche zur Zeitnahme-Schaltfläche umfunktioniert. In der weiteren Funktion sind Uhrzeit- und Stoppuhr-Modus identisch.

Die Startzeit muss nicht gleich 00:00:00 sein, sondern es kann vor dem Start eine beliebige Startzeit eingetragen werden. Dies kann z.B. nützlich sein wenn die Zeitmessung nicht beim Start aufgebaut ist und deshalb nicht synchron gestartet werden kann. Wenn der Start mit einer üblichen Stoppuhr durchgeführt wird, kann die TriaZeit-Zeitmessung später mit der Stoppuhr synchronisiert gestartet werden.
Die Stoppuhr kann über dem Menüpunkt "Zeitnahme" jederzeit angehalten und zurückgesetzt werden.

### Hinweis:
Wenn TriaZeit im Stoppuhr-Modus betrieben wird, muss die TriaZeit-Startzeit (in der Regel 00:00:00) auch in Tria als Startzeit für die Startgruppe eingetragen werden und nicht die tatsächliche Start-Uhrzeit.
Tria betrachtet die eingelesenen Zeiten nämlich als Uhrzeiten und berechnet die Endzeiten der Teilnehmer aus der Differenz von der in Tria eingetragenen Start-Uhrzeit und die mit TriaZeit erfassten Stopp-Uhrzeiten.