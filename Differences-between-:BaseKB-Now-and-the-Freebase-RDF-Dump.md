People ask me all the time what the difference between :BaseKB Now and the Freebase RDF Dump is,  so I am writing this up.

## :BaseKB Now is smaller than the Freebase RDF Dump

There are several reasons for this,  but the largest is that,  in early processing,  :BaseKB Now removes a number of unnecessary and potentially dangerous facts.

The exact preprocessing rules can be found in the `acceptTheseTriples` and the `tripleRewritingFunction` in [this file](https://github.com/paulhoule/infovore/blob/master/bakemono/src/main/java/com/ontology2/bakemono/freebasePrefilter/FreebaseRDFMapper.java).

For instance,  Freebase expresses the `a` (`rdf:type`) predicate with three different properties.  Since the `a` predicate is the most common predicate in Freebase,  removing these unnecessary facts reduces the file size considerably.  No matter what kind of tools you use to process data,  removing unnecessary facts speeds your operations and reduces memory requirements.

## :BaseKB Now is valid RDF

Freebase,  like most other large-scale RDF data sets,  contains ill-formed triples.

Although fewer than 0.5% of triples are directly affected,  many RDF tools fail to process RDF files with invalid triples correctly because there is no standard for error recovery in most RDF parsers.  Most people who have tried to load Freebase into triple stores have discovered the need for a preprocessing stage that removes ill-formed triples.

:BaseKB Now goes through a rigorous validation process that separates ill-formed and well-formed triples so you don't need to waste developer time,  computer time,  or calendar time cleaning broken triples from Freebase.


## :BaseKB Now is divided into small files

:BaseKB Now is subdivided in two ways:  first,  it it divided into a number of horizontal subdivisions,  and second,  each subdivision is divided into partitions,  currently 23.

Our experience is that internet downloads are unreliable for files much larger than 4 Gigabytes;  users frequently report [data corruption when downloading the Freebase dump](https://groups.google.com/forum/#!topic/freebase-discuss/q5Wy1OgCJtU).   [Good tools](http://axel.alioth.debian.org/) and a fast pipe help,  but :BaseKB downloads are highly reliable.  You may be able to speed up downloads greatly if a subset of files contains the information you need.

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

By only downloading a single partition,  you can download a small data set which is a random statistical sample of Freebase.  For some sorts of testing and research,  this can be as good as the real thing.

# :BaseKB Now is packaged for parallel processing

:BaseKB Now is packaged in Amazon S3;  if you're working with Amazon's Elastic Map Reduce,  Hadoop can read data directly out of S3 with practically unlimited throughput.

It is common to do a reduction step that groups together all predicates that share a common subject.  :BaseKB Now removes a handful of "violent" predicates which bulk up a few subjects with tens of millions of meaningless or low-value predicates.  This reduces peak memory consumption and is another reason why :BaseKB Now "Just Works".

# :BaseKB Now rewrites identifiers

It was a difficult decision,  but we finally decided to rewrite URIs like

```
http://rdf.freebase.com/X
```

to

```
http://rdf.basekb.com/X
```

The reason for this is to make it possible to us to offer a dereferencing endpoint from which you could do a GET request.  This endpoint does not yet exist,  but we've discovered a very simple strategy that will let us offer a high-performance endpoint at low cost.

Previous versions of :BaseKB such as :BaseKB Lite and :BaseKB Pro did a more complex rewriting of identifiers,  but this is no longer the case.

# :BaseKB Now is produced by Open Source Software

The primary virtue of this is that the process that creates :BaseKB Now is completely transparent.  We make strong claims for :BaseKB,  but because we retain raw data and publish the source code,  you can check these claims for yourself.  If you've got problems with :BaseKB as it is,  you can modify the Infovore software to produce exactly the product you need.

A second advantage is that the Infovore software can be used to process :BaseKB data.  Infovore is scalable enough to catch what it can pitch,  so it gives you a head start for the use of :BaseKB data.

# We use :BaseKB Now

Freebase has the `graphd` database and,  as part of Google,  they have access to tools such as BigTable to access Freebase data.  The Freebase RDF dump is not the primary priority at Freebase,  whereas :BaseKB Now is the foundation of most projects at Ontology2.  This means that problems that affect our projects are fixed quickly.

# :BaseKB Now is supported

Publishing correct and valid RDF data is a serious commitment on our part.  Problems in :BaseKB,  once reported,  can often be fixed in a week.  Advice and help from the community is always available on our [mailing list](https://groups.google.com/forum/#!forum/infovore-basekb).  Commercial support for the use of :BaseKB and Infovore software and the production of commercial software is also available.  [(Contact us!)](mailto:ontology2@gmail.com)  