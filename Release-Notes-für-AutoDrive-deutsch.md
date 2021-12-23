# Release 2.0.0.2 (23.12.2021):

## Bugfixes:
- LUA-Fehler in der Synchro (Dedi-Server) #61
- LUA-Fehler im Helfer-HUD, wenn man nicht in einem Fahrzeug saß #66
- LUA-Fehler bzgl. Y-Koordinate #68
- automatische Streckgenerierung erstellt Routen über den Kartenrand hinaus #64
- Wasser wird nicht geladen #62
- Abfahrer versenkt sich im See #71
- mittlere Maustaste greift Wegpunkte #73
- Ladewagen mit Siliermitteltank fahren nach dem Abladen nicht weiter #74

## Neue Funktionen:
- Debug-Infos für die Anfangspunkte einer Wegstrecke #36
- Tastenbelegung für das Schicken zur Reparatur #78

## Sonstiges:
- Verbesserung bei der automatischen Kurvenerstellung (letztes Segment) #23
- Verbesserung bzgl. Motorabschaltung (z.Bsp. beim Überladen) #70
- Verbesserung beim Auffüllen einer Saatmaschine (Dünger&Saatgut) #72
- AD-Zielpunkte werden im Helfer-HUD über den LS22-Zielen angezeigt #77

## Experimentell:
- Verbesserung bzgl. Anbaugeräte einklappen #75
- U-Turn der Abfahrer auf min. reduziert

***

# Release 2.0.0.1 (22.12.2021):

## Bugfixes:
- automatische Routenerstellung funktionierte nicht korrekt (doppelte Linien, Sackgassen, fehlende Abbiegespuren), bei der Neuerstellung werden nun aber keine Kreuzungen mehr erstellt #4
- Verschieben von Wegpunkten teilweise gefixt (Anpassung Click2Switch noch notwendig) #5
- Wiederherstellung der Kameradrehungswerte nur beim PostLoad. Soll Probleme verhindern, wenn andere Mods diese Drehungen deaktivieren (z.Bsp. Click2Switch).
- Server meldet unbekannte zuviele Dateien #3
- Beim Speichern ging unter gewissen Umständen die Config bzw. das Streckennetz verloren #55
- Zielpunkte mit einstelligen Wert wurden nicht gespeichert #16
- Falsche Meldung, wenn man während der Fahrt anderen Wegpunkt auswählt #19
- Fehlermeldung, wenn ein Fahrzeug zum Abschluss eines Auftrages parken sollte, aber kein P zugewiesen war #34
- im MP hörten andere immer die Sounds von demjenigen, welcher gerade im Editor-Modus aktiv war (nur noch hörbar, wenn man selber im Editor-Modus ist) #46

## Neue Funktionen:
- AD kann im Helfer-HUD gesteuert werden #9

## Sonstiges:
- einige Übersetzungen korrigiert (vielen Dank an alle Helfer!)
- Hintergrund/Transparenz vom HUD verbessert

***

# Release 2.0.0.0 (17.12.2021)

## Neue Funktionen:
- Automatische Erstellung von Straßennetzen basierend auf den Verkehrs- und KI-Splines innerhalb einer Karte hinzugefügt
- Automatische Kurvenerstellung beim Verbinden von Wegpunkten wurde hinzugefügt (per Mausrad steuer-/einstellbar)
- Meldungen im HUD zur Überprüfung der Ernter-/Abfahrer-Verbindung hinzugefügt
- Einstellung zur Steuerung des Verhaltens des aktiven Abfahrers hinzugefügt
- Sounds hinzugefügt (in den Einstellungen de-/aktivierbar)
- Option zum Erstellen von Standard-AD-Einstellungen für neue Fahrzeuge hinzugefügt
- Option zum Zurücksetzen auf die Standard-AD-Einstellungen für vorhandene Fahrzeuge hinzugefügt
- Option hinzugefügt, um automatisch zu Reparaturpunkten (Werkstatt) zu fahren
- Automatische Auswahl des Abladeziels (anhand des Verkaufspreises)
- Automatische Auswahl von Abholpunkten hinzugefügt (anhand des Einkaufspreises)
- Automatische Zielpunkterstellung bei Ablade-/Ladeauslösern, wenn diese von der automatischen Ablade-Zielauswahl erfasst werden

## Überarbeitungen / Updates:
- Überarbeitung der kompletten GUI und viele Code-Anpassungen für den LS22
- Überarbeitung Tanken
- Überarbeitete AIVE-Unterstützung
- Einige Verbesserungen am Abfahrer
- Unterstützung für maximales Gewicht statt Litern/m³ bei Anhängern hinzugefügt
- Dynamische Objekte werden von der Kollisionsprüfung ausgenommen, z.B. Ballen auf frontmontierten Gabeln

## Sonstiges:
- der BGA-Modus wurde vorerst entfernt
- die Funktion "Tipp des Tages" wurde entfernt