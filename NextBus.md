#NextBus

Die Webapplikation NextBus stellt die nächst vorhandenen Bustationen und die aktuell abfahrenden Busse dar. Dafür werden zunächst alle Bus-Haltestellen auf einer Karte angezeigt. Wenn weit genug hineingezoomt, wird an jeder sichtbaren Haltestelle die nächsten Abfahrtszeiten angezeigt. Auf diese Weise kann auf einen Blick ermittelt werden, ob es sich z.B. noch lohnt einen Spaziergang zur übernächsten Busstation zu machen, oder ob es besser ist auf den Bus zu warten.

Zur Ermittlung der Wartezeiten werden die Informationen, die über http://www.kvb-koeln.de/generator/index.html gefunden werden können verarbeitet.

In einer weiteren Ausbaustufe wird der Verlauf von Buslinien auf der Karte angezeigt. Version 3 ermöglicht es darüber hinaus, ausgehen vom aktuellen Standpunkt eine Fussgänger Navigation zu den nächsten Busstationen durchzuführen, die es erlaubt, die benötigte Strecke und Zeit besser abzuschätzen. Hierfür wird die Software https://graphhopper.com/index_de.html verwendet.