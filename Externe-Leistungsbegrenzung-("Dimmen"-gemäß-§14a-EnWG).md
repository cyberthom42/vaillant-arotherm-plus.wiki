# Externe Leistungsbegrenzung von Wärmepumpe und Heizstab (EEBUS bzw. EBUS)

Vaillant hat ab Firmware-Version [351.09.01](https://www.livinglabcologne.com/eebus-devices-de/) der Wärmepumpe (HMU) bzw. der Heizstab-Steuerung/Hydraulikstation (VWZ) die Möglichkeit einer (einstellbaren) Leistungsbegrenzung gemäß §14a EnWG (Begrenzung der Leistung/"Dimmen" auf max. 4.2 kW) implementiert, die unabhängig von den _SG-Ready_ Schaltkontakten funktioniert. Im Zusammenspiel mit einer Steuerbox des Stromnetzbetreibers wird über **E**EBUS ein Signal für die Leistungsbegrenzung ([EEBUS use case](https://www.eebus.org/wp-content/uploads/2023/04/20221222-EEBUS-Overview-Use-Cases-v1.7.pdf) _LPC, limitation of power consumption_) -  an das Vaillant-Internetgateway (z.B. VR921) gesendet. Das Gateway übersetzt das LPC-Signal und sendet (Vaillant-intern) über EBUS entsprechende Vorgaben für die maximale Leistung an die Wärmepumpe, ein Abschaltsignal an den Heizstab sowie (noch unbestätigt) einen Hinweis an den Systemregler.

Der wesentliche Unterschied zum kompletten Abschalten der Wärmerzeuger (über die _SG-Ready_-Kontakte S20/S21) besteht in der nun möglichen freien Einstellbarkeit der maximal erlaubten elektrischen Leistung, was sowohl für Wärmepumpe als auch Heizstab funktioniert (passende Firmwareversion vorausgesetzt). Bei Vorhandensein eines EBUS-Adapters kann des Leistungsbegrenzung auch - unabhängig von einer EEBUS-Steuerbox - für andere "zweckentfremdet" werden, z.B. um die WP-Leistung an vorhandenen PV-Überschuss anzupassen oder vorhandene Energie aus einem Batteriespeicher entsprechend dosiert zu nutzen.

Die Erkenntnisse dazu sind noch nicht vollständig, der aktuelle Stand hier zusammengefasst:


### Vorgehensweise der Analyse:

* Software-Emulation einer §14a Steuerbox über[ ControlBox](https://github.com/CiNcH83/controlbox) inkl. Web-Frontend
* Aktivierung EEBUS in myVaillant-App und Aufnahme der emuliertem Steuerbox als vertrauenswürdiges Gerät (erfordert Internet-Verbindung des Gateways während der Registrierung der Steuerbox)
* Aktivierung des EEBUS _use case_ LPC (Leistungsbegrenzung) über Web-Frontend der ControlBox (max. elektrische Leistung, Zeitdauer der Begrenzung)
* Verfolgung des EBUS-Traffics über EBUS-Adapter und ebusd-Logfile-Auswertung
* System: Arotherm Split VWL 105/5 AS S2 (Firmware: 351.09.02), Hydraulikstation VWL 127/5 IS (Firmware: 351.05.22), Regler VRC720/2 (Firmware: 411.05.14), Internet-Gateway VR921 (Firmware: 357.40.39)
* Überprüfung der Leistungsbegrenzung über EBUS-Register b516 14 (s. Ergebnisse Punkt 1)

_[under construction]_
