## Needed

* Freebase mid -> DBpedia mappings (roughly the reverse of the of the DBpedia -> Freebase mapping)
* starting with the "a" files,  smush subjects with the mapping
* then smush objects

The code exists for all but the first step.  Let's figure out how to do it.

## Creating a mapping

To map DBpedia types to :BaseKB,  we previously converted statements of the form

```
?freebaseMid :name.object.key "/wikipedia/en/?label" .
```

to statements of the form

```
<http://dbpedia.org/resource/?transformedLabel> owl:sameAs ?freebaseMid .
```

where ?transformedLabel has had the Freebase `$XXXX` encoding undone.  This will map multiple redirected DBPedia ids to a single :BaseKB topic.  Instead of that,  we'll use the "/wikipedia/en_title/?label" key,  which denotes a canonical URI in DBpedia.

I want to test out the hypothesis that these are unique,  so I'm going to see if the count of keys matches count of unique keys.  The query for keys is

```
prefix : <http://rdf.basekb.com/ns/>

select count(*) as ?cnt {
   ?s :type.object.key ?label .
   FILTER(REGEX(?label,"/wikipedia/en_title/"))
}
```

I got back `4410161` as an answer.  The query for distinct subjects is 

```
prefix : <http://rdf.basekb.com/ns/>

select count(*) as ?cnt {
  select distinct ?s {
    ?s :type.object.key ?label .
    FILTER(REGEX(?label,"/wikipedia/en_title/"))
  }
}
```

and I get back `4396122`.  So there are some subjects that have two or more labels,  we can then see if the reverse happens by counting distinct Wikipedia labels:

```
sparql

prefix : <http://rdf.basekb.com/ns/>

select count(*) as ?cnt {
  select distinct ?label {
    ?s :type.object.key ?label .
    FILTER(REGEX(?label,"/wikipedia/en_title/"))
  }
}
```

this gets `4110161` so we know this is a primary key.  We can see the worst duplicates if we do a query like

```
prefix : <http://rdf.basekb.com/ns/>

  select ?s COUNT(?s) AS ?cnt { 
    ?s :type.object.key ?label .
    FILTER(REGEX(?label,"/wikipedia/en_title/"))
  } GROUP BY ?s ORDER BY DESC(?cnt)
```

If we look at the top few rows we get

```
 :m.0trr5mc  17 
 :m.0v16nwl   6 
 :m.0ttsls_   6 
 :m.0tlm0_q   6 
 :m.0tvk3_x   6 
 :m.0tpc_m5   5 
```

we can dive into the worst one with

```
  prefix : <http://rdf.basekb.com/ns/>

  select ?label { 
    :m.0trr5mc :type.object.key ?label .
    FILTER(REGEX(?label,"/wikipedia/en_title/"))
  } 
```

and get the result

```
 /wikipedia/en_title/Sibley-Monroe_checklist_10 
 /wikipedia/en_title/Sibley-Monroe_checklist_6 
 /wikipedia/en_title/Sibley-Monroe_checklist_15 
 /wikipedia/en_title/Sibley-Monroe_checklist_11 
 /wikipedia/en_title/Sibley-Monroe_checklist_7 
 /wikipedia/en_title/Sibley-Monroe_checklist_2 
 /wikipedia/en_title/Sibley-Monroe_checklist_16 
 /wikipedia/en_title/Sibley-Monroe_checklist_14 
 /wikipedia/en_title/Sibley-Monroe_checklist_4 
 /wikipedia/en_title/Sibley-Monroe_checklist_12 
 /wikipedia/en_title/Sibley-Monroe_checklist_17 
 /wikipedia/en_title/Sibley-Monroe_checklist_8 
 /wikipedia/en_title/Sibley-Monroe_checklist_3 
 /wikipedia/en_title/Sibley-Monroe_checklist_5 
 /wikipedia/en_title/Sibley-Monroe_checklist_13 
 /wikipedia/en_title/Sibley-Monroe_checklist_18 
 /wikipedia/en_title/Sibley-Monroe_checklist_9 
```

Note that this record in Freebase is FUBAR because it has no types:

```
prefix : <http://rdf.basekb.com/ns/>

select ?type  { 
  :m.0trr5mc a ?type
} 
```

