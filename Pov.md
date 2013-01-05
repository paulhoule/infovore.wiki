## BaseKB's point of view

One critical property of both Freebase and :BaseKB is the _unique name assumption_.  That is,  inside either knowledge base,  there is a unique primary key for every concept.

### Why the UNA?

Although the UNA cannot hold for the semantic web as a whole,  there are many practical benefits when UNA holds for a knowledge base,  particularly if you wish to do SPARQL queries.  In a nutshell,  the UNA gives the same benefits that the use of primary keys gives in SQL.  Suppose,  for instance,  we assert

```
:Alamaba a :UsState .
:Alaska a :UsState .
...
:Wyoming a :UsState .
```

Most people would expect to run a query like

```
SELECT COUNT(?state) as ?cnt {
   ?state a :UsState
}
```

With OWL inference,  however,  we could specify

```
:New_Hampshire owl:sameAs :The_Granite_State
```

and now the query returns 51!  Once we start using owl:sameAs,  we lose the ability to count things because current standards lack a vocabulary and a logic for keeping track of concepts,  names and the multiple facets that concepts can have.

In general this is quite a difficult problem,  as even the simplest chemical element :Hydrogen,  could stand for ten or so different entities.  People doing nuclear work would want to differentiate :Protium from :Deuterium,  while people handling large amounts of liquid hydrogen must differentiate between the ortho- and para- forms of diatomic hydrogen.  Different problems require different levels of descriptions,  and the extraction of unique concepts is hard.

### Grounding

:BaseKB takes a simple approach to these problems.  First,  it depends on Freebase to be an arbiter of which concepts exist.  Secondly,  :BaseKB is an island of data in which objects are referred to using unique mid identifiers.  :BaseKB maintains a database of alternative names for concepts;  whenever queries or data are brought into :BaseKB's world,  whatever identifiers people use are transformed into the unique identifiers used internally.  Applied to data,  this process is known as [smushing](http://patterns.dataincubator.org/book/smushing.html) although I think "grounding" is more dignified.