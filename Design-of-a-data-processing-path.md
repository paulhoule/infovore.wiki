# Overview

This is starting out as a bitch session and will evolve into a real plan to get rapid turnover in data analysis.

# Basic Scenario

A common kind of analysis is to project the triples in some way (say extract the ?s),  sort,  group and count on the projection,  then make a cumulative probability distribution over the projected variable.  

If the variable is something numeric,  like a year,  it may make sense to sort the counts by the projected value.  On the other hand,  if the variable doesn't have a meaningful order (URI) it makes sense to sort the counts by the counts in descending order so that you can see right off who are the 20% of the beer drinkers that drink 80% of the the beer.

We can do this in a not-so-scalable way in Pig by writing

```
groupNodes = GROUP nodes BY s;
countedNodes = FOREACH groupNodes GENERATE group AS uri:chararray,COUNT(nodes) AS cnt:long;
sortedNodes = ORDER countedNodes BY cnt DESC PARALLEL 1;
cumNodes = FOREACH sortedNodes GENERATE CumulativeCount() as id:int,uri AS uri:chararray,CumulativeSum(cnt) AS cumCount:long,cnt as cnt:long;
```

the key to this is the `PARALLEL 1` which serializes the last step,  and then the use of the `CumulativeCount()` and `CumulativeSum()` UDFs I've defined.  These UDFs are very bad in the sense that they keep a state variable in the instance,  but they seem to do what is wanted when `PARALLEL 1`.

We're not far away from the cumulative probability distribution (the ability to say that 'a' predicates represent 15% of all facts in Freebase) except for the fact that we need to know the value of the CumulativeCount in the very last row of that table so we can divide that against the rest of the counts.

In a raw Map/Reduce job we could easily pass this out as a side effect but we're working in Pig.  Could we sort the file backwards and LIMIT 1?  Sure.  But practically you might as well do

```
$ hadoop fs -cat /cumNodes.gz/part-r-00000.gz | zcat - | tail -n 1
```

and wait about 50 sec to get the last line

```
40514095        <http://rdf.basekb.com/ns/m.0lkmm4c>    134802470       1
```

(One reasonable answer might be to ask Pig to do a sum and count grouped over ALL and hope the query optimizer will realize it doesn't need to schedule another reduce step)

Note that the data here is going to exported outside of the parallel world,  because at some point I want to send this data out to make plots with 'R'.

We could do the division in the parallel world but I have to admit that I like integers better than I like floating point numbers because floating point numbers are just a touch more sketchy.  

It's inevitable at some point that we will want to look at this as a CDF in the parallel world so we still need some way to catch this number and get it into a place where parallel world apps that need it will find it.

# Is there a more scalable algorithm?  

In a worst case scenario we have to serialize the last step of putting things in serial order.  Can we do better?

I'm considering the case where we want to assign unique sequential ids to the concepts because we want to do arithmetic or entropy encoding.  (0 or 1 would be the most common concept,  2 the next common and so forth.)

In the real world,  however,  a large number of items will turn out 1, 2 or 3 times and the serial order of these things is not important.  I'd imagine there is a way to turn the algorithm sideways and get a small amount of speed-up (a few times).