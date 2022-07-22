Konzept:
- schema durchsucht

Hier ist ein Konzept von unsere Podcast Spotify Klasse Hierarchie
https://github.com/cheecko/rss-crawler/blob/master/Podcast_Spotify_Class_Hierarchy.pdf

Quelldatenanalyse:

Daten die aus der Spotify API gezogen werden konnten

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


Steven seine Tabelle mit RSS Feed?