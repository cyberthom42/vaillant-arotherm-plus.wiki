Vaillant hat ab Firmware-Version [351.09.01](https://www.livinglabcologne.com/eebus-devices-de/) der Wärmepumpe (HMU) bzw. der Heizstab-Steuerung/Hydraulikstation/Unitower (VWZ) die Möglichkeit einer (einstellbaren) Leistungsbegrenzung gemäß §14a EnWG (Begrenzung der Leistung/"Dimmen") implementiert, die unabhängig von den _SG-Ready_ Schaltkontakten funktioniert.

Im Zusammenspiel mit einer EEBUS- und LPC-kompatiblen Steuerbox des Stromnetzbetreibers wird über **E**EBUS ein Signal für die Leistungsbegrenzung ([EEBUS use case](https://www.eebus.org/wp-content/uploads/2023/04/20221222-EEBUS-Overview-Use-Cases-v1.7.pdf) **LPC**, _limitation of power consumption_) -  an das Vaillant-Internetgateway (z.B. VR921, VR940) gesendet. Das Gateway übersetzt das LPC-Signal (EEBUS) und sendet Vaillant-intern (über EBUS) entsprechende Vorgaben für die maximale Leistung an die Wärmepumpe, ein Abschaltsignal an den Heizstab sowie (noch unbestätigt) einen Hinweis an den Systemregler.

Der wesentliche Unterschied zum kompletten Abschalten der Wärmerzeuger (über die _SG-Ready_-Kontakte S20/S21) besteht in der nun möglichen freien Einstellbarkeit der maximal erlaubten elektrischen Leistung, was sowohl für Wärmepumpe als auch Heizstab funktioniert (passende Firmwareversionen vorausgesetzt). Bei Vorhandensein eines EBUS-Adapters kann die Leistungsbegrenzung auch ohne EEBUS-Steuerbox genutzt bzw. "zweckentfremdet" werden, z.B. um die WP-Leistung generell zu drosseln (ohne den Flüsterbetrieb bemühen zu müssen) oder an einen ggf. vorhandenen PV-Überschuss anzupassen oder vorhandene Energie aus einem Batteriespeicher entsprechend dosiert zu nutzen. Zudem lässt sich damit natürlich auch ein Wärmeerzeuger (temporär) sperren (bei Begrenzung auf 0 W).

Die Erkenntnisse dazu sind noch nicht ganz vollständig, der aktuelle Stand ist hier zusammengefasst:


**Details der Analyse:** siehe [hier](https://github.com/cyberthom42/vaillant-arotherm-plus/discussions/20#discussioncomment-16821026)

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

* **VORSICHT** - alles auf eigene Gefahr - man sollte hier wissen was man tut! Zu geringe bzw. unsinnige Leistungsvorgaben können zu ungewolltem Abschalten (oder ggf. anderem unerwarteten Verhalten) der Wärmepumpe führen! Es gibt auch zum aktuellen Zeitpunkt (2026) keine Langzeiterfahrungen, inwiefern ein Betrieb unter permanener Leistungsbegrenzung evtl. nachteilige Auswirkungen auf den Verdichter hat, insbesondere bei dauerhafter Begrenzung auf eine geringe Leistung nahe der unteren Modulationsgrenze (Stichwort: Schmierung). Da in den unterschiedlichen Wärmepumpenmodellen auch unterschiedliche Verdichtertypen verbaut sind, könnten diese Auswirkungen auch je nach Modell unterschiedlich ausfallen (hier wäre weiteres Fachwissen hilfreich!). Um einen (konservativen) Wert zum Ausprobieren zu nennen, könnte man für die Begrenzung zunächst einen Leistungswert wählen, der z.B. der maximalen elektrischen Leistung der Wärmepumpe im Flüsterbetrieb (30/40% bis 60/70% Leistungsreduzierung, je nach Modell) enstpricht.
Anlass zu Beruhigung diesbezüglich gibt vielleicht eine Information von Vaillant, die im Photovoltaik-Forum ([dieser Beitrag](https://www.photovoltaikforum.com/thread/238431-vaillant-arotherm-plus-split-pro-perform-tipps-tricks-hilfe-erfahrungen-etc/?postID=4968061#post4968061)) geteilt wurde, lt. der eine permanente Leistungsbegrenzung keine negativen Auswirkungen auf die Wärmepumpe hat.

* Überprüfung des Momentanverbrauchs ergab für die Wärmepumpe ein recht genaues Einhalten der vorgegebenen Leistungsbegrenzung mit folgenden 
  **Ausnahmen**: 1. Enteisen des Wärmetauschers der Außeneinheit: dieser automatisch eingeleitete Vorgang ist systemrelevant erfordert ggf. höhere elektrische Leistung als die Leistungsbegrenzung eigentlich erlaubt. 2. Die Leistungsbegrenzung ist an der unteren Modulationsgrenze bzw. zu niedrig (z.B. für Warmwasseraufheizung). Das bewirkt nach kurzer Laufzeit bei niedriger Leistung ein vorzeitiges Abschalten des Kompressors. Vermutung: Die gesetzte Leistungsvorgabe ist nicht ausreichend bzw. nicht sinnvoll für die angeforderte Heizleistung. 

* Die Leistungsbegrenzung ist auch über die angezeigte Kompressormodulation indirekt sichtbar. Eine Absenkung der Vorlauf-Solltemperaturen bei aktivierter Leistungsbegrenzung wurde nicht beobachtet. 

* Interessanterweise wird die Lüfter-Geschwindigkeit durch die Leistungsbegrenzung selbst nicht beeinflusst (im Gegensatz zum Flüsterbetrieb), d.h. es ist ggf. ein Betrieb mit reduzierter Leistung bei voller Lüfterdrehzahl möglich (Stichwort: weniger Abtauzyklen des Verdichters).  

* Läuft die Wärmepumpe längere Zeit mit Leistungsbegrenzung, kann nach Aufhebung der Begrenzung mit Wiederaufnahme der vollen Leistung der aktuelle Verbrauch kurz "überschießen", also höher als gewöhnlich sein, pegelt sich dann aber wieder auf normale Werte ein.

* Das Verhalten des **Heizstabs** bei aktiver Leistungsbegrenzung ist etwas anders, da nur bestimmte Heizstab-spezifische Leistungsstufen möglich sind (@tttooommmeeekkk): der Leistungsbezug des Heizstabes (in folgendem Beispiel auf 5kW bei 400V eingestellt) regelt sich nach Einschalten langsam hoch (beginnend mit 600W). Man hört auch am uniTOWER, wie nach und nach die Leistungsstufen geschaltet werden (leises Klicken). Die Leistungsstufen des Heizstabes in diesem Beispiel bei 400V-Betrieb (bis 5kW getestet, er könnte mehr) sind: 600W → 1.100W → 1.800W → 2.300W → 2.900W → 3.800W → 4.600W. Das kann/wird bei anderen Modellen oder 230V-Anschlüssen bzw. einphasigem Betrieb natürlich anders aussehen. Insofern ist es sinnvoll, die (modellabhängig bzw. anschlussabhängig) möglichen Leistungsstufen am Display des Hydraulik-Towers im LiveMonitor zu beobachten, wenn der Heizstab hochfährt (sich diese zu notieren) und die Dimm-Vorgabe dann jeweils mindestens 100W über die gewünschte Leistungsstufe einzustellen, da ansonsten die nächst-niedrigere Leistungsstufe vom Heizstab abgerufen wird. Die einstellbare Begrenzung lässt 100W-Schritte zu (also 1200 senden für 1,2kW Begrenzung, der Heizstab regelt in diesem Fall dann auf die 1.100W-Leistungsstufe).

## Aktueller Status der Leistungsbegrenzung

Ob sich Wärmepumpe und/oder Heizstab momentan im Zustand einer (externen) Leistungsbegrenzung befinden, wird Vaillant-seitig an mehreren Stellen angezeigt:

### 1. Hydraulikstation/Unitower

Im **Live Monitor** wird in der Statusanzeige des Wärmeerzeugers abwechselnd die Statusinformation (z.B. `Heizen: Kompressor aktiv/Heizstab aktiv`) und (wenn aktiv) `Externe elektrische Leistungsbegrenzung aktiv` angezeigt. (Bei Firmware-Versionen der Hydraulikstation älter als 351.09.01 wird hier nur `S.176` angezeigt, was dem Statuscode für `Externe elektrische Leistungsbegrenzung aktiv` entspricht.)

<img width="1200" height="338" alt="LiveMonitor_aktiv_all" src="https://github.com/user-attachments/assets/67620160-f53d-4ee0-a278-380bd2b6f085" />
Beispiel: Statusanzeige bei aktiver Leistungsbegrenzung des Heizstabs (Quelle: @tttooommmeeekkk)

***

In der **Konfiguration** (Handwerkerebene, Untermenü _Konfiguration → Externe Leistungsbegrenzung_) wird für die Dauer der Leistungsbegrenzung  `empfa(n)gen` angezeigt. Ist die Leistungsbegrenzung nicht aktiv, wird dort `nicht empfa(n)gen` angezeigt.

<img width="1200" height="338" alt="WP_b531_aktiv2s" src="https://github.com/user-attachments/assets/df84344c-b9e5-47c1-b18d-5ca9df85ecea" />
<img width="1200" height="338" alt="WP_b531_inaktiv1s" src="https://github.com/user-attachments/assets/ad2ed64a-6238-4bbb-861d-2b5122037279" />
(Quelle: @tttooommmeeekkk)

***
Bei aktiver Leistungsbegrenzung wird (kurz danach bzw. nach Neueinstieg in das Menü _Konfiguration_) ein bzw. zwei weitere Einträge _Leistungsbegrenzung WP_ (Wärmepumpe) und ggf. _Lstg.-begr.elektr.ZH_ (Heizstab) angezeigt. Bei Auswahl der Menüpunkte erscheint dort der aktuell gesetzte Vorgabewert für die maximale elektr. Leistung (in kW) des jeweiligen Wärmeerzeugers.

<img width="1200" height="339" alt="HS_b531_aktiv_alls" src="https://github.com/user-attachments/assets/fc83ed49-92e8-4f48-886c-3ea1f09e6ed5" />
(Quelle: @tttooommmeeekkk)

***

Für die neueren Modellreihen /8.1 und /8.2 (08.hmux0.csv) funktioniert die Leistungsbegrenzung ebenso (gleiche b531-Register, gleiches Timer-Verhalten). Bei diesen Modellen gibt es keinen Live-Monitor mehr, sondern entsprechende Statusanzeigen im  Display der Hydraulikstation unter „MENÜ | EINSTELLUNGEN | Fachhandwerkerebene | Diagnosecodes“.


<img width="945" height="117" alt="670853371-ee921ef7-e3be-4c5d-8f6f-0671bbaa6c34" src="https://github.com/user-attachments/assets/37651a56-0bcd-4f96-a2bc-96af2b4e8849" />


<img width="510" height="440" alt="670853869-6ca74d6c-0f26-4418-b0a5-c91ff734eb56" src="https://github.com/user-attachments/assets/2e7f9221-f498-44e2-80ec-a02a90881064" />
Leistungsbegrenzung aktiv

<img width="510" height="440" alt="670853808-bb4836d7-a13c-4aec-a898-f9b9378c99e0" src="https://github.com/user-attachments/assets/f958bf81-aede-48fa-be03-c70dd489c511" />
Leistungsbegrenzung inaktiv

(Quelle: @Oliver-H)

***

### 2. Systemregler

<img width="536" height="338" alt="Screenshot_20260605_100104" src="https://github.com/user-attachments/assets/0867007e-0362-4069-9320-bba48487b130" />

Menüeintrag _Ext. Leistungsreduzierung_ existiert erst ab sensoCOMFORT Version VRC 720/3. (Quelle: [Simulator](https://simulator.vaillant.com/vrc720_3/de/#/setup))

**Vermutung** (unbestätigt mangels geeignetem Sysmtemregler): Anzeige im Regler wird aktiviert durch ein EBUS-Telegramm (_write_) vom Gateway an den Systemregler (hex: `f115b531020302`, das letzte Byte der Masters entspricht UCH-kodiert dem Wert 2 als Signal für den Regler, den Menüpunkt  _Ext. Leistungsreduzierung_ auf _Aktiv_ zu setzen) sowie bei Aufhebung der Leistungsbegrenzung auch wieder deaktiviert (`f115b531020301`). Dadurch wird vermutlich allein die Anzeige des Menüpunkts gesteuert, aber nicht in die Regelegung eingegriffen.

### 3. myVaillant App
<img width="400" height="889" alt="584795907-99d18045-67d1-4271-aa75-39c91fec909ds" src="https://github.com/user-attachments/assets/182a6eaa-9fff-4b28-9710-2550b8c8d1e5" />

Die Anzeige in der App erscheint nur, wenn der jeweilige Wärmeerzeuger auch tatsächlich gerade aktiv ist.

### 4. EBUS-Adapter

**Anzeige der aktuell wirksamen externen Leistungsbegrenzung:**

Wärmepumpe:
```
08.hmu.csv:
r,,,CurrentB531PowerLimitHMU,,,,b51a,05ff355d,value,,IGN:3,,,,value,,UIN,10,kW,current external power limit
```
Heizstab:
```
76.vwz.csv:
r,,,CurrentB531PowerLimitVWZ,,,,b51a,05ff355e,value,,IGN:3,,,,value,,UIN,10,kW,current external power limit
```

Genauigkeit: 0,1 kW. Der Wert wird nur angezeigt, wenn auch eine Leistungsbegrenzung gesetzt ist (sonst meldet ebusd `ERR: invalid position in decode`). Die Anzeige funktioniert auch dann, wenn der Wärmeerzeuger gerade nicht aktiv ist.

**Anzeige der Statusinformation:**

Der Statuscode 176 wird bei aktivierter Leistungsbegrenzung als **sekundärer** Statuscode in den Registern `b503 0003` und `b509 540200530d` mitgeschickt (man muß das 3. und 4. Byte der Antwort auch mit auswerten). Ist die Leistungsbegrenzung aktiv, hat das dann den Wert `b000` (UIN kodiert: 176). Wenn die Leistungsbegrenzung inaktiv ist, steht dort `ffff` was zu '-' dekodiert wird (in Home Assistant wird dann bei der Entität dann 'unbekannt' stehen). Der Statuscode wird auch angezeigt, wenn der Wärmeerzeuger gerade nicht aktiv ist.

Wird die Wärmepumpe auf 0 W begrenzt, so wird der Kompressor für den Zeitraum der Begrenzung gesperrt (Anzeige primärer Statuscode 102: `Kompressor gesperrt`).

Die entsprechend aktualisierten Definitionen für die Statuscodes lauten:

```
08.hmu.csv/76.vwz.csv:
r,,,RunDataStatuscode,,,,b509,540200530d,value,,IGN:4,,,,value,,UIN,34=Frostschutz;100=Standby;101=Kompressorabschaltung;102=Kompressor gesperrt;103=Heizen Vorlauf;104=Kompressor aktiv;107=Heizen Nachlauf;114=Kuehlen Kompressor aktiv;125=Heizstab;131=Warmwasser Kompressorabschaltung;132=Warmwasser Kompressor gesperrt;133=Warmwasser Vorlauf;134=Warmwasser Kompressor aktiv;135=Warmwasser Heizstab aktiv;137=Warmwasser Nachlauf;141=Heizstababschaltung;142=Heizstab gesperrt;173=EVU Sperre;176=Ext. Leistungsbegrenzung;202=Pruefprogramm Entlueftung;203=Aktortest;212=Fehler Regler nicht erkannt;240=Fehler Kompressoroel Umgebung zu kalt;252=Luefter 1 blockiert;255=Luefter 1 Einlasstemp zu hoch;256=Luefter 1 Einlasstemp zu niedrig;260=Luefter 2 blockiert;273=Vorlauftemp zu niedrig;275=Durchfluss zu niedrig;276=Sperrkontakt S20 offen;277=Pumpenfehler Gebaeudekreis;280=Fehler Umrichter Kompressor;281=Fehler Umrichter Netzspannung;282=Fehler Umrichter Ueberhitzung;283=Enteisung zu lang;284=Vorlauf Enteisung zu niedrig;285=Temp Kompressorauslass zu niedrig;286=Heissgastemp Schalter geoeffnet;287=Luefter 1 Wind;288=Luefter 2 Wind;289=Strombegrenzung aktiv;290=Einschaltverzoegerung Kompressor;302=Hochdruckschalter geoeffnet;303=Kompressorauslass zu hoch;304=Verdampfungstemp zu niedrig;305=Kondensationstemp zu niedrig;306=Verdampfungstemp zu hoch;308=Kondensationstemp zu hoch;312=Ruecklauftemp zu niedrig;314=Ruecklauftemp zu hoch;351=Heizstab Vorlauftemp zu hoch;516=Enteisung;575=Umrichter interner Fehler;581=Umrichter nicht erkannt;590=Vier-Wege-Ventil Position nicht korrekt,,,value2,,UIN,176=Externe Leistungsbegrenzung,,
r,,,Statuscode,,,,b503,0003,value,,UIN,34=Frostschutz;100=Standby;101=Kompressorabschaltung;102=Kompressor gesperrt;103=Heizen Vorlauf;104=Kompressor aktiv;107=Heizen Nachlauf;114=Kuehlen Kompressor aktiv;125=Heizstab;131=Warmwasser Kompressorabschaltung;132=Warmwasser Kompressor gesperrt;133=Warmwasser Vorlauf;134=Warmwasser Kompressor aktiv;135=Warmwasser Heizstab aktiv;137=Warmwasser Nachlauf;141=Heizstababschaltung;142=Heizstab gesperrt;173=EVU Sperre;176=Ext. Leistungsbegrenzung;202=Pruefprogramm Entlueftung;203=Aktortest;212=Fehler Regler nicht erkannt;240=Fehler Kompressoroel Umgebung zu kalt;252=Luefter 1 blockiert;255=Luefter 1 Einlasstemp zu hoch;256=Luefter 1 Einlasstemp zu niedrig;260=Luefter 2 blockiert;273=Vorlauftemp zu niedrig;275=Durchfluss zu niedrig;276=Sperrkontakt S20 offen;277=Pumpenfehler Gebaeudekreis;280=Fehler Umrichter Kompressor;281=Fehler Umrichter Netzspannung;282=Fehler Umrichter Ueberhitzung;283=Enteisung zu lang;284=Vorlauf Enteisung zu niedrig;285=Temp Kompressorauslass zu niedrig;286=Heissgastemp Schalter geoeffnet;287=Luefter 1 Wind;288=Luefter 2 Wind;289=Strombegrenzung aktiv;290=Einschaltverzoegerung Kompressor;302=Hochdruckschalter geoeffnet;303=Kompressorauslass zu hoch;304=Verdampfungstemp zu niedrig;305=Kondensationstemp zu niedrig;306=Verdampfungstemp zu hoch;308=Kondensationstemp zu hoch;312=Ruecklauftemp zu niedrig;314=Ruecklauftemp zu hoch;351=Heizstab Vorlauftemp zu hoch;516=Enteisung;575=Umrichter interner Fehler;581=Umrichter nicht erkannt;590=Vier-Wege-Ventil Position nicht korrekt,,,value2,,UIN,176=Externe Leistungsbegrenzung,,
```

(sekundärer Statuscode: `value2`, primärer Statuscode: `value`)

Anpassung der Definitionen nach altem CSV-Format siehe [hier](https://github.com/cyberthom42/vaillant-arotherm-plus/discussions/20#discussioncomment-16902739).

Der Status der externen Leistungsbegrenzung kann auch über folgende Definition ausgelesen werden:

```
08.hmu.csv:
r,,,ExtSignalB531PowerLimit,,,,b51a,05ff355c,value,,IGN:3,,,,value,,UCH,0=off;1=on,,
```

## LPC-Limits und FailSafe-Verhalten

Jeder LPC-fähige Wärmeerzeuger teilt über ein eigenes B531-Register, das z.B. regelmäßig vom Gateway abgefragt wird, untere und obere Grenzwerte (Limits)  für die Leistungsbegrenzung mit. 

Diese LPC-Limits lassen sich über EBUS abfragen, sowohl von der Wärmepumpe (08.hmu.csv) als auch vom Heizstab (76.vwz.csv):

```
r,,,B531FailsafePowerLimit,,,,b531,02,lowerlimit,,UIN,-10,W,,upperlimit,,UIN,-10,W,
```

Das **untere** Limit (`lowerlimit`) ist z.B. für die Arotherm Split VWL 105/5 AS S2 (Firmware: 351.09.02) auf 960 W und das **obere** Limit/Failsafe-Wert (`upperlimit`) auf 3300 Watt voreingestellt.

Bei Wärmepumpen entspricht das **untere** LPC-Limit (`lowerlimit`) der elektrischen Leistung der unteren Modulationsgrenze (modellabhängig), unterhalb der der Kompressor nicht anlaufen wird (Anzeige primärer Statuscode 102: `Kompressor gesperrt`). Ebenso wird der Heizstab mit einem unteren LPC-Limit, das  kleiner als die niedrigste Leistungsstufe des Heizstabs (siehe oben) ist, abgeschaltet (noch unbestätigt).

Im Gegensatz dazu repräsentiert das **obere** LPC-Limit (`upperlimit`) nicht zwangsläufig den oberen Grenzwert der möglichen LPC-Leistungsbegrenzung (die z.B. **manuell** per (E)EBUS auch auf höhere Werte gesetzt werden kann), sondern ist die elektrische Leistung, auf die **automatisch** durch das Gateway limitiert wird, wenn ein LPC-Signal über EEBUS anliegt (z.B. vom Energy-Manager). Dabei wird zunächst die Wärmepumpe bei der Nutzung des Leistungsbudgets priorisiert (bis zum oberen LPC-Limit), die verbleibende Leistung wird dem Heizstab zugeordnet. Interessant ist in diesem Zusammenhang auch, daß der Wert für das obere LPC-Limit (`upperlimit`) des Heizstabs über die jeweils eingestellten maximale Leistung des Heizstabs (Einstellung D.126 in der Hydraulikstation) geändert werden kann (siehe dazu [Analysen von @meierchen006](https://github.com/john30/ebusd-configuration/pull/680#issuecomment-7706920823)). Für die Wärmepumpe ist eine Beeinflussungsmöglichkeit des oberen LPC-Limits (`upperlimit`) bisher nicht bekannt. 

Für den Fall, daß die EEBUS-Verbindung zwischen der LPC-Steuerbox des Netzbetreibers (bzw. dem lokalen Energiemanager) und dem Gateway unterbrochen wird (also das EEBUS "hartbeat"-Signal für mind. zwei Minuten ausfällt), setzt das Gateway den **oberen** LPC-Grenzwert (`upperlimit`), der in diesem Fall als "Ausfall"-Ersatzwert (**Failsafe**) zur  Leistungsbegrenzung des Wärmeerzeugers genutzt wird. Hintergrund dieses Verhaltens ist vermutlich, daß selbst bei Kommunikationsproblemen mit der Steuerbox eine Leistungsbegrenzung sichergestellt wird, um das Netz auch in diesem Fall zu schützen.

## Leistungsbegrenzung über EEBUS (Home Assistant)

Der Vollständigkeit halber (bisher nicht selbst getestet) sei auf diesen Ansatz hingewiesen, der über eine EEBUS-Integration für Home Assistant funktioniert. Es wird von Home Assistant über eine zwischengeschaltete EEBUS bridge (Software, kann lokal laufen) mit dem Vaillant-Gateway (VR921/VR940) direkt über EEBUS kommuniziert. Ein EBUS-Adapter sowie ebusd-Installation ist in diesem Fall nicht notwendig. Es lassen sich allerdings deutlich weniger Daten/Parameter auslesen/beeinflussen als über EBUS/ebusd.

[https://github.com/volschin/eebus-ha-bridge](https://github.com/volschin/eebus-ha-bridge)
