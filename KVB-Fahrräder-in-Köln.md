# KVB Fahrräder in Köln

## Status

In Entwicklung

## Überblick

Die Webapplikation KVB Fahrräder stellt eine mögliche Nutzung Kölns durch Fahrräder dar. Grundlage hierfür sind die Daten, die durch [KVB-Rad Köln](http://www.kvb-rad.de/de/koeln/) zur Verfügung gestellt werden in Kombination des Wissens der Open Streetmap Community.

Ziel ist es durch farbige Markierungen im Stil der google-Maps Verkehrslage die Nutzung der Verkehrswege durch Fahrräder in Köln als wahrscheinlich häufiger verwendet und wahrscheinlich weniger verwendet darzustellen.

Hierfür werden in regelmäßigen Abständen die [Standorte Fahrradverleih Koeln - KVB-Rad](http://www.offenedaten-koeln.de/dataset/standorte-fahrradverleih-koeln-kvb-rad) abgefragt und die Strecken zwischen den somit erfassten Punkten durch [Graphhopper](https://graphhopper.com/maps/) geroutet. Danach werden die so ermittelten Routen in ihre kürzestmöglichen Abschnitte unterteilt. Diese Abschnitte werden abgespeichert und können dann gezählt werden. Solche, die besonders häufig vorkommen, werden rot auf der Karte dargestellt, solche, die eher weniger häufig vorkommen, grün.

Dieses Projekt befindet sich in der Entwicklung. Ein guter Einstiegspunkt ist im Projekt https://github.com/codeforcologne/kvbrad.

## Screenshot

![KvbRadKöln](https://pbs.twimg.com/media/Chq3IKPUoAIUYe8.jpg)