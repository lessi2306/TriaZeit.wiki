Die nachfolgend beschriebenen Optionen können unter dem Menüpunkt "Extras" eingestellt werden.

In den Bildern sind die Default-Einstellungen abgebildet. Nach einer Änderung, können diese mit Hilfe der Schaltfläche "Vorgabe" wieder hergestellt werden.

## Allgemein

Beim Programmstart kann automatisch überprüft werden, ob eine neuere Programmversion im Internet verfügbar ist. Diese Prüfung wird höchstens einmal am Tag durchgeführt.

![](https://github.com/lessi2306/TriaZeit/blob/master/wiki-img/opt1.gif)

Wenn die zweite Option nicht ausgewählt wird, wird beim Programmstart grundsätzlich eine neue leere Datei erstellt.

## Zeitnahme

Bei der Zeitnahme kann entweder eine Startnummer oder eine Transpondernummer (RFID Chip Code) zur Identifizierung des Teilnehmers eingegeben werden. Beide Modi sind auch in Tria vorhanden und sollten dort auch gleich eingestellt werden, damit die TriaZeit-Datei in Tria korrekt eingelesen werden kann.

![](https://github.com/lessi2306/TriaZeit/blob/master/wiki-img/opt2.gif)

In der Default-Einstellung wird die aktuelle Tagesuhrzeit für die Zeitnahme verwendet. Wenn der Stoppuhr-Modus aktiviert wird, wird die Zeit angehalten und auf 00:00:00 zurückgesetzt. Nach einem Klick auf die Start-Schaltfläche läuft die Uhr los und können Zeiten eingetragen werden.

Startmodus und Startzeit werden gespeichert, damit nach Beenden des Programms und anschließendem Neustart, die Uhr korrekt weiterläuft, auch im Stoppuhr-Modus. Dies funktioniert auch nach einem Rechnerausfall.

Wenn die zweite Option aktiviert wird, wird bei jeder Zeitnahme ein akustisches Signal generiert.

Mit der dritten Option kann verhindert werden, dass bei aufeinander folgenden Eingaben die gleiche Zeit zugeordnet wird. Wenn eine Zeitnahme erfolgt bevor die Zeit sich seit der letzten Zeitnahme geändert hat (und nur dann), wird diese entsprechend verzögert.

Das ist Sinnvoll, insbesondere bei einer Zeitnahme in Sekunden, um zu gewährleisten, dass Teilnehmer, die kurz nacheinander ins Ziel laufen, später in Tria auch in der richtigen Reihenfolge gewertet werden.

Wenn Teilnehmer gemeinsam ins Ziel laufen, und eine gleiche Platzierung wünschen, so können die Zeiten nachträglich entsprechend korrigiert werden.

## Zeitformat

In der Default-Einstellung werden alle Zeiten in Sekunden dargestellt. Optional ist auch die Darstellung in Zehntel- oder Hundertstelsekunden möglich. Dabei kann als Trennzeichen entweder ein Komma oder einen Punkt gewählt werden.

![](https://github.com/lessi2306/TriaZeit/blob/master/wiki-img/opt3.gif)

Eine Zeitmessung in Hundertstelsekunden kann auch sinnvoll sein, wenn die Zeiten in Tria in Sekunden gewertet werden. Dann nämlich, wenn die Zeiten an mehreren Stationen parallel gemessen werden, können durch Rundung auf Sekunden entstandenen Zeitgleichheiten vermieden werden.
Dazu muss auch Tria beim Einlesen auf Hundertstelsekunden eingestellt sein und erst nach dem Einlesen aller Zeitdateien auf Sekunden umgestellt werden. Unterschiedliche, in Hundertstel eingelesene Zeiten bleiben dann auch nach der Umrechnung in Sekunden unterschiedlich.

## Speichern

Zur Datensicherung oder für den Tria Live Zeiterfassungsmodus kann die aktuelle Datei bei Änderung automatisch nach einem hier festgelegten Zeitabstand gespeichert werden. Das Intervall kann von 1 bis 99 Sekunden eingestellt werden.
In der Default-Einstellung ist eine Zeit von 1 Sekunde eingestellt.

![](https://github.com/lessi2306/TriaZeit/blob/master/wiki-img/opt4.gif)

Als zusätzliche Sicherung kann bei jedem Speichervorgang automatisch eine Sicherungskopie mit der Dateierweiterung .~trz erstellt werden. Diese Option ist in der Default-Einstellung nicht aktiviert.

## Ansicht

Im Startnummer-Modus können können in der Tabelle zusätzlich zur Startnummer und Zeit weitere Spalten dargestellt werden.

* Anzahl Zeitnahmen pro Startnummer:

Diese Spalte zeigt wie oft die Startnummer in der Tabelle insgesamt vorhanden ist. Die Überschreitung eines frei wählbaren Maximalwertes wird optisch und akustisch signalisiert.

* Teilnehmername:

Diese Spalte zeigt der Name des mit der Startnummer gemeldeten Teilnehmers. Diese Anzeige ist erst möglich, nachdem eine Liste mit Namen und zugehörigen Startnummern importiert wurde. In dem unten gezeigten Screenshot ist dies noch nicht der Fall.

Importiert werden diese Daten aus einer mit Tria als Textdatei exportierten Startliste oder jeder anderen Text- oder CSV-Datei mit durch Semikolon getrennten Startnummern und Teilnehmernamen.

Mit Tria wird eine Startliste normalerweise nur für jeden Wettkampf einzeln erstellt. Beim Export können jedoch alle Wettkämpfe in einer Datei zusammengefasst werden. Es können also, müssen aber nicht, alle Teilnehmer der Veranstaltung auf einmal importiert werden.

![](https://github.com/lessi2306/TriaZeit/blob/master/wiki-img/opt5.gif)

Diese Zusatzdaten werden auch bereits während der Eingabe einer Startnummer angezeigt.

Nach dem Import kann die Startliste in einem zusätzlichen Fenster dargestellt werden. Die Summe der importierten Teilnehmer wird in der Statuszeile am unteren Rand des TriaZeit-Fensters eingetragen.