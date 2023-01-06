Die Arbeitszahl kann selbst ermittelt werden oder auch z.B. in der Hydraulikstation abgelesen werden.

# Arbeitszahl Vaillant (Hydraulikstation)
Durch Datenanalyse konnten wir folgende Beobachtung machen und verifizieren:

**Die Arbeitszahl, welche durch die Hydraulikstation ausgegeben wird, passt gut zur Arbeitszahl, die mit externen Stromzählern ermittelt wurden sowie aus der physikalischen Wärmeabgabe (Durchfluss, Vorlauftemperatur und Rücklauftemperatur).**

Im Ergebnis scheint die Hydraulikstation eine recht gute Annäherung der tatsächlichen JAZ zu berechnen, die alle Gegebenheiten wie Enteisungsvorgänge berücksicht.

Folgendes Diagramm zeigt wie die Arbeitszahl Heizen im Fall der Wärmepumpe von cyberthom42 sehr genau passt zur eigenen ermittelten Arbeitszahl. Durch Abzug von 13 Watt auf den real ermittelten Stromverbrauch ergibt sich so diese Kurve.

Dieser pauschale Abzug könnte einem festen Fehler im internen Zähler entsprechen. Oder einem Verbraucher, der nicht durch Vaillant gemessen wird. 13 Watt entspricht hier dem StandBy-Verbrauch.

* Blaue Kurve = Arbeitszahl des Monats Dezember laut Hydraulikstation
* Orange Kurve = Arbeitszahl berechnet anhand VL, RL, Durchfluss und elektrischer Leistung laut Zähler

![image](https://user-images.githubusercontent.com/3678079/210962737-c93cb0e7-807c-4d18-8a1f-5ca7a8ecab16.png)

# Heizlast

Die aktuelle Heizleistung ergibt sich aus Durchfluss, Vorlauftemperatur und Rücklauftemperatur (sowie Dichte und Wärmekapazität von Wasser)

$Heizleistung = (T_{Vorlauf}-T_{Rücklauf}) * 1 \frac{kg}{l} * 1,16 \frac{Wh}{kg*K} * Durchfluss$

Mithilfe dieser Werte lässt sich (auch unabhängig von der Vaillant-internen Ermittlung) ein Heizertrag errechnen. Da bei Enteisungen der Rücklauf > Vorlauf ist, werden diese mit negativem Vorzeichen vom Heizertrag abgezogen.

# Stromverbrauch und Energieertrag laut Vaillant

Vaillant ermittelt den intern angegebenen Stromverbrauch für das Heizen vermutlich so:

"Heizungspumpe an" UND "Keine Enteisung" DANN zählt Stromverbrauch zum Stromverbrauch (Heizen)

<img width="519" alt="image" src="https://user-images.githubusercontent.com/3678079/210827589-a11d055a-149d-4a28-9eee-d50216880e68.png">


Da aber keine Enteisungen mitgerechnet werden, ist diese Angabe für eine eigene Berechnung der Arbeitszahl nutzlos. Die Vaillant-interne Arbeitszahlberechnung scheint anders zu funktionieren. Enteisungen haben hier eine Auswirkung auf die Arbeitszahl. Zumindest aber scheint die Arbeitszahl in der Hydraulikstation gut zu passen.