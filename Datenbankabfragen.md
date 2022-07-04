Um die Suche zu verbessern, haben wir 3 Testfälle erarbeitet.

Für alle Abfragen folgende Prefixes:

```
prefix schema:       <https://schema.org/>
prefix rdf:          <[http://www.w3.org/1999/02/22-rdf-syntax-ns#](http://www.w3.org/1999/02/22-rdf-syntax-ns)> 
prefix rdfs:         <[http://www.w3.org/2000/01/rdf-schema#](http://www.w3.org/2000/01/rdf-schema)> 
prefix wd:           <http://www.wikidata.org/entity/>  
prefix owl:          <[http://www.w3.org/2002/07/owl#](http://www.w3.org/2002/07/owl)>  
prefix xsd:          <[http://www.w3.org/2001/XMLSchema#](http://www.w3.org/2001/XMLSchema)> 
prefix spotify:      <https://bmake.th-brandenburg.de/spotify/> 
prefix pers:         <https://bmake.th-brandenburg.de/pers/> 
prefix orga:         <https://bmake.th-brandenburg.de/orga/>
```


1. Podcast nach Genre geordnet


```
SELECT * WHERE { 
   ?podcast a schema:PodcastSeries ;  
> > > schema:name ?name ; 
> > > schema:genre ?genre . 
}  
ORDER BY ?genre
```