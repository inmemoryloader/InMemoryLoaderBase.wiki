## Beschreibung 
Jede InMemoryLoader-Komponente ist nach einem bestimmten Pattern aufzubauen, zuerst scheint es ungewöhnlich so viel zusätzlichen Code zu schreiben um Klasse X/Y ausführen zu können. Spätestens nach InMemmoryLoaderCommon ist es jedoch klar sein wieso weshalb warum... 

# Inhalt InMemoryLoaderBase .DLL 
Jede Komponente muss zwingend die abstrakte Klasse AbstractComponent ableiten. Sie enthält die Methode Init die einen Vergleich des Fake-Schlüssels Key vornimmt womit eine korrekte Initialisierung sichergestellt wird. 
