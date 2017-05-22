# Status

Entwicklung begonnen; Entwicklung ruht

# Idee

Der Kölner Klo Kompass soll das Auffinden der öffentlich zugänglichen Toiletten in Köln erleichtern. Dabei sollen Öffnungszeiten und saisonal verfügbare Toiletten Berücksichtigung finden.

Wenn im Browser der aktuelle Ort freigegeben wurde, soll es möglich sein, die nächste Toilette mit Weg und Zeit dorthin zu finden.

Außerdem kann mit Hilfe von Isochronen die Erreichbarkeit von öffentlichen Toiletten im Kölner Stadtgebiet analysiert werden.

# Entwicklung

Eine erste Entwicklung findet sich im Projekt [Toiletten In Köln](https://github.com/codeforcologne/toiletteninkoeln).

# Entwicklungs-Pfad

## Version 1

Zunächst werden die verfügbaren Informationen auf einer Karte dargestellt. Dabei werden alle Örtchen als Punkte auf einer Karte dargestellt. Die Karte kann von einem Smartphone aus aufgerufen werden und erlaubt es den aktuellen Ort zu bestimmen.

## Version 1.1

Die verfügbaren Informationen bzgl. der Öffnungszeiten werden, soweit vorhanden ausgewertet und mit unterschiedlichen eingefärbten Markern dargestellt. Die dafür notwendige Technologie kann von [Wo ist Markt in Köln](https://wo-ist-markt.de/#köln) übernommen werden. 

## Version 1.2

Es ist möglich nach vorhandenen Toiletten zu suchen.

# Version 2

Es ist möglich, zeitgesteuert saisonal zur Verfügung stehende Toiletten einzubinden. Wenn Informationen zu Öffnungszeiten vorliegen, werden diese wie in Version 1.1 berücksichtigt.

# Version 3

Die Toilettenstandorte werden zunächst in eine PostgreSQL/ PostGis Datenbank übernommen. Dadurch wird es möglich aufgrund des aktuellen Standpunktes nur die nächstgelegenen Örtchen zu ermitteln.

## Version 3.1

Aufgrund der Abfrage wird ein Fussgänger Routing vom Ausgangspunkt zu jedem weiteren Punkt durchgeführt. Dadurch kann die benötigte Zeit angezeigt werden. Es werden nur Örtchen berücksichtigt, die geöffnet haben.

# Version 4

Die Benutzung der App wird anonymisiert protokolliert. Dadurch soll ein Verzeichnis entstehen, an welcher Stelle und zu welcher Uhrzeit der größte Bedarf ist. Dies kann bei der Planung bzw. Verwaltung von öffentlichen Toiletten verwendet werden.

# Version 5

Es ist möglich, die Qualität der Toilette zu bewerten. 

# Screenshot

![Screenshot Toiletten In Köln](https://github.com/codeforcologne/toiletteninkoeln/raw/master/screenshot.png)