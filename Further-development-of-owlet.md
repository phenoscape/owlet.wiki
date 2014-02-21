Owlet is currently working well as a triplestore-agnostic means to use rich DL query semantics within regular SPARQL queries. It can combine any OWL API-based reasoner with any standard SPARQL endpoint. However there are a few ways it could be improved or extended.

* [More complete expression parsers](/phenoscape/owlet/issues/2)
* [More control over DL query mode](/phenoscape/owlet/issues/5) (direct vs. indirect subclasses and types)

### Alternative approaches
* SPARQL preprocessor API (current implementation)
  * Currently owlet provides an API which allows you to transform a SPARQL query containing an embedded OWL expression into another SPARQL query with an embedded FILTER statement. Your application provides the reasoner and chooses what to do with the processed query. This approach seems to preclude the possibility of [variables within the OWL expression](Limitations) and thus prevents queries of the OWL model itself.