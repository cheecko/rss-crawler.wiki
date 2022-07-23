# Datentransformation
Für die Transformation der Daten wurde uns die Umsetzung freigestellt. Eine Empfehlung war die Textkettenfunktion in Excel, die wir auch zu Anfang in betracht gezogen haben. Die Daten konnten idealerweise aus den RSS-Feed ausgelesen werden. Dieser liegt im XML Format vor, welches von Maschinen und Menschen sehr gut lesbar ist und für den Austausch strukturierter Daten genutzt wird. Daher haben wir uns entschieden, ein Skript zu schreiben, welches automatisiert alle benötigten Daten ausliest und im Nachhinein als ttl-Datei ausgibt.
 
Das Skript besteht grundlegend aus zwei Funktionen:

### Das Einlesen von Daten aus einem bestimmten RSS-Feed

Das Skript verwendet eine rss-parser Biliothek (https://www.npmjs.com/package/rss-parser) zur Umwandlung von RSS-XML-Feeds in JavaScript-Objekte (JSON). Im Anschluss werden die Daten gefiltert und in einer neuen JSON Datei (podcast.json) gespeichert.
  
### Automatisches erstellen einer Turtle-Datei

Aus den zuvor gefilterten Daten wurde eine Turtle-Datei erstellt.

Informationen, die nicht aus dem RSS-Feed auslesbar waren wie bspw. Struktur (Prefixes, Schemas wie Schema.org & RDFS) und Wikidata-Daten (Personen-, Organisationsdaten), wurden hartkodiert. 


# Serialisierung

Nachdem die Turtle-Datei erstellt wurde, musste diese in Iterationsschleifen angepasst werden. Folgende Unstimmigkeiten wurden im Nachgang angepasst:

- URI für Episode und Show der jeweiligen Podcasts

Hatte ein Podcast (PodcastSeries) bereits einen WikiData-Eintrag, wurde als URI die QID von WikiData genutzt. Lag dieser Fall nicht vor, wurde aus die URI aus dem Spotify-Link generiert, indem nach /show/ abgeschnitten wurde.

```
Beispiel:
"spotifyUrl": "https://open.spotify.com/show/5ZW8phuJoLC1go6GoHhY2x",
URI: s_5ZW8phuJoLC1go6GoHhY2x
```

Die Episoden (PodcastEpisode) hatten keine eigenen WikiData-Einträge. Daher wurde nach dem gleichen Schema wie zuvor eine URI für jede Episode händisch generiert.
Allerdings wurde aufgrund der Länge des Links erst nach dem "=" abgeschnitten und für die URI genutzt.

```
Beispiel:
"spotifyUrl": "https://open.spotify.com/episode/10LD1wyUKjhtVy29XKgWe3?si=8ae5a4d2308f445f",
URI: e_8ae5a4d2308f445f
```


- HTML-Tags aus der Podcastbeschreibung entfernt

Einige Beschreibungen in den RSS-Feeds enthielten HTML-Tags, die zuerst in die Turtle-Datei mit überführt wurden. Das wurde mittels einer Anpassung im Code bereinigt. Die HTML-Tags werden nicht länger übernommen.

- Personen und Organisationen angepasst 

Für die Vergabe der URIs an Personen und Organisationen wurden proprietäre Präfixes angelegt, da nicht alle über WikiData oder DBpedia abgedeckt wurden:

```
@prefix pers:         <https://bmake.th-brandenburg.de/pers/> .
@prefix orga:         <https://bmake.th-brandenburg.de/orga/> .
```

Ähnlich zu den Podcasts wurde geprüft, ob die Person einen WikiData-Eintrag hat. Falls das zutraf, wurde die entsprechende QID händisch nachgepflegt.

In allen anderen Fällen wurde eine eigene URI vergeben. 

```
URI: pers:VornameNachname
```

- Pflege der Episodennummer

Ursprünglich war angedacht die Episodennummer aus dem RSS-Feed zu lesen. Dies war allerdings nicht möglich, da die Episodennummer in manchen Fällen zu Beginn des Episodentitels oder nicht aufgeführt waren. 
Dazu war die Benennung nicht konsistent, manche Podcasts starteten mit #0 und andere mit #1.

Eine weitere Überlegung war, die Episodennummern aus Spotify händisch zu pflegen, allerdings sind diese ebenfalls nicht ablesbar und hätten manuell gezählt werden müssen. Aus diesem Grund wurde entschieden, die Episodennummer nicht zu integrieren und stattdessen mit dem Erscheinungsdatum zu arbeiten. 


Die Ergebnisse sind in der folgenden Turtle-Datei zu finden:
https://github.com/cheecko/rss-crawler/blob/master/podcast.ttl
