In diesem [jEdit-Startup-Script](https://github.com/THWillert/jEdit4AutoIt/blob/master/jEdit/startup/AutoItStartUp.bsh) wird Folgendes für AutoIt vorbereitet:

* Variablen für AutoIt-Macros
```java
//Registry entries:
final String[] 	AUTOIT_REG_HKLM 	= ReadAutoItRegistryHKLM();
final String 	AUTOIT_VERSION	 	= AUTOIT_REG_HKLM[0];
final String 	AUTOIT_PATH 		= AUTOIT_REG_HKLM[1];
final String 	AUTOIT_BETAVERSION	= AUTOIT_REG_HKLM[2];
final String 	AUTOIT_BETAPATH 	= AUTOIT_REG_HKLM[3];
final String[] 	AUTOIT_INCPATH 		= ReadAutoItRegistryHKCU();
```
* ein Array mit sämtlichen Funktionen aus den UDFs
```java
// Include files and functions:
final String[][] AUTOIT_INCLUDES	= ReadIncludes("includes.xml");
```
* Einstellungen für die Case, Switch und Message-Loop Macros (Anzahl der "Cases")
```java
// Default settings:
final int 	AUTOIT_DEF_CASE 	= 5; // Cases in Select / Switch
final int 	AUTOIT_DEF_MSGL 	= 5; // Cases in Message-Loop
```
