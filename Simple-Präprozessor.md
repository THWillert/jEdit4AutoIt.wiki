### PP 	Simple preprocessor:
(would be replaced by FreeMarker / FMPP)

With the following statements and constants:
- #define	Definition of simple macros
- #undefine / #undef	removing a macro
- #ifdef / #elif / #else / #endif	Conditional statement (not nestable yet)
- \_\_TIME_\_	Replaced with the current time
- \_\_DATE_\_	Replaced with the current date
- \_\_DATE_AND_TIME_\_	Replaced with the current date and time
- \_\_NAME_\_	Replaced with full filename
- \_\_FILE_\_	Replaced with filename
- \_\_AUTOIT_VERSION_\_	Replaced with the version of AutoIt
- \_\_AUTOIT_BETAVERSION_\_	Replaced with the beta-version of AutoIt


Replaces:
```autoit
var++	var += 1
var--	var -= 1
var=(a?b:c)	If a Then var=b Else var=c
a?b:c	If a Then b Else c
a<<b	BitShift(a, b)
a>>b	BitShift(a, -(b))
~a	BitNot(a)
!a	Not a
!(	Not (...
a % b	Mod(a, b)
a <<= b	a = BitShift(a, b)
a >>= b	a = BitShift(a, -(b))
a %= b	a = Mod(a, b)
For $i : $Array	For $i = 0 To UBound($Array)-1
```


Input e.g.:
```autoit

; File ............: __NAME__
; AutoItVersion ...: __AUTOIT_VERSION__
; Time ............: __TIME__
; Date ............: __DATE__

#define Text "foo bar"
#define Var1 $ok[$i]
#define Var2 $test
#define Beta

~$b[$i]
$a %= $b
$a <<= $v[$i]
$a >>= $v

#ifdef Beta
        #include <test_beta.au3>
#else
        #include <test.au3>
#endif


Var1 = ( 1 > $a ? "ok" : Text )

For $i : $aArray
        MsgBox(64,"",$aArray[$i])
Next

#undef Var2

#ifdef Var2
        MsgBox(64,"","1")
#elif Test
        MsgBox(64,"",Var2)
#elif Var1
        MsgBox(64,"",Text)
#else
        MsgBox(64,"","3")
#endif
```

Output: (after tidy)

```autoit
; File ............: pp_test.au3
; AutoItVersion ...: v3.3.0.0
; Time ............: 20:20:35
; Date ............: Mi Mai 2009

BitNOT($b[$i])
$a = Mod($a, $b)
$a = BitShift($a, $v[$i])
$a = BitShift($a, -($v))

#include <test_beta.au3>

If 1 > $a Then
        $ok[$i] = "ok"
Else
        $ok[$i] = "foo bar"
EndIf

For $i = 0 To UBound($aArray) -1
        MsgBox(64, "", $aArray[$i])
Next

MsgBox(64, "", "foo bar")
```
