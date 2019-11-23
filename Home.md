# jEdit4AutoIt

In Arbeit ...

Bis dahin bitte [jEdit4AutoIt](http://jedit4autoit.thorsten-willert.de/) benutzen.

## Übersicht
Erweitert jEdit zu einer IDE für [AutoIt](http://www.autoitscript.com).

![jeDit4AutoIt](https://thorsten-willert.de/Themen/jEdit/jEdit4AutoIt/bilder/Au3_1.png)

### Behinhaltet:

- Edit-mode
- Commando files
- XInsert library
- Clipper libraries
- ctags
- Macros

### Benötigte Plugins und Software:

- Console-plugin
- Clipper-plugin
- XInsert-plugin
- Sidekick-plugin
- CtagsSideKick-plugin

An installation of AutoIt3 and all the other tools you want e.g. Tidy ...

### Zusätzliche empfohlene Plugins:

- Context Menu
- Column Ruler
- jDiff
- MyDoggyPlugin
- Project Viewer
- TextTools
- WhiteSpace


### Macros for all modes:

|Macro|Description|Location|
|--------|--------|--------|
|Insert_Filename.bsh |	Inserts at cursor-postion a filename from a file-dialog. ||	
|Insert_Line.bsh 	|Inserts a single "line" comment, depending on the buffer mode. ||	
|Number_decr_1.bsh 	|Int on cursor position -1 	||
|Number_decr_10.bsh 	|Int on cursor position -10 	||
|Number_incr_1.bsh 	|Int on cursor position +1 	||
|Number_incr_10.bsh 	|Int on cursor position +10 	||
|Quoted_String_Delete.bsh| 	Deletes the quoted string at cursor position.|| 	
|Quoted_String_Select.bsh |	Selects the quoted string at cursor position. ||	
|Quoted_String_Select_Next.bsh |	Searches and selects the next quoted string.||


### Toggle.bsh
Toggles words at cursor position, depending on the edit-mode.

Mode AutoItScript:

| 1 | 2 |
|--------|--------|
|True	|False|
|And	|Or|
|BitOR	|BitAND|
|$GUI_CHECKED	|$GUI_UNCHECKED|
|$GUI_ENABLE|	$GUI_DISABLE|
|$GUI_SHOW| 	$GUI_HIDE|
|$SW_SHOW|	$SW_HIDE|
|$SW_ENABLE|	$SW_DISABLE|
|$SW_LOCK	|$SW_UNLOCK|
|$SW_MINIMIZE|	$SW_MAXIMIZE|
|Global|	Local|
|Else|	ElseIf|
|Select	|Switch|
|EndSelect	|EndSwitch|

Installation of the config-files:
`%appdata%/jEdit/toggle/EDITMODE/toggle.config`

KeyWord_Search.bsh 	Online-Help.