Also if you look at it is encoded in Wikipedia in a rather [odd way](http://en.wikipedia.org/wiki/Sibley-Monroe_checklist_1).  Since it is supposed to be "about 80% correct",  it's not a terrible loss that this winds up typeless.  If we look at the others

```
:m.0v16nwl

 /wikipedia/en_title/Dennis_the_Menace_$0028DC_Thomson_comics$0029 
 /wikipedia/en_title/Dennis_the_Menace_and_Gnasher_$0028Comic_Strip$0029 
 /wikipedia/en_title/Dennis_the_Menace_$0028UK_comics$0029 
 /wikipedia/en_title/Dennis_and_Gnasher 
 /wikipedia/en_title/Dennis_the_Menace_$0028UK$0029 
 /wikipedia/en_title/Dennis_the_Menace_$0028Beano_Character$0029 

:m.0ttsls_
 /wikipedia/en_title/Guiding_Light_$00282000$20132009$0029 
 /wikipedia/en_title/Guiding_Light_$00281990$20131999$0029 
 /wikipedia/en_title/Guiding_Light_$00281970$20131979$0029 
 /wikipedia/en_title/Guiding_Light_$00281950$20131959$0029 
 /wikipedia/en_title/Guiding_Light_$00281960$20131969$0029 
 /wikipedia/en_title/Guiding_Light_$00281980$20131989$0029 

:m.0tlm0_q
 /wikipedia/en_title/Syrian_Civil_War_$00282011$2013present$0029 
 /wikipedia/en_title/Syrian_uprising_$00282011$2013present$0029 
 /wikipedia/en_title/Syrian_Civil_War 
 /wikipedia/en_title/2011-2012_Syrian_civil_war 
 /wikipedia/en_title/2011$20132012_Syrian_uprising 
 /wikipedia/en_title/2011_Syrian_uprising 

:m.0tvk3_x
 /wikipedia/en_title/Al-Shorta_Club_$0028Baghdad$0029 
 /wikipedia/en_title/Al-Shorta 
 /wikipedia/en_title/Al$2013Shorta 
 /wikipedia/en_title/Al-Shorta_SC_Baghdad 
 /wikipedia/en_title/Al-Shorta_Sport_Club$002C_Baghdad 
 /wikipedia/en_title/Al-Shorta_Baghdad

:m.0tpc_m5
 /wikipedia/en_title/The_Breeze_-_Bristol 
 /wikipedia/en_title/The_Breeze_$0028Bristol$0029 
 /wikipedia/en_title/The_Breeze_$0028Bristol_station$0029 
 /wikipedia/en_title/The_Breeze_$2013_Bristol 
 /wikipedia/en_title/The_Breeze_$0028Bristol_$0026_Bath$0029 
```

The first one is exceptionally pathological (slicing up a topic like Salami),  I think the main issue with the other five is that people couldn't agree about what to name things and Freebase doesn't have a clear picture of what happened.

The total number of :BaseKB topics with multiple DBpedia labels can be found like this

```
sparql

prefix : <http://rdf.basekb.com/ns/>

select COUNT(*) {
  select ?s COUNT(?s) AS ?cnt { 
    ?s :type.object.key ?label .
    FILTER(REGEX(?label,"/wikipedia/en_title/"))
   } GROUP BY ?s HAVING COUNT(?s)>1
}
```

I find that 12,944 topics are affected out of 4 million so the rate of occurrence is around 0.3% or so.

We can find out how important the involved topics are like so

```
sparql

prefix : <http://rdf.basekb.com/ns/>
prefix public: <http://rdf.basekb.com/public/>

select ?s ?eye {
  { select ?s COUNT(?s) AS ?cnt { 
    ?s :type.object.key ?label .
    FILTER(REGEX(?label,"/wikipedia/en_title/"))
  } GROUP BY ?s HAVING COUNT(?s)>1 }
  ?s public:subjectiveEye3D ?eye .
} ORDER BY DESC(?eye) LIMIT 10
```

and get the results

```
 http://rdf.basekb.com/ns/m.0qxnxyh  0.0008733965223655105    (no types) 
 http://rdf.basekb.com/ns/m.0w31g35  0.0007280462305061519    (no types)
 http://rdf.basekb.com/ns/m.0v3bgkg  0.0004673035582527518    (no types)
 http://rdf.basekb.com/ns/m.0w7md8w  0.0003683906979858875    (no types)
 http://rdf.basekb.com/ns/m.0qt1120  0.000361097976565361     (no types)
 http://rdf.basekb.com/ns/m.0h3jhc2  0.0003584634396247566    (no types) 
 http://rdf.basekb.com/ns/m.01v18y  0.0003506605280563235     (Sarah Baartman, person) 
 http://rdf.basekb.com/ns/m.0ksnn  0.0002377235941821709      (Knossos, agent city on Crete)
 http://rdf.basekb.com/ns/m.0qtnq3l  0.0002314248849870637    (freebase says deleted)
 http://rdf.basekb.com/ns/m.0r0cc39  0.0001933913736138493    (no types)
```

So we see that most of these records don't have types so there wouldn't be a lot of contamination if we had a few multiple mappings.  Note you can see only typed records here:

```
sparql

prefix : <http://rdf.basekb.com/ns/>
prefix public: <http://rdf.basekb.com/public/>

select ?s ?eye {
  { select ?s COUNT(?s) AS ?cnt { 
    ?s :type.object.key ?label .
    FILTER(REGEX(?label,"/wikipedia/en_title/"))
  } GROUP BY ?s HAVING COUNT(?s)>1 }
  ?s public:subjectiveEye3D ?eye .
  FILTER EXISTS {?s a ?type}
} ORDER BY DESC(?eye) LIMIT 10
```
in fact if we go a little futher,  we find that only 18 of these have types if we do a query like

```
sparql

prefix : <http://rdf.basekb.com/ns/>
prefix public: <http://rdf.basekb.com/public/>

select count(*) {
  { select ?s COUNT(?s) AS ?cnt { 
    ?s :type.object.key ?label .
    FILTER(REGEX(?label,"/wikipedia/en_title/"))
  } GROUP BY ?s HAVING COUNT(?s)>1 }
  ?s public:subjectiveEye3D ?eye .
  FILTER EXISTS {?s a ?type}
}
```
