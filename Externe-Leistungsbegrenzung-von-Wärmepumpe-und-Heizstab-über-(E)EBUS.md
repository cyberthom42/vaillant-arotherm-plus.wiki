Vaillant hat ab Firmware-Version [351.09.01](https://www.livinglabcologne.com/eebus-devices-de/) der Wärmepumpe (HMU) bzw. der Heizstab-Steuerung/Hydraulikstation/Unitower (VWZ) die Möglichkeit einer (einstellbaren) Leistungsbegrenzung gemäß §14a EnWG (Begrenzung der Leistung/"Dimmen") implementiert, die unabhängig von den _SG-Ready_ Schaltkontakten funktioniert.

Im Zusammenspiel mit einer Steuerbox des Stromnetzbetreibers wird über **E**EBUS ein Signal für die Leistungsbegrenzung ([EEBUS use case](https://www.eebus.org/wp-content/uploads/2023/04/20221222-EEBUS-Overview-Use-Cases-v1.7.pdf) **LPC**, _limitation of power consumption_) -  an das Vaillant-Internetgateway (z.B. VR921) gesendet. Das Gateway übersetzt das LPC-Signal (EEBUS) und sendet Vaillant-intern (über EBUS) entsprechende Vorgaben für die maximale Leistung an die Wärmepumpe, ein Abschaltsignal an den Heizstab sowie (noch unbestätigt) einen Hinweis an den Systemregler.

Der wesentliche Unterschied zum kompletten Abschalten der Wärmerzeuger (über die _SG-Ready_-Kontakte S20/S21) besteht in der nun möglichen freien Einstellbarkeit der maximal erlaubten elektrischen Leistung, was sowohl für Wärmepumpe als auch Heizstab funktioniert (passende Firmwareversionen vorausgesetzt). Bei Vorhandensein eines EBUS-Adapters kann die Leistungsbegrenzung auch ohne EEBUS-Steuerbox genutzt bzw. "zweckentfremdet" werden, z.B. um die WP-Leistung an vorhandenen PV-Überschuss anzupassen oder vorhandene Energie aus einem Batteriespeicher entsprechend dosiert zu nutzen.

Die Erkenntnisse dazu sind noch nicht ganz vollständig, der aktuelle Stand ist hier zusammengefasst:


**Vorgehensweise der Analyse:** siehe [hier](https://github.com/cyberthom42/vaillant-arotherm-plus/discussions/20#discussioncomment-16821026)

## Momentanverbrauch auslesen

Übermittlung der aktuellen elektrischen Leistung von Wärmepumpe bzw. Heizstab an das Gateway (EBUS) bzw. Steuerbox (EEBUS MPC, _monitoring of power consumption_) erfolgt Watt-genau durch Auslesen des EBUS-Registers `b516 14`:
```
08.hmu.csv/76.vwz.csv:
r,,,ElectricPowerConsumptionWatt,,,,b516,14,value,,IGN:1,,,,value,,EXP,,W,current electrical power consumption (Watt)
```

## Leistungsbegrenzung setzen/löschen
erfolgt (in Watt, auf 10 Watt genau) durch Schreiben in das EBUS-Register `b531 01` (z.B. per `ebusctl`, `MQTT`, hex-Telegramm):

```
08.hmu.csv:
w,hmu,,B531PowerLimit,external electrical power limit,,,b531,01,value,,UIN,-10,W,
```
```
76.wvz.csv
w,vwz,,B531PowerLimit,external electrical power limit,,,b531,01,value,,UIN,-10,W,
```
**z.B. Leistungsbegrenzung Wärmepumpe auf 900 Watt setzen:**

`ebusctl write -c hmu B531PowerLimit 900`

MQTT-Topic: 
`ebusd/hmu/B531PowerLimit/set` (Leistungsvorgabe als Payload)

**z.B. Leistungsbegrenzung Heizstab auf 1100 Watt setzen:**

`ebusctl write -c vwz B531PowerLimit 1100`

MQTT-Topic: 
`ebusd/vwz/B531PowerLimit/set` (Leistungsvorgabe als Payload)

**Leistungsbegrenzung Wärmepumpe deaktivieren:**

`ebusctl write -c hmu B531PowerLimit -`

**vollständige Leistungsbegrenzung Heizstab (Heizstab aus):**

`ebusctl write -c vwz B531PowerLimit 0`

* **WICHTIG**: Die Leistungsbegrenzung wird **15 min** nach Aktivierung **automatisch** in der HMU/VWZ **deaktiviert** (ohne daß man im `b531 01` Register eine Änderung mitbekommt, d.h. wird nicht über den EBUS geschickt). Das bedeutet, daß man die Leistungsbegrenzung spätestens alle 15 min durch  Schreiben von `b531 01` erneuern muß (z.B. durch Automation realisierbar). Im Betrieb mit der §14a Steuerbox wird durch das Gateway alle 5 min die Leistungsbegrenzung durch Schreiben des Registers  `b531 01` in der HMU/VWZ erneuert.

* **VORSICHT** - alles auf eigene Gefahr - man sollte hier wissen was man tut! Zu geringe bzw. unsinnige Leistungsvorgaben können zu ungewolltem Abschalten (oder permanter Drosselung oder ggf. anderem unerwarteten Verhalten) der Wärmepumpe führen!

* Überprüfung des Momentanverbrauchs ergab teilweise recht genaues Einhalten der vorgegebenen Leistungsbegrenzung. Ausnahme: Leistungsbegrenzung ist an der unteren Modulationsgrenze bzw. zu niedrig (z.B. für Warmwasseraufheizung). Das bewirkte nach kurzer Laufzeit bei niedriger Leistung ein vorzeitiges Abschalten des Kompressors. Vermutung: Die gesetzte Leistungsvorgabe nicht ausreichend bzw. sinnvoll für die angeforderten Heizleistung. 

* Die Leistungsbegrenzung ist auch über die angezeigte Kompressormodulation/Lüftergeschwindigkeit indirekt sichtbar. Eine Absenkung der Vorlauf-Solltemperaturen bei aktivierter Leistungsbegrenzung wurde nicht beobachtet.

* Läuft die Wärmepumpe längere Zeit mit Leistungsbegrenzung, kann nach Aufhebung der Begrenzung mit Wiederaufnahme der vollen Leistung der aktuelle Verbrauch kurz "überschießen", also höher als gewöhnlich sein, pegelt sich dann aber wieder auf normale Werte ein.



_[under construction]_
