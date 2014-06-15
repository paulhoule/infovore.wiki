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
in fact if we go a little futher,  we find that only 18 of these have types if we can get a look at them with this query

```
prefix : <http://rdf.basekb.com/ns/>
prefix public: <http://rdf.basekb.com/public/>

select ?s ?eye ?label2 {
  { select ?s COUNT(?s) AS ?cnt { 
    ?s :type.object.key ?label .
    FILTER(REGEX(?label,"/wikipedia/en_title/"))
  } GROUP BY ?s HAVING COUNT(?s)>1 }
  ?s public:subjectiveEye3D ?eye .
  ?s :type.object.key ?label2 .
  FILTER(REGEX(?label2,"/wikipedia/en_title/"))
  FILTER EXISTS {?s a ?type}
} ORDER BY DESC(?eye)
```

and see

```
 http://rdf.basekb.com/ns/m.01v18y  0.0003506605280563235  /wikipedia/en_title/Sarah_Baartman 
 http://rdf.basekb.com/ns/m.01v18y  0.0003506605280563235  /wikipedia/en_title/Hottentot_Venus 
 http://rdf.basekb.com/ns/m.0ksnn  0.0002377235941821709  /wikipedia/en_title/Knossos_$0028modern_history$0029 
 http://rdf.basekb.com/ns/m.0ksnn  0.0002377235941821709  /wikipedia/en_title/Knossos 
 http://rdf.basekb.com/ns/m.0grmg9  6.097721052356064e-005  /wikipedia/en_title/The_Good_Night 
 http://rdf.basekb.com/ns/m.0grmg9  6.097721052356064e-005  /wikipedia/en_title/The_Good_Night_$00282007_film$0029 
 http://rdf.basekb.com/ns/m.03l5m1  3.28524511132855e-005  /wikipedia/en_title/Kingdom_of_Hungary 
 http://rdf.basekb.com/ns/m.03l5m1  3.28524511132855e-005  /wikipedia/en_title/Kingdom_of_Hungary_$00281000$20131301$0029 
 http://rdf.basekb.com/ns/m.03l5m1  3.28524511132855e-005  /wikipedia/en_title/Kingdom_of_Hungary_$00281301$20131526$0029 
 http://rdf.basekb.com/ns/m.03l5m1  3.28524511132855e-005  /wikipedia/en_title/Kingdom_of_Hungary_$00281526$20131867$0029 
 http://rdf.basekb.com/ns/m.03l5m1  3.28524511132855e-005  /wikipedia/en_title/Kingdom_of_Hungary_$00281920$201346$0029 
 http://rdf.basekb.com/ns/m.088m3  1.627695201023016e-005  /wikipedia/en_title/Yarra_Valley_$0028wine$0029 
 http://rdf.basekb.com/ns/m.088m3  1.627695201023016e-005  /wikipedia/en_title/Yarra_Valley 
 http://rdf.basekb.com/ns/m.056kdn  1.609709033800755e-005  /wikipedia/en_title/DeCA 
 http://rdf.basekb.com/ns/m.056kdn  1.609709033800755e-005  /wikipedia/en_title/Defense_Commissary_Agency 
 http://rdf.basekb.com/ns/m.01scp0r  5.8831506066781e-006  /wikipedia/en_title/The_Mob_$0028American_rock_band$0029 
 http://rdf.basekb.com/ns/m.01scp0r  5.8831506066781e-006  /wikipedia/en_title/The_Mob_$0028American_hardcore_band$0029 
 http://rdf.basekb.com/ns/m.0gkympy  4.805795924767153e-006  /wikipedia/en_title/Julian_Gough_$0028novelist$0029 
 http://rdf.basekb.com/ns/m.0gkympy  4.805795924767153e-006  /wikipedia/en_title/Julian_Gough 
 http://rdf.basekb.com/ns/m.06609x8  3.999576620117296e-006  /wikipedia/en_title/Soft_landing_$0028rocketry$0029 
 http://rdf.basekb.com/ns/m.06609x8  3.999576620117296e-006  /wikipedia/en_title/Soft_landing_$0028flight$0029 
 http://rdf.basekb.com/ns/m.0_7l8  3.724137286553741e-006  /wikipedia/en_title/Upper_Providence_Township$002C_Montgomery_County$002C_Pennsylvania 
 http://rdf.basekb.com/ns/m.0_7l8  3.724137286553741e-006  /wikipedia/en_title/Upper_Providence_Township$002C_Delaware_County$002C_Pennsylvania 
 http://rdf.basekb.com/ns/m.03gxdws  2.699288643270847e-006  /wikipedia/en_title/Eru_$0028Gnetum_africanum$0029 
 http://rdf.basekb.com/ns/m.03gxdws  2.699288643270847e-006  /wikipedia/en_title/Gnetum_africanum 
 http://rdf.basekb.com/ns/m.0cmm0cp  1.1894638873855e-006  /wikipedia/en_title/Lope_$0028film$0029 
 http://rdf.basekb.com/ns/m.0cmm0cp  1.1894638873855e-006  /wikipedia/en_title/The_Outlaw_$00282010_film$0029 
 http://rdf.basekb.com/ns/m.0dgpj08  7.643204185114882e-007  /wikipedia/en_title/The_Refined_Poet 
 http://rdf.basekb.com/ns/m.0dgpj08  7.643204185114882e-007  /wikipedia/en_title/Roderick_L$002E_Evans 
 http://rdf.basekb.com/ns/m.09m7rcn  6.252611797208374e-007  /wikipedia/en_title/Chubb_Fire 
 http://rdf.basekb.com/ns/m.09m7rcn  6.252611797208374e-007  /wikipedia/en_title/Chubb_Security 
 http://rdf.basekb.com/ns/m.0285gpv  4.429582816101174e-007  /wikipedia/en_title/St$002E_Stephen$0027s_Episcopal_School_$0028Bradenton$002C_Florida$0029 
 http://rdf.basekb.com/ns/m.0285gpv  4.429582816101174e-007  /wikipedia/en_title/Saint_Stephen$0027s_Episcopal_School 
 http://rdf.basekb.com/ns/m.076wnmk  4.177620098744228e-007  /wikipedia/en_title/Wah_Engineering_College$002C_Wah_Cantt 
 http://rdf.basekb.com/ns/m.076wnmk  4.177620098744228e-007  /wikipedia/en_title/Wah_Engineering_College 
 http://rdf.basekb.com/ns/m.0r4k59z  3.398648686925299e-007  /wikipedia/en_title/Rock_the_Casbah_$0028film$0029 
 http://rdf.basekb.com/ns/m.0r4k59z  3.398648686925299e-007  /wikipedia/en_title/Rock_the_Casbah_$00282012_film$0029 
 http://rdf.basekb.com/ns/m.06zrzq6  3.506468004843555e-008  /wikipedia/en_title/Feelin$0027_You_$0028Bright_song$0029 
 http://rdf.basekb.com/ns/m.06zrzq6  3.506468004843555e-008  /wikipedia/en_title/Feelin$0027_You_$0028Solange_Knowles_song$0029 
```

