I run the following query to get the Birthday types:

```
sparql
prefix ns: <http://rdf.basekb.com/ns/>
prefix public: <http://rdf.basekb.com/public/>

select ?s ?o {
  ?s ns:people.person.date_of_birth ?o .
  ?s rdf:label ?l .
  FILTER(datatype(?o)=xsd:dateTime)
} 
```

and get the following results

```
 http://www.w3.org/2001/XMLSchema#gYearMonth	  9915
 http://www.w3.org/2001/XMLSchema#dateTime        42
 http://www.w3.org/2001/XMLSchema#gYear	          346380
 http://www.w3.org/2001/XMLSchema#date	          924761
```

This is what I'd expected.  Now in the case of `gYear` or  or `gYearMonth` we don't have an actual birthdate,  but there is a small number of cases where we have `dateTime`.  It's a small enough number we could ignore and,  and probably will ignore it in early prototyping.  The following query gives some idea of how bad it is

```
sparql
prefix ns: <http://rdf.basekb.com/ns/>
prefix public: <http://rdf.basekb.com/public/>

select ?s ?l ?o {
  ?s ns:people.person.date_of_birth ?o .
  ?s rdfs:label ?l .
  FILTER(datatype(?o)=xsd:dateTime)
} 
```

and it is really not so bad unless we consider that `:Barack_Obama` is one of the affected people.  Perhaps half the time we have a midnight date,  which probably means the time of day is not known,  and the other half we have an actual date and time which would please astrologers if we also knew the time of birth.

Here is a query that gets people born on a particular day.

```
sparql
prefix ns: <http://rdf.basekb.com/ns/>

select ?s ?o str(?o) {
  ?s ns:people.person.date_of_birth ?o  .
  FILTER(datatype(?o)=xsd:date)
  FILTER(str(?o)="1972-04-24")
} 
```

Right now I have the problem that

```
sparql
prefix ns: <http://rdf.basekb.com/ns/>
prefix public: <http://rdf.basekb.com/public/>

select ?s ?o str(?o) {
  ?s ns:people.person.date_of_birth ?o  .
  FILTER(?o="1972-04-24"^^xsd:date)
} 
```

isn't working the way I think it should.  I'm not getting results.