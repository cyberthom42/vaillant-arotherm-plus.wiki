Die Installation des Kodierwiderstands für die Kühlung ist in folgendem Video zu sehen:

https://www.heizungsdiscount24.de/zubehoer/vaillant-kodierwiderstand-zum-aktivieren-der-kuehlfunktion.html

https://www.youtube.com/watch?v=M4-LeFwrDzw

## Automatsch kühlen:
Quelle: [Vailant: Kühlung aktivieren #756](https://github.com/john30/ebusd/discussions/756#discussioncomment-9830218)
Automatisch kühlen wird gestartet, wenn

*     durchschn. Außentemperatur muss > "AT Kühlen starten" sein
*     IST Außentemperatur muss > "AT Kühlen starten" sein

dann startet die WP mit dem Kühlen.
Fällt die IST-Außentemperatur unter "AT Kühlen beenden", wird die Kühlung beendet. Startet aber wieder, sobald die oben genannten 2 Parameter wieder erfüllt sind.

Beispielwerte: 23°C und 17°C