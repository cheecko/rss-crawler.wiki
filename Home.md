Semesterproject für Kurs Enterprise Knowledge Engineering an der Technische Hochschule Brandenburg

Die Skript hat 2 Funktionen:
- Zum Lesen die Daten von bestimmten RSS Feed
Die Skript verwendet rss-parser Biliothek (https://www.npmjs.com/package/rss-parser) zur Umwandlung von RSS-XML-Feeds in JavaScript-Objekte (JSON). Danach werden die Daten gefiltert und in neuen JSON Datei (podcast.json) gespeichert.
  
- Zum Erstellen automatisch ein Turtle Datei
Von diesen gefilterten Daten wird ein Turtle Datei erstellt.

Hier ist ein Konzept von unsere Podcast Spotify Klasse Hierarchie
https://github.com/cheecko/rss-crawler/blob/master/Podcast_Spotify_Class_Hierarchy.pdf

