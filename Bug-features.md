# Bug 1:

## Autor des Quellcodes

Lars Müller

## Report durchgeführt von:

Axel Dimpker

## Beschreibung des Fehlers

Es sollte die Kompatibilität mit Mac OSX überprüft werden. Die Main.cpp lässt sich in in XCode nicht ausführen.

* Revision f6420f3cc8df6aa40ab61a1016488ac5af4bc
* Ausführung  Die Main.cpp in Xcode ausführen
## Wie ist der Fehler zu reproduzieren?

siehe Ausführung.

## Behebung des Fehlers

Die Headerdatei „#include<conio.h>“ ist nicht in XCode ausführbar und muss durch die Headerdatei „#include<ncurses.h> ersetzt werden.

## Status

Behoben

___
# Bug 2:

## Autor des Quellcodes

Lars Müller

## Bug-Report durchgeführt von:

Axel Dimpker

## Beschreibung des Fehlers

Das Loginfenster ist nicht wieder schließbar, wenn kein ein gültiger Code eingegeben wurde. Man kann das System also nicht wieder herunterfahren.

* Revision 2d444a0d6329cd8c924f1fd918646c57546d3bc3
* Ausführung  Nach Start des Heimkinosystems (kino.exe) führt ein fehlerhafter Code bei der Login-Abfrage dazu, dass das System nicht mehr verlassen bzw. ausgeschaltet werden kann.
## Wie ist der Fehler zu reproduzieren?

siehe Ausführung.

## Behebung des Fehlers

Möglichkeit: Es könnte ein Abbruchkriterium bei einer maximalen Anzahl fehlerhafter eingegebener Codes geben, die das System wieder herunterfährt.
Möglichkeit: Ein Tastenbefehl wird initialisiert, der zum Herunterfahren des Systems führt.
## Status

Ausstehend (zeitbedingt)