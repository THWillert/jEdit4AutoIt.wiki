In diesem [jEdit-Startup-Script](https://github.com/THWillert/jEdit4AutoIt/blob/master/jEdit/startup/Functions.bsh) wird befinden sich folgende Einstellungen und Funktionen für die mitgelieferten Macros (nicht für AutoIt):

* Global setting for the file-dialog in macros
```java
final boolean 	FILECHOOSER_SYSTEM 	= true;		// false : jEdit-dialog; true :System-dialog
```

* Global setting for the [Insert_Line.bsh-macro](https://github.com/THWillert/jEdit4AutoIt/wiki/Macros)
```java
final char 	LINE_CHAR		= '=';
```

* **FileChooser**: Opens a file with the VFSFileChooserDialog from jEdit or the system dialog.