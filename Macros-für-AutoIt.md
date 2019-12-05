Diese Macros funtionieren nur, wenn sich der aktuelle Buffer im Mode **AutoItScript** befindet.

**Ausnahme:** Buffer_Switch_to_AutoIt_Mode

***


|Macro|Bereich|Beschreibung|
|--------|--------|--------|
||**Edit-Mode**||
|Buffer_Switch_to_AutoIt_Mode|Edit-Mode|Schaltet den aktuellen Buffer-Mode zu AutoItScript um.|
|Update_UDFs|Edit-Mode|Erzeugt Updates für den edit-mode, Xinsert, clipper und die includes.xml	|
||**Debug**||
|Debug_Phrase_To_Console (IF)|Debug||
|Debug_Phrase_To_MessageBox (IF)|Debug||
|Debug_Remove (IF)	|Debug||
|Debug_Variable_To_Console (IF)|Debug||
|Debug_Toggle|Debug|Aktiviert / Deaktivert Debugging||
|Debug_Variable_To_Console (IF)|Debug||
|Debug_Variable_To_Console (IF)_Before|Debug||
|Debug_Variable_To_MessageBox (IF)|Debug||
|Debug_Variable_To_MessageBox (IF)_Before|Debug||
||**Search**||
|Function_Goto_Definition|Search|Sucht die Funktions-Deklaration, der Funktion an Cursor-Position, im aktuellen Buffer.|
|Variable_Goto_Declaration|Search|Sucht die Variablen-Deklaration, der Variable an Cursor-Position, im aktuellen Buffer. |
||**Include**||
|Include|Include|Erzeugt ein #include "..." mittels Dateidialog, ausgehend vom aktuellen Arbeits-Verzeichnis.|
|Include_Auto_Insert|Include|Fügt alle benötigten #includes ein.|
|Include_lib|Include|Erzeugt ein #include <...> mittels Dateidialog, ausgehend vom AutoIt/Include Verzeichnis.|
|Include_Open|Include|Öffnet die Include-Datei an Cursor-Position in einem neuen Buffer.|
||**Documentation**||
|Insert_AutoItVersion|Documentation|Fügt die verwendete AutoIt-Version an Cursor-Position ein.|
|Doc_Update|Documentation|Erstellt die Syntax der Funktion an Cursor-Positon, in der darüberliegenden Beschreibung neu und aktualisiert das Datum.|
||**Programming**||
|Insert_Message_Loop_(Select)|Programming|Variable Anzahl an Cases.|
|Insert_Message_Loop_(Switch)|Programming|Variable Anzahl an Cases.|
|Insert_Select|Programming|Variable Anzahl an Cases.|
|Insert_Switch|Programming|Variable Anzahl an Cases.|

### ToDo
- [ ] Run-Macro ohne die GUI des Consolen-Plugins



 

