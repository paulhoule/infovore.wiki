People ask me all the time what the difference between :BaseKB Now and the Freebase RDF Dump is,  so I am writing this up.

## :BaseKB Now is smaller than the Freebase RDF Dump

There are several reasons for this,  but the largest is that,  in early processing,  :BaseKB Now removes a number of unnecessary and potentially dangerous facts.

The exact preprocessing rules can be found in the `acceptTheseTriples` and the `tripleRewritingFunction` in [this file](https://github.com/paulhoule/infovore/blob/master/bakemono/src/main/java/com/ontology2/bakemono/freebasePrefilter/FreebaseRDFMapper.java).

For instance,  Freebase expresses the `a` (`rdf:type`) predicate with three different properties.  Since the `a` predicate is the most common predicate in Freebase,  removing these unnecessary facts reduces the file size considerably.  No matter what kind of tools you use to process data,  removing unnecessary facts speeds your operations and reduces memory requirements.

## :BaseKB Now is divided into subsections

:BaseKB Now is subdivided in two ways:  first,  it it divided into a number of horizontal subdivisions,  and second,  each subdivision is divided into partitions,  currently 23.

### Major horizontal subdivisions

* *a* -- `rdf:type` statements
