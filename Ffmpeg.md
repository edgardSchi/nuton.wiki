_Ffmpeg_ wird verwendet, um nicht unterstütze Videocodecs zu konvertieren, damit diese benutzt werden können. Dies wird von _Nuton_ so verwendet, sodass der Benutzer keinerlei Kenntnisse über das Programm haben muss.

## Einbinden von _Ffmpeg_
_Ffmpeg_ kann [hier](https://www.ffmpeg.org/download.html) heruntergeladen werden. Unter dem Menüpunkt "Datei" > "Einstellungen", kann im Bereich "_Ffmpeg_" der Pfad zum Programm festgelegt werden. Dazu wird der Button neben Textfeld mit dem Titel "Pfad" gedrückt. Es öffnet sich eine Fenster, sodass das Programm ausgewählt werden kann.

## Öffnen eines Videos mit _Ffmpeg_
Möchte man ein Video mit _Ffmpeg_ öffnen, kann entweder "Shift + Strg + O" gedrückt werden oder im Menü wird der Punkt "Video mit Ffmpeg importieren..." ausgewählt. Es öffnet sich ein Fenster, indem man das gewünschte Video auswählen kann.

## _Ffmpeg_ Einstellungen
In den Einstellungen können im Bereich "_Ffmpeg_" einige Änderungen vorgenommen werden.
* **Pfad**
Beschreibt den Pfad zu _Ffmpeg_. Ohne einen korrekten Pfad kann das Programm nicht genutzt werden.
* **Format**
In welches Format _Ffmpeg_ die Videos umwandeln soll. Auswählbar sind MP4 und M4V.
* **Speicherpfad**
Wo die umgewandelten Videos gespeichert werden sollen. Standardmäßig werden diese im Benutzerverzeichnis unter ".nuton\ffmpeg_log\" gespeichert.
* **Argumente**
In das Textfeld können Argumente für _Ffmpeg_ eingetragen werden. Die standardmäßigen Argumente sind: "-i", "Pfad/Zum/Video", "Speicherpfad/" + dateiname + dateiEndung".
 
Nur erfahrene Nutzer sollten weitere Argumente einfügen. 
Ist dieses Feld leer, so werden die standardmäßigen Argumente verwendet.

## Log-Datei
Nach jeder Verwendung von _Ffmpeg_ wird eine Log-Datei erstellt und im Benutzerverzeichnis unter ".nuton\ffmpeg_log\" gespeichert. Diese wird von _Ffmpeg_ selbst geschrieben und kann betrachtet werden, falls ein Fehler bei der Konvertierung vorliegen sollte.