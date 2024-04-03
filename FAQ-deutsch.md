**Beim Streckennetz-Debugging habe ich verschiedene Zielpunkteinträge im Ordner AD_Debug. Was bedeuten diese?**

- 1_ = Ende einer Einwegstrecke ohne Verbindung 
- 2_ = Winkel für rückwärts fahren ist größer als 90° 
- 3_ = Anfang einer Einwegstrecke ohne Verbindung 
- 4_ = Anfang oder Ende einer beidseitigen Strecke ohne Verbindung 
- 9_ = hier könnte ein Fehler vorliegen 

Diese verschwinden automatisch, wenn man das Streckennetz-Debugging deaktiviert.

**Welche Linienfarbe bedeutet was?**
-  grün = in eine Richtung befahrbar (Hauptstrasse)
-  gelb = in eine Richtung befahrbar (Nebenstrecke)
-  dunkelblau = in beide Richtungen befahrbar (Hauptstrasse)
-  braun = in beide Richtungen befahrbar (Nebenstrasse)
-  hellblau = wird rückwärts befahren
 
**AutoDrive startet nicht / wird nicht in der Modliste angezeigt**  
Löche alle ZIP Dateien mit dem Namen "AutoDrive" aus deinem mods-Ordner raus.  
Lade anschließend die Datei von hier neu runter: https://github.com/Stephan-S/FS22_AutoDrive/releases/latest/download/FS22_AutoDrive.zip  

**Die Wegpunkte werden nicht mehr angezeigt aber die Linien schon**  
Drücke die rechte STRG-Taste einmal.  

**Es werden weder Wegpunkte noch Linien angezeigt.**  
Schließe das Spiel und navigiere in den Ordner "Dokumente\My Games\FarmingSimulator2022\shader_cache". Lösche dort alle enthaltenen Dateien raus.  
Wenn du nun ein savegame lädst, sollte das AD-Netz wieder sichtbar sein.  
Hinweis: der Cache wird neu aufgebaut und während dieser Zeit kann es im Spiel zu Rucklern kommen.  