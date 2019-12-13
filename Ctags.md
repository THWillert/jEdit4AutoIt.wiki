## Ctags + Sidekick-plugin + CtagsSidekick-plugin:
Listet folgendes in SideKick auf:
- Funktionen
- Interne Funktionen
- Include-Daten
- Globale Variablen
- Lokale Variablen
- Statische Variablen
- Enums
- Regionen
- Directiven
- Optionen
- \_\_DEBUG\_\_-Bereiche ([siehe AutoIt-Macros](https://github.com/THWillert/jEdit4AutoIt/wiki/Macros-f%C3%BCr-AutoIt))

![au3_Au3Tidy](https://thorsten-willert.de/Themen/jEdit/jEdit4AutoIt/bilder/Au3_Ctags_Sidekick.png)

## Benötigt
- [Universal-Ctags](https://github.com/universal-ctags) (empfohlen)
- oder [Ctags](http://ctags.sourceforge.net/) (nicht mehr weiterentwickelt - letzte Version von 2009)
- Sidekick-plugin
- CtagsSideKick-plugin

## Installation

### Installation von Ctags

`%ProgramFiles%\Ctags\`

#### Parameter für das CtagsSideKick-Plugin

![au3_Au3Tidy](https://thorsten-willert.de/Themen/jEdit/jEdit4AutoIt/bilder/Au3_CtagsSideKick.png)

### Installation der Ctags-Konfigurations-Datei

`%ProgramFiles%\jEdit\ctags.cnf`

#### Einträge für die Konfigurations-Datei ctags.cnf
```
--regex-AutoItScript=/^[ \t]*func[ \t]+(__.*?)[\(]/\1/Functions - Internal/i
--regex-AutoItScript=/^[ \t]*func[ \t]+(.*?)[\(]/\1/Functions/i
--regex-AutoItScript=/^[ \t]*global[ \t]+(.*?)[ \t]*/\1/Global Variables/i
--regex-AutoItScript=/^[ \t]*local[ \t]+(.*?)[ \t]*/\1/Local Variables/i
--regex-AutoItScript=/^[ \t]*static[ \t]+(.*?)[ \t]*/\1/Static Variables/i
--regex-AutoItScript=/^[ \t]*(local|global)?[ \t]+enum[ \t]+(.*)/\1 \2/Enum/i
--regex-AutoItScript=/^#include(.*?)(<|")(.*?)("|>)/\3/Include Files/i
--regex-AutoItScript=/^#region[ \t]*(.*?)/\1/Regions/i
--regex-AutoItScript=/^#(.*?)/\1/Directives/i
--regex-AutoItScript=/^[ \t]*(Opt|AutoItSetOption)[ \t]*[\(](.*),(.*)[\)]/\2 \3/Options/i
--regex-AutoItScript=/^(.*?);#__DEBUG__/\1/Debug/i
```

> Falls die Datei schon anderweitig vorhanden ist, die Einträge einfach hinzufügen.

### Parameter für das SideKick Plugin

![au3_Au3Tidy](https://thorsten-willert.de/Themen/jEdit/jEdit4AutoIt/bilder/Au3_SideKick.png)

## ToDo
- [ ] Directiven nach Programmen aufteilen (Tidy, Wrapper ... )
