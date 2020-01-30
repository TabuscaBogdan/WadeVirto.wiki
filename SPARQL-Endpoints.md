# Sparql Endpoints used:
In this project we've mainly used the SPARQL endpoints offered to us by **DBtunes**, mainly the resources offered to us by the **musicbrainz site** as it offered us the most extensive rdf database available out there to query for songs and artists and what connections they might have. All this information is then filtered an combed to further enhance the experience that our users have and to enlarge their music horizon by offering them related artists and content to the one they've asked for.

## Example of a querys that extracts information about a genera/music aspect given:
### Extract tag links:
`$"SELECT DISTINCT ?item WHERE {{ ?item rdfs:label \"{genere}\" . ?item rdf:type <http://www.holygoat.co.uk/owl/redwood/0.1/tags/Tag>}}"`
### Extract tag information:
`$"SELECT DISTINCT ?property ?hasValue ?isValueOf " +
                $"WHERE {{ {{<{tagLink}> ?property ?hasValue }} UNION" +
                $"{{ ?isValueOf ?property <{tagLink}> }} }}" +
                $"ORDER BY (!BOUND(?hasValue)) ?property ?hasValue ?isValueOf LIMIT 200";`