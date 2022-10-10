## What is Wikidata?
Wikidata is a free, open data source that everyone can use and edit even machine can too. 

Wikidata Query Service can be used to send queries and have the result data.

Wikidata is multilingual knowledge graph hosted by the [Wikimedia Foundation](https://en.wikipedia.org/wiki/Wikimedia_Foundation). 
Knowledge graph is a knowledge base and it uses a graph-structured data model or topology to integrate data. We can understand the data model like objects and links to each others.

Thera are lots of sample queries, projects and showcases in [wikidata example pages](https://www.wikidata.org/wiki/Wikidata:SPARQL_query_service/queries/examples).

I tried few of that examples. One of my favorite is [Mountains over 8000 meters](https://query.wikidata.org/#%23Last%20updated%202021-04-25%0A%23defaultView%3AMap%0ASELECT%20%3Fitem%20%3FitemLabel%20%3FitemDescription%20%3Fcoord%20%3Felevation%0AWHERE%0A%7B%0A%20%20%3Fitem%20wdt%3AP31%20wd%3AQ8502%20.%0A%20%20%3Fitem%20p%3AP2044%20%5B%20a%20wikibase%3ABestRank%3B%20psn%3AP2044%2Fwikibase%3AquantityAmount%20%3Felevation%20%5D%0A%20%20FILTER%28%3Felevation%20%3E%3D%208000%20%29%0A%20%20%3Fitem%20wdt%3AP625%20%3Fcoord.%0A%20%20SERVICE%20wikibase%3Alabel%20%7B%20bd%3AserviceParam%20wikibase%3Alanguage%20%22%5BAUTO_LANGUAGE%5D%2Cen%22%20%7D%0A%7D) elevation example. Which is:

```python
SELECT ?item ?itemLabel ?itemDescription ?coord ?elevation
WHERE
{
  ?item wdt:P31 wd:Q8502 .
  ?item p:P2044 [ a wikibase:BestRank; psn:P2044/wikibase:quantityAmount ?elevation ]
  FILTER(?elevation >= 8000 )
  ?item wdt:P625 ?coord.
  SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],en" }
}
```
You can easily run it and see the visualized result on map.

Same useful links that I watched: 
* https://youtu.be/m_9_23jXPoE
* https://youtu.be/eVrAx3AmUvA (really long but great video)