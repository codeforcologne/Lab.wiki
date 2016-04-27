#NextBus

Die Webapplikation NextBus stellt die nächst vorhandenen Bustationen und die aktuell abfahrenden Busse dar. Dafür werden zunächst alle Bus-Haltestellen auf einer Karte angezeigt. Wenn weit genug hineingezoomt, wird an jeder sichtbaren Haltestelle die nächsten Abfahrtszeiten angezeigt. Auf diese Weise kann auf einen Blick ermittelt werden, ob es sich z.B. noch lohnt einen Spaziergang zur übernächsten Busstation zu machen, oder ob es besser ist auf den Bus zu warten.

Zur Ermittlung der Wartezeiten werden die Informationen, die über http://www.kvb-koeln.de/generator/index.html gefunden werden können verarbeitet.

Die Version 2 zeigt den Verlauf der Buslinien auf der Karte an. Damit die Linien nicht übereinander liegen, wird das Plugin [Leaflet.PolylineOffset](https://github.com/bbecquet/Leaflet.PolylineOffset) verwendet.

Version 3 ermöglicht es darüber hinaus, ausgehend vom aktuellen Standpunkt eine Fussgänger Navigation zu den nächsten Busstationen durchzuführen. Damit wird die Abschätzung für die benötigte Zeit und Strecke vereinfacht. Hierfür wird die Software https://graphhopper.com/index_de.html verwendet.