# Konzeptualisierung
Der erste Schritt war es, die passenden Vokabulare für unser Wissensnetz zu eruieren. Dazu wurde schema.org durchsucht und erstmal gesammelt.
Das Wissensnetz wurde aufgebaut und in Iterationsschleifen immer weiter verfeinert. Das letzte und aktuellste Konzept finden Sie unter folgendem Link: https://github.com/cheecko/rss-crawler/blob/master/Podcast_Spotify_Class_Hierarchy.pdf .

# Quelldatenanalyse

Zu Beginn wurden die Daten aus der Spotify API verwendet, unsere Einschätzung zur Verwendbarkeit der Daten haben wir in folgender Tabelle festgehalten.

| Daten | Zuverlässigkeit / stabil | Unzuverlässig | Nutzerabhängige Daten |
| -------- | -------- | -------- | -------- |
| Genre |    |   | x |
| Host:name   | x |  |  |
| Titel | x |  |  |
| Language   | x |  |  |
| Dauer | x |  |  |
| Beschreibung |  |  | x |
| PublishingDate | x |  |  |
| thumbnail | x |  |  |
| episodenumber |  | x |  |
| userplans |  |  | x |
| explizit | ? |  |  |
| markets | x |  |  |
| Host:alternateName | x |  |  |

Im Verlauf hat sich herausgestellt, das alle Streaminganbieter auf den RSS-Feed der einzelnen Podcastanbieter zugreifen. Da diese Daten vollständig und von der Ursprungsquelle gepflegt werden. Wurde diese Quelle als vertrauenswürdig und Zuverlässig eingestuft. Ab diesem Punkt wurden die DAten aus dem RSS-Feed genutzt.
 
