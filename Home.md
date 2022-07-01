Semesterproject für Kurs Enterprise Knowledge Engineering an der Technische Hochschule Brandenburg

Die Skript hat 2 Funktionen:
- Zum Lesen die Daten von bestimmten RSS Feed
Die Skript verwendet rss-parser Biliothek (https://www.npmjs.com/package/rss-parser) zur Umwandlung von RSS-XML-Feeds in JavaScript-Objekte (JSON). Danach werden die Daten gefiltert und in neuen JSON Datei (podcast.json) gespeichert.
  
- Zum Erstellen automatisch ein Turtle Datei
Von diesen gefilterten Daten wird ein Turtle Datei erstellt.

Notiz:
In Code steht hardgescodede Daten, weil machen Daten nicht automatische durch die Skript erstellt werden. Nachdem die Turtle Datei erstellt hat, muss in Paar Stelle angepasst werden

Hier ist ein Konzept von unsere Podcast Spotify Klasse Hierarchie
https://github.com/cheecko/rss-crawler/blob/master/Podcast_Spotify_Class_Hierarchy.pdf

Hier ist die Turtle Datei
https://github.com/cheecko/rss-crawler/blob/master/podcast.ttl

