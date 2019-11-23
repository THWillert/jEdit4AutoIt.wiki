### Ctags + Sidekick-plugin + CtagsSidekick-plugin:
Lists all Functions, Include-Files, Global and Local Variables, Enums, Regions and Options in the Sidekick-Plugin.

![au3_Au3Tidy](https://thorsten-willert.de/Themen/jEdit/jEdit4AutoIt/bilder/Au3_Ctags_Sidekick.png)

#### Entry for the ctags.cnf

```
--langdef=AutoItScript
--langmap=AutoItScript:.au3.AU3
--regex-AutoItScript=/^[ \t]*func[ \t]+(.*?)[\(]/\1/Functions/i
--regex-AutoItScript=/^[ \t]*global[ \t]+(.*?)[ \t]*/\1/Global Variables/i
--regex-AutoItScript=/^[ \t]*local[ \t]+(.*?)[ \t]*/\1/Local Variables/i
--regex-AutoItScript=/^[ \t]*(local|global)?[ \t]+enum[ \t]+(.*)/\1 \2/Enum/i
--regex-AutoItScript=/^#include(.*?)(<|")(.*?)("|>)/\3/Include Files/i
--regex-AutoItScript=/^#region[ \t]*(.*?)/\1/Regions/i
--regex-AutoItScript=/^[ \t]*(Opt|AutoItSetOption)[ \t]*[\(](.*),(.*)[\)]/\2 \3/Options/i
--regex-AutoItScript=/^(.*?);#__DEBUG__/\1/Debug/i
```

#### Installation in
`%ProgramFiles%\jEdit\ctags.cnf`

#### Requires
ctags + Sidekick-plugin + CtagsSideKick-plugin

#### Installation of ctags in
`%ProgramFiles%\ctags\`

#### Parameters for CtagsSideKick and SideKick plugins

![au3_Au3Tidy](https://thorsten-willert.de/Themen/jEdit/jEdit4AutoIt/bilder/Au3_CtagsSideKick.png)
![au3_Au3Tidy](https://thorsten-willert.de/Themen/jEdit/jEdit4AutoIt/bilder/Au3_SideKick.png)

