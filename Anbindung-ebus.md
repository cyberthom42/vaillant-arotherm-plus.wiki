Hier wird die Anbindung über ebus beschrieben. (In Arbeit)
# Software
Basis ist dieses tolle Projekt:
https://github.com/john30/ebusd

# Beispiele Monitoring
Hier ein Beispiel für ein Dashboard (aroTHERM plus 55/6)
![](https://abload.de/img/dashboardrocds.jpg)

# Steuerung über ebus (erfolgreich getestet)
`ebusctl write -c basv Hc1MinFlowTempDesired 30`

`ebusctl write -c basv  Hc1SummerTempLimit 17`

`ebusctl write -c basv  HwcTempDesired 55`

`ebusctl write -c basv Hc1AutoOffMode (0=frostprotection;1=lowering;2=eco)`

# Steuerung (bisher ohne Erfolg)
`ebusctl write -c hwc load on`

`ebusctl w -c basv HwcSFMode 6 (soll den WW Speicher laden)`

# Interpretation von ebus-Werten
* hmu.State.2
  * 225: Flüsterbetrieb
  * 193: Heizen
  * 192: Nachtabsenkung
  * 120: manueller Heizmodus (geändert von Zeitprogramm auf manuell)
* hmu.State.0
  * Hängt mit der Kompressormodulation zusammen, Werte sind im unteren Bereich aber eher 50% von KompressorUtil. Nahe 100 sind die Werte gleich
* hmu.State.3
  * 160 Flüsterbetrieb aktiv, eitfenster Heizen und/oder WW Standby
  * 161  Flüsterbetrieb aktiv, Zeitfenster Heizen (bzw. AT Durchheizen) oder WW aktiv
  * 128 Flüstermodus aus, Zeitfenster Heizen und/oder WW Standby
  * 129 Flüstermodus aus, Zeitfenster Heizen (bzw. AT Durchheizen) oder WW aktiv

# Unbekannte HEX-Werte
* f115b52406020003001b00
  * 0601031b000000 (veto Heizen nicht aktiv)
  * 0601031b000400 (veto Heizen aktiv)
* Broadcast
  * `grep BC /var/log/ebusd.log | grep -v 10feb50502 | grep -v 10feb510020601 | grep -v 10feb50802 | grep -v 10feb50502 | grep -v 10feb51603 | grep -v 10feb51608`
  * 10feb505025c00 (immer 5c00)
  * 10feb508020900 (nois reduction off)
  * 10feb508020901 (nois reduction)
  * 10feb510020601 (immer 0601)
  * 10feb516080019521008040623
  * 10feb51603010009
  * 10feb51603019106

