# Datentransformation
Für die Transformation der Daten wurde uns die Umsetzung freigestellt. Eine Empfehlung war die Textkettenfunktion in Excel, die wir auch zu Anfang in betracht gezogen haben. Die Daten konnten idealerweise aus den RSS-Feed ausgelesen werden. Dieser liegt im XML Format vor, welches von Maschinen und Menschen sehr gut lesbar ist und für den Austausch strukturierter Daten genutzt wird.
 
Das Skript besteht aus zwei Funktionen:

### Das Einlesen von Daten aus einem bestimmten RSS-Feed

Das Skript verwendet eine rss-parser Biliothek (https://www.npmjs.com/package/rss-parser) zur Umwandlung von RSS-XML-Feeds in JavaScript-Objekte (JSON). Im Anschluss werden die Daten gefiltert und in einer neuen JSON Datei (podcast.json) gespeichert.
  
### Automatisches erstellen einer Turtle-Datei

Aus den zuvor gefilterten Daten wurde eine Turtle-Datei erstellt.

Informationen, die nicht aus dem RSS-Feed auslesbar waren wie bspw. Struktur (Prefixes, Schemas wie Schema.org & RDFS) und Wikidata-Daten (Personen-, Organisationsdaten), wurden hartkodiert. Nach 


# Serialisierung

Nachdem die Turtle-Datei erstellt wurde, musste diese in Iterationsschleifen angepasst werden.
- URI für Episode und Show der jeweiligen Podcasts


```
Aufbauschema URI's:
s_fürShow
e_fürEpisode
Die URI's wurden aus den Spotify-Links zusammengesetzt.
```


- HTML-Tags aus der Podcastbeschreibung entfernt
- Personen und Organisationen angepasst 

Turtle-Datei:
https://github.com/cheecko/rss-crawler/blob/master/podcast.ttl
