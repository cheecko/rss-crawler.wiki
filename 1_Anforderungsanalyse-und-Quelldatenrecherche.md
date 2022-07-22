# Anforderung
Um eine treffsichere Suche zu gestalten, wurde gesammelt, nach welchen Punkten als Nutzer gesucht wird.
Dabei stellte sich heraus, dass die Kategorien für die Suche eine große Rolle spielt. Kategorien oder Genres bieten den einfachsten Einstieg, um nach Podcasts zu suchen, die möglicherweise zum eigenen Interesse passen.

Umschreiben: Verfolgt man einen bestimmten Creator oder Person, wird diese auch ein Suchkriterium sein (Suche nach dem Host).
Vorschlag: Verbunden mit den ersten 2 Kriterien, verfolgen Hörer andere Podcasts eines bestimmten Creators oder Person. Daher wurde das auch als Suchkriterium festgelegt.

# Quelldatenrecherche

### 1. Spotify API
Ausgangspunkt der Quelldatenrecherche war die öffentlich zugängliche [Spotify API](https://developer.spotify.com/documentation/web-api/reference/#/). Hierüber konnten die Daten u.A. zu Titel, Hosts und Dauer von Shows als auch Episoden abgerufen werden. Daher bot die API zu Beginn die Grundlagen für die Quelldaten.

### 2. Podcasts Dataset
Eine weitere Möglichkeiten für den Bezug von Daten bot folgendes Dataset mit über 100.000 Podcastepisoden: https://podcastsdataset.byspotify.com 
Das Datenset wurde angefragt, da es neben Audiodaten auch Themen- sowie Strukturdaten enthält. Eine Antwort auf die Anfrage kam leider erst nach Ende des Projektes.

### 3. Spotify
Als weiterer Anhaltspunkt wurde getestet, wie die Veröffentlichung eines Podcasts ins Spotify abläuft. Daraus ergab sich, dass Podcasts mittels eines RSS-Feeds bei Spotify veröffentlicht werden. Der Nutzer vergibt im Anschluss Informationen zum Podcast wie etwa Kategorien des Podcasts. Es können bis zu drei Kategorien gewählt werden, wobei der Podcast nicht sofort veröffentlicht wird. Laut Spotify werden die eingegeben Daten zuerst von einem Team geprüft, bevor eine Freischaltung erfolgt.

Daraus ergab sich allerdings auch die Erkenntnis: Spotify zieht die Informationen zum Podcast direkt aus dem RSS-Feed.

### 4. RSS-Feed
```
"RSS is a Web content syndication format. 
Its name is an acronym for Really Simple Syndication. RSS is a dialect of XML. 
All RSS files must conform to the XML 1.0 [specification](http://www.w3.org/TR/REC-xml), 
as published on the World Wide Web Consortium (W3C) website." 
Quelle: https://www.rssboard.org/rss-specification, Stand 22.07.2022, 15:12
```

Ein Großteil der Podcasts wird durch externe Anbieter gehostet wie z.B. [Podigee](https://www.podigee.com/de/blog/was-ist-ein-podcast/) und dadurch ein RSS-Feed erstellt, der in anderen Anwendungen wie Spotify eingebunden werden kann. Diese sind öffentlich abrufbar. Anders verhält es sich mit Podcasts, die Spotify-exklusiv sind. Hier ist der RSS-Feed nicht öffentlich zugänglich.

### 5. Vokabulare
Es wurde ebenfalls nach mögliche Vokabularen gesucht, die für das Faktennetz und die folgende Serialisierung genutzt werden können. 
Dafür wurden [schema.org](https://schema.org) sowie [Wikidata](https://www.wikidata.org/wiki/Wikidata:Main_Page) genutzt.