This isn't too bad.  One would think that you could hand-edit out this many glitches,  but when I look at Freebase a month and a half later (this is against the first Gold release),  I see that some of the offending keys have been removed so when we take a snapshot at one moment in time,  we get the things that haven't been corrected yet.

I see two fast ways forward.  One of them is to infer the obvious `owl:sameAs` from the key data and do nothing about duplicates,  and the other is to remove all of the `owl:sameAs` facts for a subject if there are duplicate keys.  The reason I'm considering the latter is that my implementation of smushing was designed on the assumption that the subjects are unique in the `owl:sameAs` statements so I look at the code to see the consequences.

In the reducer we get the `owl:sameAs` statements before any of the other statements and when we get one,  we set a scalar variable with the `?o`,  so when we get an A-Box fact,  we'll rewrite it with the rewriting rule that arrived last at the reducer,  and I think the order facts arrived at the reducer is undefined.  This behavior is harmless compared to everything else going on,  so we can accept it.  Note that the other behavior mentioned (ignoring multiple `:owl.sameAs` statements) could be easily implemented at that point as well as another behavior,  which would be emitting all of the statements that could be inferred from the T-Box statements.  Recording a warning message is easy too.  All this ought to be configurable by the command line.

I coded this mapping up and ran the following command to generate it:

```
haruhi run job \
  -clusterId smallAwsCluster \ 
  -jarId bakemonoJar baseKBToDBpedia \
  -input s3n://basekb-now/2014-04-06-00-00/sieved/key/ \
  -output s3n://basekb-sandbox/baseKBtoDBpediaMapping \
```

Note we only have to process the 'key' data for this work,  so this is remarkably fast.  We can then convert the 'a' statements like so

```
haruhi run job \
  -clusterId smallAwsCluster \
  -jarId bakemonoJar \
  smushSubject \
  -input s3n://basekb-now/2014-04-06-00-00/sieved/a/ \
  -output s3n://basekb-sandbox/freebaseTypesForDbpedia \
  -sameAs s3n://basekb-sandbox/baseKBtoDBpediaMappingRightShard \
  -R 12
```

and it works OK.  Note that the above two operations are pretty fast.  With the `tinyAwsCluster` the first job completes in 35 minutes,  it completes in about 10 with a `smallAwsCluster` but most of that time is spin-up time.  The `smallAwsCluster` tears up the smushing job in 28 minutes.

