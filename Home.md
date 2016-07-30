[owlet](https://github.com/phenoscape/owlet) is a query expansion preprocessor for SPARQL. It parses embedded OWL class expressions and uses an OWL reasoner to replace them with `FILTER` statements containing the URIs of subclasses of the given class expression (or superclasses, equivalent classes, or instances):

```sparql
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX ao: <http://purl.obolibrary.org/obo/my-anatomy-ontology/>
PREFIX ow: <http://purl.org/phenoscape/owlet/syntax#>
SELECT DISTINCT ?gene
WHERE 
{
?gene ao:expressed_in ?structure .
?structure rdf:type ?structure_class .
# Triple pattern containing an OWL expression:
?structure_class rdfs:subClassOf "ao:muscle and (ao:part_of some ao:head)"^^ow:omn .
}
```

becomes:

```sparql
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX ao: <http://purl.obolibrary.org/obo/my-anatomy-ontology/>
PREFIX ow: <http://purl.org/phenoscape/owlet/syntax#>
SELECT DISTINCT ?gene
WHERE 
{
?gene ao:expressed_in ?structure .
?structure rdf:type ?structure_class .
# Filter constraining ?structure_class to the terms returned by the OWL query:
FILTER(?structure_class IN (ao:adductor_mandibulae, ao:constrictor_dorsalis, ...))
}
```

Some existing systems provide similar or related functionality:
* [Terp syntax for Pellet](http://weblog.clarkparsia.com/2010/04/01/pellet-21-introducing-terp/)
* [SPARQL-DL](http://www.w3.org/2001/sw/wiki/SPARQL-DL) (even more powerful in that DL expressions can contain variables)
* and probably others

However, unlike those systems, **owlet** can be used to combine any [OWL API](http://owlapi.sourceforge.net)-based reasoner with any SPARQL endpoint. Also, **owlet** SPARQL queries do not introduce any non-standard syntax and can be built programmatically with existing libraries such as [Jena](http://jena.apache.org).

**owlet** is written in [Scala](http://www.scala-lang.org) but can be used in any Java application.

### See also
* [owlet limitations](Limitations)
* [Further development](Further-development-of-owlet)

Build status: ![Build status](https://travis-ci.org/phenoscape/owlet.png)