The PrimitiveTriple has been a part of Infovore since the very beginning.[https://github.com/paulhoule/infovore/tree/master/millipede/src/main/java/com/ontology2/millipede/primitiveTriples](view source code).

Because invalid triples are endemic in large RDF data sets,  there's a need for a data type that can represent both valid and invalid triples.

A primitive triple is simply three strings representing a subject, predicate, and object.  A N-Triples file can be parsed with a lightweight parser that would,  for instance,  convert

```
blah blah blah.
```

to `PrimitiveTriple("blah","blah","blah")`


