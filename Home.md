Die nachfolgenden Informationen sind unverbindlich und beschreiben ausschließlich meine Beobachtungen sowie die Beobachtungen von Forumsmitgliedern.

# Informationen
## Berechnungen
* Ermittlung Kälteertrag: dafür gibt es keine Sensoren, es wird berechnet.
* Berechnung VL Soll über Heizkurve: es gibt keine exakte Berechnung von Vaillant, eine Annäherung (HT Forum): 

$VL_{soll} = T_{wunsch} + (2,8 * Heizkurve^{0,8})*(T_{wunsch}- T_{außen})^{0,75}$

## PV-Ready / SG-Ready
### Vorbereitungen
* Relais Kontakt des Wechselrichters mit Klemme X41 verbinden (lassen)
* Im Controller (z.B. 720/720f) den Multifunktionseingang (ME) auf Photovoltaik stellen
### Beobachtungen und Erfahrungen
* Laut Anleitung sollte als erstes mit WW-Aufbereitung gestartet werden, dies ist nicht immer der Fall (nach weiteren Beobachtungen wird hier noch ergänzt)
* Im Heizbetrieb wird die Soll VL um ca. 5 Grad angehoben (Beobachtungen müssen noch zeigen, ob die Soll VL immer angehoben wird oder die Soll RT, das resultiert dann auch in einer Anhebung der Soll VL
* ebus-Beobachtung: Hc1ActualFlowTempDesired wird nicht angehoben, es wird aber die Soll-VL Temp im Feld `hmu SetMode` angehoben, dabei ist zu beobachten, dass das Energieintegral fällt, obwohl VL höher als `Hc1ActualFlowTempDesired` ist. 

# Einstellungen
## Flüstermodus
* 40 % FB (Reduktion) = Maximale Kompressorleistung 60 %
* 60 % FB (Reduktion) = Maximale Kompressorleistung 40 %
* Flüsterbetrieb ist nur bis maximal 60 % FB möglich.
* Bei 60 % Flüsterbetrieb moduliert die Pumpe nur noch zwischen 25-40 % Leistung.
## Warmwasser
* Betriebsarten:
  * ECO - eigene Beobachtung:  Kompressor arbeitet konstat bei 40 rpm (beobachtet bei 55/6)
  * ECO - Aussage Vaillant (Aussage Forumsmitglied): ECO arbeitet bis -7 Grad bei max . 50% Kompressorleistung , darunter wird die Begrenzung aufgehoben. Es sollte also möglich sein, den ECO-Modus permanent aktiviert zu haben.
https://www.hausbau-forum.de/threads/vaillant-arotherm-plus-vwl-35-55-75.42822/post-610227
  * Normal - Nahezu Vollast, fängt mit 120 rpm an, geht dann auf 110 rpm zurück
  * Balance - Fängt mit 120 rpm an, geht dann auf 40 rpm zurück
