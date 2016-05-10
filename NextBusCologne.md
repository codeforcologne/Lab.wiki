# Status

Idee

# Übersicht

Die Webapplikation NextBus stellt die nächsten Bustationen und die aktuell abfahrenden Busse dar. Dafür werden zunächst alle Bus-Haltestellen auf einer Karte angezeigt. Wenn weit genug hineingezoomt, wird an jeder sichtbaren Haltestelle die nächsten Abfahrtszeiten angezeigt. Auf diese Weise kann auf einen Blick ermittelt werden, ob es sich z.B. noch lohnt einen Spaziergang zur übernächsten Busstation zu machen, oder ob es besser ist auf den Bus zu warten.

Zur Ermittlung der Wartezeiten werden die Informationen, die über http://www.kvb-koeln.de/generator/index.html gefunden werden können verarbeitet.

Die Version 2 zeigt den Verlauf der Buslinien auf der Karte an. Damit die Linien nicht übereinander liegen, wird das Plugin [Leaflet.PolylineOffset](https://github.com/bbecquet/Leaflet.PolylineOffset) verwendet.

Version 3 ermöglicht es darüber hinaus, ausgehend vom aktuellen Standpunkt eine Fussgänger Navigation zu den nächsten Busstationen durchzuführen. Damit wird die Abschätzung für die benötigte Zeit und Strecke vereinfacht. Hierfür wird die Software https://graphhopper.com/index_de.html verwendet.

# Links

Interessante Kombination aus Leihfarrad und ÖPNV:
[Bikesharing und Veloverleihsysteme](http://www.energieschweiz.ch/bikesharing)

# Entwurf

![NextBusCologne](https://raw.githubusercontent.com/codeforcologne/FAQ/master/NextBusCologne-Idee.jpg)

# Alternative Namen

Der Name NextBusCologne ist zunächst nur Arbeitstitel. Es kann gerne ein anderer Name gefunden werden. Alternativen:

- Next Bus Stop Cologne
- ...

# Entwicklungspfad

## Version 1

Zunächst wird die Web-Oberfläche eingerichtet. Hier sollen zunächst alle Haltestellen eingeblendet werden. Die Haltestellen werden mit einem gesonderten Service (NextBusHaltestelle) ausgeliefert. Die erste Version wandelt eine csv-Datei in ein passendes geoJson um. Auf der Oberfläche werden immer alle Stationen angezeigt. Ab Zoom-Level 16 werden die Stationen geclustert. Mit Klick auf einen Punkt, wird der Name der Station angezeigt. 

Es gibt eine Möglichkeit per Klick den Standort zu bestimmen. Es existiert aber auch eine Suche, die die Haltestellen nach Eingabe einer Zeichenkette auffindbar machen.

### Version 1.1

Weiterhin werden immer alle Haltestellen dargestellt. Mit Klick auf eine Haltestelle werden die nächsten Abfahrtszeiten angezeigt. Hierfür wird ein neuer Service erstellt: Er vermittelt die Abfahrtsinformation mit Hilfe von [KVB](http://www.kvb-koeln.de/generator/index.html) und wandelt sie in eine json-Struktur, die auf der Webseite anzeigt werden kann.

### Version 1.2 

Es werden nur noch die Haltestelle angezeigt, die im Bereich des Betrachters liegen. Hierfür müssen alle Haltestellen in einer PostgreSQL/ PostGis abgespeichert werden. Die Abfrage erfolgt nun mit einem Zentrumswert, der sich aus der Webanwendung ergibt. Es werden auf der Datenbank die nächsten Haltestellen ermittelt. Sie werden als geoJson ausgeliefert. Die Anzeige zoomt nun automatisch so, dass die nächsten Haltestellen in jedem Fall eingeblendet werden. Mit Klick auf einen Haltestelle werden wieder die Abfahrtsinformatinen dargestellt.

### Version 1.4

Zum Punkt wird die Adresse hinzugefügt. Dies gilt sowohl für den aktuellen Standpunkt, als auch für die POI. Es wird ein Link zur Verfügung gestellt, der auf einem Smartphone zur installierten Karten/ Routing - App weiterleitet.

## Version 2

Es muss ein Service eingerichtet werden, der die Buslinien anzeigt. Dabei wird jede Buslinie in einer eigenen Farbe angezeigt. Die Buslinien verlaufen stets entlang der Fahrtwege. Es werden immer alle Buslinien angezeigt. 

### Version 2.1

Es werden nur noch die Buslinien angezeigt, die auch konkret sichbar sind.

## Version 3

Es werden weiterhin die nächsten Busstationen angezeigt. Mit der Anzeige der nächsten Busstationen wird ein Fussgänger Routing vom aktuellen Standpunkt aus durchgeführt. Die dabei ermittelten Wegezeiten, werden mit den nächsten Abfahrtszeitpunkten abgeglichen. Dadurch kann angezeigt werden, ob eine Bushaltestelle erreicht werden, z.B. bevor der gewünschte Bus abgefahren ist. 