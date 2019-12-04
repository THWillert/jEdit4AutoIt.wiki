### Funktion
* Untersucht alle (User)Include-Dateien nach Ihren Funktionen.
Die Funktionsnamen werden anschließend in den Edit-Mode, die XInser-Library und in Clipper eingefügt.

* In XInsert werden zusätzlich die aktuellen Windows ENV-Variablen eingefügt.

* Zusätzlich wird eine Liste aller Include-Dateien erzeugt:
`%appdata%\Edit\AutoItScript\includes.xml`

### Installationspfad

`%appdata%\Edit\AutoItScript`

#### Templates

`%appdata%\jEdit\AutoItScript\Templates`

Diese Dateien sind die Vorlagen, in die die gefundenen Daten eingefügt werden.
Anschließend werden diese in den entsprechenden Verzeichnissen aktualisiert.

#### includes.xml

Diese Datei wird beim Start von jEdit durch das Startup-Script AutoItStartUp.bsh ausgelesen und im globalen Array **AUTOIT_INCLUDES** gespeichert.

Verwendung findet diese z.B. im Macro Include_Auto_Insert.bsh

### Aufruf

Durch das Makro: AutoIt/Update UDFs

Das Macro ruft die a3x-Datei auf!

Damit alle Aktualisierungen richtig übernommen werden, einfach jEdit neu starten.

### Quelle

[jEdit4AutoIt_UDF_Updater.au3](https://github.com/THWillert/jEdit4AutoIt/blob/master/jEdit/autoitscript/jEdit4AutoIt_UDF_Updater.au3)