# New Extension Points

Jena does not provide a consistent interface that can be used to switch between a Jena Dataset/Model and a remote SPARQL endpoint. AnyQueryExecutionFactory is an interface that satisfies this need: 

```
public interface AnyQueryExecutionFactory {
        public QueryExecution create(Query q);
}
```

If we look at the QueryExecutionFactory from Jena, we find multiple create methods that take various arguments. AnyQueryExecutionFactory moves any additional arguments to the initialization of the object, providing a uniform interface to get QueryExecution given a query. 

If you wish to extend basekb-core to operate against a different database, you may wish to create a class that implements AnyQueryExecutionFactory to enable access. 

basekb-tools also introduces the AnyQueryFactory interface to represent a nonstatic QueryFactory that receives parameters upon initialization. Grounded SPARQL can be enabled or disabled by choosing a different AnyQueryFactory. 

# Query Rewriting

basekb-tools uses the SPARQL parsing mechanism from Jena to rewrite queries. This is accomplished by overriding the SPARQLParser11.createNode() method. If the Node turns out to be an IRI, this IRI is passed an IRIGrounder object which can apply a function to the IRI. 

It is possible to replace the JenaIRIGrounder with a class that rewrites IRIs differently; for instance, it would be possible to rewrite DBpedia resources or common predicates to :BaseKB terms here, or even configure basekb-tools to work with an entirely different database. 
