People ask me all the time what the difference between :BaseKB Now and the Freebase RDF Dump is,  so I am writing this up.

## :BaseKB Now is smaller than the Freebase RDF Dump

There are several reasons for this,  but the largest is that,  in early processing,  :BaseKB Now removes a number of unnecessary and potentially dangerous facts.

The exact preprocessing rules can be found in the `acceptTheseTriples` and the `tripleRewritingFunction` in [this file](https://github.com/paulhoule/infovore/blob/master/bakemono/src/main/java/com/ontology2/bakemono/freebasePrefilter/FreebaseRDFMapper.java).

For instance,  Freebase expresses the `a` (`rdf:type`) predicate with three different properties.  Since the `a` predicate is the most common predicate in Freebase,  removing these unnecessary facts reduces the file size considerably.  No matter what kind of tools you use to process data,  removing unnecessary facts speeds your operations and reduces memory requirements.

## :BaseKB Now is divided into subsections

:BaseKB Now is subdivided in two ways:  first,  it it divided into a number of horizontal subdivisions,  and second,  each subdivision is divided into partitions,  currently 23.

### Major horizontal subdivisions

* **a** -- `rdfs:type` statements
* **description** -- fulltext descriptions with the `ns:common.topic.description` predicate
* **dotdot** -- Property paths materialized from Compound Value Type Relationships
* **key** -- fully spelled out Freebase keys expressed with `ns:type.object.key`
* **keyNS** -- freebase keys expressed using namespace identifiers in the `key` namespace
* **label** -- textual labels represented with `rdfs:label`
* **links** -- relationships,  not captured in other subdivisions,  for which the object is a URI
* **literals** -- relationships,  not captures in other subdivisions,  for whiich the object is a literal
* **name** -- textual labels represented with `ns:type.object.name`
* **notability** -- information about notable types
* **notableForPredicate** -- information about notable types encoded in a different way
* **text** -- textual descriptions encoded with `ns:common.document.text`

No matter how you process Freebase information,  you probably reduce your download and processing time because you'll only need to process a subset of the full information.  For instance,  the `key` and `keyNS` divisions contain two different views of the same information,  as do `name` and `key`.  The `dotdot` subdivision set lets you access information encoded in CVTs (such as geographic coordinates) with simple tools,  but would not be necessary if you were working with a triple store.  If you're interested in working with semantic information in a triple store,  you probably won't need `text` or `description`.

## Further partitioning

In the process of creating :BaseKB Now,  Hadoop partitions the subdivisions into a number of smaller files.  This enables parallel processing,  since each file is processed separately.  Currently,  all of the subdivisions are partitioned into 23 different files on a hash of the complete triple.  Effectively,  this means that triples are randomly distributed between the partitions.  The advantage of this organization is that triples are always evenly divided between the partitions (preventing bottleneckes) and that it is easy to detect and remove duplicate triples.

Although we won't change the number of partitions or the method of partitioning every week,  both of these may change in the future,  either to optimize the speed and cost processing or to produce a more useful product.  Further processing steps could be more efficient,  for instance,  if the files were partitioned on subject rather than the complete triple at the risk that the size of partitions could become unbalanced.

The nature of Hadoop means that the partition numbers are not stable from week to week,  because the partitions are numbered in the order that Hadoop creates them.  Hadoop tries to process the largest partitions first,  but the partition sizes could vary from week to week,  and the order in which these are processed are not determined.

By only downloading a single partition,  you can download a small data set which is random statistical sample of Freebase.