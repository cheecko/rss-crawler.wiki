# Konzeptualisierung
Der erste Schritt war es, die passenden Vokabulare für unser Wissensnetz zu eruieren. Dazu wurde schema.org durchsucht und erstmal eine willkürliche Sammlung von Vokabularen angelegt.
Das Wissensnetz wurde aufgebaut und in Iterationsschleifen immer weiter verfeinert. Das letzte und aktuellste Konzept finden Sie unter folgendem Link: https://github.com/cheecko/rss-crawler/blob/master/Podcast_Spotify_Class_Hierarchy.pdf .

Dieses Wissensnetz wurde ebenfalls serialisiert: https://github.com/cheecko/rss-crawler/blob/master/spotify_hierachy.ttl

1. Vokabulare

Für die Modellierung der Klassenhierarchie wurden die Vokabulare Schema.org, rdf und owl verwendet. Für proprietäre Klassen und Relationen wurde die Domäne bmake.de/spotify angelegt.

2. Klassen
 
- Creative Work
  - PodcastEpisode
  - PodcastSeries
- Person
- Organization

Alle verwendeten Klassen stammen von Schema.org.

3. Relationen

Die Relationen wurden vollständig mit Schema.org abgedeckt. Einige Relationen werden im Folgenden kurz näher beschrieben.

Klassenbezogene Relationen: 
- maintainer: stellen Podcasts und/oder RSS-Feeds bereit und/oder veröffentlichen diese (Organization)
- creator: erstellen Podcasts (Organization/Person)
- contributor: sind Teil eines Podcasts wie z.B. Gäste oder Sprecher (Person)

Datentypbezogene Relationen: 
- isFamilyFriendly: genutzt, um abzubilden, ob ein Podcast eine Altersbeschränkung hat oder nicht


# Quelldatenanalyse
### Spotify API
Zu Beginn wurden die Daten aus der Spotify API verwendet, unsere Einschätzung zur Verwendbarkeit der Daten und der Nutzen in der Suche haben wir in folgender Tabelle festgehalten.

| Daten | Zuverlässigkeit / stabil | Unzuverlässig | Nutzerabhängige Daten | Suche |
| -------- | -------- | -------- | -------- | -------- |
| Genre |    |   | x | Die Einordnung der Genre-Daten stellen sich als herausfordernd dar. Für die Suche können sie wichtig sein, da bspw. ein Nutzer eher nach einer Thematik als Titel oder Hostnamen sucht. Bei der Einbindung des Podcasts kann der Hochladende selbst entscheiden, in welche Hauptkategorie der Podcast einzuordnen ist. Dazu ist die Auswahl von weiteren drei Unterkategorien möglich. Spotify gibt die Kategorien zwar fest vor, jedoch bringt die Nutzerabhängigkeit eine Unsicherheit mit sich, ob die Kategorie richtig eingeordnet ist für ein präzises Suchergebnis. Die Unsicherheit wird durch das Prüfen durch Spotify im Anschluss allerdings negiert. Aus diesem Grund stellt das Genre (die Hauptkategorie) für die Suche relevante Daten dar. |
| Host:name   | x |  |  |  |
| Titel | x |  |  |  |
| Language   | x |  |  |  |
| Dauer | x |  |  |  |
| Beschreibung |  |  | x |  |
| PublishingDate | x |  |  |  |
| thumbnail | x |  |  |  |
| episodenumber |  | x |  |  |
| userplans |  |  | x | Der Premium-Plan „Familie“ ist sehr interessant, da dieser Plan automatisch explizite Inhalte sperrt und gleichzeitig eine separate App für Kinder „Spotify Kids“ zur Verfügung stellt. |
| explizit | ? |  |  | Podcasts können als explizit bzw. nicht-explizit angegeben werden, demnach hat der genutzte Userplan einen Einfluss auf das Suchergebnis. In der Datenabfrage liefert Spotify das Schlüssel-Wert-Paar: explicit: true/false. Schema.org stellt eine Relation isFamilyFriendly (https://schema.org/isFamilyFriendly) zur Verfügung mit dem Datentypen Boolean. Diese Relation deckte somit die Frage ab, ob der Podcast als explizit bzw. nicht explizit eingeordnet ist. |
| markets | x |  |  | Spotify gibt in der Datenabfrage eine Liste an Ländern aus, in den ein Podcast verfügbar ist. Das kann ebenfalls die Suchergebnisse beeinflussen. |
| Host:alternateName | x |  |  |  |

### RSS-Feed
Im Verlauf hat sich herausgestellt, das alle Streaminganbieter auf den RSS-Feed der einzelnen Podcastanbieter zugreifen. Da diese Daten vollständig und von der Ursprungsquelle gepflegt werden, wurde diese Quelle als vertrauenswürdig und zuverlässig eingestuft. Ab diesem Punkt wurden die Daten aus dem RSS-Feed genutzt.
 
