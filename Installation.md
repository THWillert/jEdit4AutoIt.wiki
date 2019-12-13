## Grundsätzliche Installation
Die gesamte Verzeichnis Struktur nach `%appdata%\jedit` kopieren.

### Verzeichnisse (Übersicht)
- jEdit/
  - autoitscript/ 
    - Templates/
  - clipper/
  - console/
    - commando/
  - contexthelp/autoitscript/
  - macros/
    - AutoItScript/
    - Edit/
  - startup/
  - toggle/
  - xinsert/

## Edit-Mode

In die Datei

`%programfiles%/jEdit/modes/catalog`

folgendes eintragen:

```xml
<MODE NAME="autoitscript"       FILE="au3.xml"
                                FILE_NAME_GLOB="*.{au3}"/>
```


## Anpassung an die aktuelle AutoIt Version und die vorhandenen Include-Dateien
Nach der Installation das Macro `Macros/AutoIt/Update UDFs` starten.

Diese führt ein Update für
- den Edit-Mode
- XInsert
- Clipper

durch und erstellt eine Liste der vorhandenen Include-Dateien und deren Funktionen

## Konfiguration

### Konfiguration der Plugins
...

### Konfiguration der Tastenzuordnung
...

### Konfiguration des Context-Menüs
...

## Abschluss

jEdit neu Starten, damit alle Anpassungen sicher übernommen werden.