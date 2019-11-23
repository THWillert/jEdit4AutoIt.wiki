## Installation
Just copy all directories in the archiv to the following directories:



|Source|Destination|
|--------|--------|
|%programfiles% | %programfiles% |
|C:\Program Files\ | %appdata% |
|%appdata%\jedit|C:\Users\YourUserName\AppData\Roaming\jedit|


and add the edit-mode to your catalog-file. After you have installed all files, you have to run the macro "Macros/AutoIt/Update UDFs".
It updates the edit-mode, XInsert and Clipper files to your installed UDFs.

Edit-Mode
Installation in:

`%programfiles%/jEdit/modes/`

Edit-mode entry in:

`%programfiles%/jEdit/modes/catalog`

```xml
<MODE NAME="autoitscript"       FILE="au3.xml"
                                FILE_NAME_GLOB="*.{au3}"/>
```
