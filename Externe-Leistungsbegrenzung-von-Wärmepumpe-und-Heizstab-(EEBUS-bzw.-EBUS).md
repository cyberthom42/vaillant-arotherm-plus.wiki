

Vaillant hat ab Firmware-Version [351.09.01](https://www.livinglabcologne.com/eebus-devices-de/) der Wärmepumpe (HMU) bzw. der Heizstab-Steuerung/Hydraulikstation (VWZ) die Möglichkeit einer (einstellbaren) Leistungsbegrenzung gemäß §14a EnWG (Begrenzung der Leistung/"Dimmen") implementiert, die unabhängig von den _SG-Ready_ Schaltkontakten funktioniert.

Im Zusammenspiel mit einer Steuerbox des Stromnetzbetreibers wird über **E**EBUS ein Signal für die Leistungsbegrenzung ([EEBUS use case](https://www.eebus.org/wp-content/uploads/2023/04/20221222-EEBUS-Overview-Use-Cases-v1.7.pdf) **LPC**, _limitation of power consumption_) -  an das Vaillant-Internetgateway (z.B. VR921) gesendet. Das Gateway übersetzt das LPC-Signal (EEBUS) und sendet Vaillant-intern (über EBUS) entsprechende Vorgaben für die maximale Leistung an die Wärmepumpe, ein Abschaltsignal an den Heizstab sowie (noch unbestätigt) einen Hinweis an den Systemregler.

Der wesentliche Unterschied zum kompletten Abschalten der Wärmerzeuger (über die _SG-Ready_-Kontakte S20/S21) besteht in der nun möglichen freien Einstellbarkeit der maximal erlaubten elektrischen Leistung, was sowohl für Wärmepumpe als auch Heizstab funktioniert (passende Firmwareversionen vorausgesetzt). Bei Vorhandensein eines EBUS-Adapters kann die Leistungsbegrenzung - auch ohne EEBUS-Steuerbox - genutzt und "zweckentfremdet" werden, z.B. um die WP-Leistung an vorhandenen PV-Überschuss anzupassen oder vorhandene Energie aus einem Batteriespeicher entsprechend dosiert zu nutzen.

Die Erkenntnisse dazu sind noch nicht vollständig, der aktuelle Stand ist hier zusammengefasst:


**Vorgehensweise der Analyse:**

siehe [hier](https://github.com/cyberthom42/vaillant-arotherm-plus/discussions/20#discussioncomment-16821026)

**Ergebnisse:**

_[under construction]_
