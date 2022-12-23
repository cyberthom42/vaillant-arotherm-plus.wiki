Die Arbeitszahl kann selbst ermittelt werden oder auch z.B. in der Hydraulikstation abgelesen werden.

# Arbeitszahl Vaillant (Hydraulikstation)
Durch Datenanalyse konnten wir folgende Beobachtung machen und verifizieren:

**Die Arbeitszahl, welche durch die Hydraulikstation ausgegeben wird, passt gut zur Arbeitszahl, die mit externen Stromzählern ermittelt wurden sowie aus der physikalischen Wärmeabgabe (Durchfluss, Vorlauftemperatur und Rücklauftemperatur).**

Folgendes Diagramm zeigt wie die Arbeitszahl Heizen im Fall der Wärmepumpe von cyberthom42 sehr genau passt zur eigenen ermittelten Arbeitszahl. Durch Abzug von 13 Watt auf den real ermittelten Stromverbrauch ergibt sich so diese Kurve.

Dieser pauschale Abzug könnte einem festen Fehler im internen Zähler entsprechen. Oder einem Verbraucher, der nicht durch Vaillant gemessen wird. 13 Watt entspricht hier dem StandBy-Verbrauch.

![image](https://user-images.githubusercontent.com/3678079/209337176-20fb448f-2b19-4541-a566-7565d68fbec8.png)


# Eigene Ermittlung der AZ

Die aktuelle Heizleistung ergibt sich aus Durchfluss, Vorlauftemperatur und Rücklauftemperatur (sowie Dichte und Wärmekapazität von Wasser)

$Heizleistung = (T_{Vorlauf}-T_{Rücklauf}) * 1 \frac{kg}{l} * 1,16 \frac{Wh}{kg*K} * Durchfluss$

Mithilfe dieser Werte lässt sich (auch unabhängig von der Vaillant-internen Ermittlung) ein Heizertrag errechnen. Da bei Enteisungen der Rücklauf > Vorlauf ist, werden diese mit negativem Vorzeichen vom Heizertrag abgezogen.