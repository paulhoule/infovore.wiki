#Overview

All subjects and predicates in :BaseKB have identifiers derived from Freebase mids. 

These mid identifiers are precise but they are opaque, so a simple SPARQL query like 

```sparql
select ?date {
   graph public:baseKB {
      basekb:m.09c7w0 basekb:m.035qyst ?date . 
   }
} 
```

is difficult to write and understand. basekb-tools resolve names in a manner similiar to graphd, the proprietary database used by Freebase. With basekb-tools, you can write queries in GroundedSparql, which looks like 

```sparql
select ?date {
   graph public:baseKB {
      basekb:en.united_states basekb:location.dated_location.date_founded ?date . 
   }
}
```

GroundedSparql is standard SPARQL 1.1 with two transformations: (i) identifiers in the basekb: namespace are rewritten for convenience and (ii) a set of default prefix declarations is added to all queries. 

basekb-tools also contains a test suite that tests for the correct operation of :BaseKB in conjunction with basekb-tools 

#About Grounded SPARQL

Grounded SPARQL is a transformation that transforms a standard SPARQL 1.1 query into a standard SPARQL 1.1 query, rewriting names and adding prefix declarations. 

basekb-tools uses the SPARQL parser in Jena to perform rewriting, so basekb-tools will not accept proprietary variations in SPARQL syntax. This might surprise you if you use OpenLink Virtuoso, which accepts nonstandard syntax in many situations. 

#Name rewriting

Grounded SPARQL implements similary resolution behavior as graphd, the proprietary database that powers Freebase. 

Freebase names are composed of a number of tokens, like `/book/magazine` we convert these to RDF by replacing slashes with periods, unescaping Unicode characters, and adding a prefix 
```
<http://rdf.basekb.com/ns/book.magazine>
```

To resolve a name like this to the mid identifier, we need to follow a chain that starts at the root namespace, `basekb:m.01`. Resolving a name is a matter of following links on a directed acyclic graph: 

The object `basekb:m.02k9ydn` is a `basekb:type.type` which is known as `basekb:publishing.magazine`,
`basekb:book.magazine`, and `basekb:periodicals.magazine`.

The other three objects in the graph above are `basekb:type.namespace` objects. To resolve any of the names, we start at the root node and follow arcs labeled with name segments ('publishing', 'book', 'magazine', etc.) 

:BaseKB uses namespaces as predicates that mean 
    "?subject has name ?object in the ?predicate namespace"

The graph above is expressed as follows in RDF 

```
basekb:m.01xryvc basekb:m.01 "publishing","book" .
basekb:m.09rkx5w basekb:m.01 "periodicals" .
basekb:m.02k9ydn
   basekb:m.01xryvc "magazine" ;
   basekb:m.09rkx5w "magazine" .
```

GroundedSparql implements this behavior, so any of the three names above will be rewritten with `basekb:m.02k9ydn`. 

#Redirection of obsolete mids

Freebase sometimes merges topics, and when that happens, graphd replaces the old mid for the topic with the new mid. basekb-tools also performs this behavior, following statements of the form 

```
?newIdentifier basekb:basekb.thing.replaces ?oldIdentifier .
```

The basekb:basekb.thing.replaces is the inverse property of fbase:dataworld.gardening_hint.replaced_by; reversing the direction of this process early in our processing chain helps us process Freebase data in a scalable streaming mode. 

#Default prefixes

For query writing convenience, basekb-tools appends the following prefixes to all queries 

```
prefix basekb: <http://rdf.basekb.com/ns/>
prefix public: <http://rdf.basekb.com/public/>
prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#>
```

This list of prefixes can be changed if you desire. 
