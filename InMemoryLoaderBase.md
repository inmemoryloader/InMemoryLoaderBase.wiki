# Dokumentation & Beispiele

Jede InMemoryLoader-Komponente ist nach einem bestimmten Pattern aufzubauen, sie muss zwingend die abstrakte Klasse _AbstractComponent_ ableiten da die Methode Init einen Vergleich des Fake-Schlüssels Key vornimmt womit eine korrekte Initialisierung sichergestellt wird.

`/// <inheritdoc />
public bool Init(string paramArgument) 
{ 
    return paramArgument.Equals(Key); 
}`

* IAbstractComponent
* IDynamicClassInfo 
* IDynamicClassSetup
