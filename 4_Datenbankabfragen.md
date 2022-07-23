Die Turtle-Datei wurde auf den Fuseki-Server geladen, unter Spotify_new können die Abfragen genutzt werden.
Um die Durchsuchbarkeit unseres Knowledge-Graphen zu testen, haben wir 3 Testfälle erarbeitet.

Für alle Abfragen werden folgende Prefixes benötigt:

```
prefix sc:           <http://purl.org/science/owl/sciencecommons/> 
prefix schema:       <https://schema.org/> 
prefix rdf:          <http://www.w3.org/1999/02/22-rdf-syntax-ns#> 
prefix rdfs:         <http://www.w3.org/2000/01/rdf-schema#> 
prefix wd:           <http://www.wikidata.org/entity/>  
prefix owl:          <http://www.w3.org/2002/07/owl#>  
prefix xsd:          <http://www.w3.org/2001/XMLSchema#> 
prefix spotify:      <https://bmake.th-brandenburg.de/spotify/> 
prefix pers:         <https://bmake.th-brandenburg.de/pers/> 
prefix orga:         <https://bmake.th-brandenburg.de/orga/>
```


1. Zeige alle Podcast geordnet nach Genre.


```
SELECT * WHERE { 
   ?podcast a schema:PodcastSeries ;  
              schema:name ?name ; 
              schema:genre ?genre . 
}  
ORDER BY ?genre
```
![](https://github.com/cheecko/rss-crawler/blob/master/Genre.png)

2. Welche Podcastepisode ist die aktuellste?

```
SELECT ?serName ?epiName ?datum1  
WHERE {  
   ?uri a   schema:PodcastEpisode ;   
            schema:isPartOf ?isPartOf ;  
schema:name ?epiName ;    
            schema:datePublished ?datum1 .  
  filter not exists {  
  	?uri2 a schema:PodcastEpisode ;   
                schema:datePublished ?datum2 .  
  	filter (?datum2 > ?datum1)   
  }  
  ?isPartOf schema:name ?serName .   
}   
```
![](https://github.com/cheecko/rss-crawler/blob/master/AktuellsteFolge.png)

3. Welche Podcasts sind nicht "True Crime" & familienfreundlich

```
SELECT distinct ?name WHERE { 
   ?uri a schema:PodcastSeries ;  
          schema:name ?name ; 
          schema:genre ?genre ; 
          schema:isFamilyFriendly ?friendly . 
    FILTER(?genre !=  "True Crime" && ?friendly = "true"^^xsd:boolean)  
} 
```
![](https://github.com/cheecko/rss-crawler/blob/master/Familyfriendly.png)

Da pro Podcasts 2-3 Genres bzw. Kategorien gepflegt wurden, kommt es dazu, dass in dieser Abfrage Podcast, die True Crime sind (Mordlust und Mord auf Ex), dennoch aufgeführt werden, da sie noch weitere Kategorien haben wie z.B. "History". 
