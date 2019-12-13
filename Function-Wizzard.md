Das Macro **Function_Wizzard.bsh** erzeugt eine Funktionsbeschreibung, inklusive Bausteinrumpf.

![Wizzard](https://github.com/THWillert/jEdit4AutoIt/blob/master/images/au3_Function_Wizzard.png)

Stellt man den Cursor in einen vorhandenen Funktionsaufruf und aktiviert den Button **Get from Function**, werden der Name und die Parameter aus dem Funktionsaufruf ausgelesen.

Das Ergebnis könnte z.B. so aussehen:

```autoit
; #FUNCTION# ===================================================================
; Name ..........: READFUNCTIONS
; Description ...: 
; AutoIt Version : V3.3.14.5
; Requirement(s).: Array.au3
; Syntax ........: READFUNCTIONS($SFILE, $BINTERNAL)
; Parameter(s): .: $SFILE       - 
;                  $BINTERNAL   - 
; Return Value ..: Success      - True
;                  Failure      - False
;                  @ERROR       - 
;                  @EXTENDED    - 
; Author(s) .....: Thorsten Willert
; Date ..........: Tue Dec 03 14:50:11 CET 2019
; Example .......: Yes
; ==============================================================================
Func READFUNCTIONS($SFILE, $BINTERNAL)

EndFunc ;==> READFUNCTIONS
```

## ToDo
- [ ] Neuprogrammierung der Funktion **insertText** (Template basiert)
- [ ] Auslesen aller Daten aus vorhandener Beschreibung