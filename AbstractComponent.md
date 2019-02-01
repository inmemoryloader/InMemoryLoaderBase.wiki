## Beschreibung 
Jede Komponente muss zwingend die abstrakte Klasse **_AbstractComponent_** ableiten. Sie enthält die Methode **_Init_** die einen Vergleich des Fake-Schlüssels **_Key_** vornimmt womit eine korrekte Initialisierung sichergestellt wird. 

Leitet vom Interface **_IAbstractComponent_** ab.

#### The init method which compares the given key with the one stored in the Abstract class

<code>bool Init(string paramArgument)</code>

#### The default key, used to initialize a class instance

<code>const string Key</code>

## Class diagramm
![inmemoryloader-inmemoryloaderbase](https://responsive-it.biz/Media/1170/inmemoryloader-inmemoryloaderbase.png)