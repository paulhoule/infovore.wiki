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

#Running Grounded SPARQL queries against a triple store

In this mode of operation you can write queries against an abstraction of a triple store that automatically rewrites identifiers.

Here is a sample from the [JenaGroundedSparqlTest](https://github.com/paulhoule/infovore/blob/master/basekb-tests/src/test/java/com/ontology2/basekb/tests/JenaGroundedSparqlTest.java) class file

```
private AnyQueryExecutionFactory sparql;
private AnyQueryFactory queryFactory;
	
@Before
public void setUp() {
	RawConfiguration jConfig=DefaultSpringConfiguration.getInstance().getRawConfiguration();
	sparql=jConfig.getSparql();
        queryFactory=DefaultSpringConfiguration.getInstance().getGroundedQueryFactory();
}

@Test
public void testAirports() {
	Query q=queryFactory.create( 
			"select ?code ?name ?item {\r\n" + 
			"   graph graph:baseKB {\r\n" + 
			"      ?item a basekb:aviation.airport .\r\n" + 
			"      ?item rdfs:label ?name .\r\n" + 
			"      ?item public:gravity ?gravity .\r\n" + 
			"      ?item basekb:authority.iata ?code . \r\n" + 
			"      filter(lang(?name)='en')\r\n" + 
			"    }\r\n" + 
			"} order by desc(?gravity) limit 25");
	
	QueryExecution qe=sparql.create(q);
	ResultSet results=qe.execSelect();
	assertTrue(results.hasNext());
	
	String field="code";
	Set<String> codes=Sets.newHashSet();
	while(results.hasNext()) {
		QuerySolution row=results.next();
		String value=row.get(field).toString();
		codes.add(value);
	}
	
	assertEquals(25,codes.size());
	assertTrue(codes.contains("LAX"));
	assertTrue(codes.contains("JFK"));
	assertTrue(codes.contains("LHR"));
}
```

In this case we're getting configuration from the Spring configuration files packaged in basekb-core although this configuration can be specified elsewhere.  (see [Configuring Tools](wiki/Configure tools).

A key concept is the pair of interfaces ```AnyQueryExecutionFactory``` and ```AnyQueryFactory``` which exist because Jena does not provide a single interface which can transparently encapsulate both a SPARQL protocol endpoint and an in-memory model.

#Rewriting queries

It is also possible to rewrite queries explicitly,  converting a Grounded Sparql query into a query which can be run against any ordinary endpoint.  Some examples of this can be found in the ```proAssembler``` app,  particularly in the class [AddLabels](https://github.com/paulhoule/infovore/blob/master/hydroxide/src/main/java/com/ontology2/hydroxide/assembler/AddLabels.java).

