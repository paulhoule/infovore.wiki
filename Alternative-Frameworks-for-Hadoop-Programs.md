# Overview

The purpose of this document is to write up some pros and cons of frameworks (Pig,  Cascading,  etc.) for Hadoop programs so we solve the problems immediately in front of us correctly and build in the right direction

The immediate goal is the partitioning of Freebase data into horizontal partitions based on gross properties of the triples.  These issues will be revisited shortly,  when it will become necessary to merge in data from Dbpedia which is a matter of doing a join.

## Requirements.

The very short term goal is the partitioning of Freebase data into several partitions.  Earlier I had considered doing this by an exploratory process implemented in Pig and then re-implementing this using a system that reads and write real Jena triples.

At this point it doesn't seem worth developing two different systems,  but rather to focus on (i) implementing the partition effectively and (ii) making measurements from the results.  Perhaps part (ii) is appropriate to do with Pig,  but if the work is simple counting perhaps we just need a Hadoop version of 'wc' built into the bakemono Jar.  (Maybe we just get this out through counters)

We've got the particular issue that we are reading and sometimes writiting RDF data,  either as PrimitiveTriples or Jena Triples,  so we need some appropriate IO plugins for the tools we are using.  So far it has always turned out easy to do this:  right now I/O is most developed for Native Hadoop and somewhat developed for Pig.

## Pain Points

Hadoop has two different Map/Reduce APIs that implement not quite the same functionality.  Applications written against this API can be more efficient than applications built using frameworks because they operate at a lower level.

Perhaps the decision to heavily use the static scope makes sense in Hadoop,  in the sense that the whole application depends on a kind of cluster-wide static scope.  The design of the API,  however,  makes it painful to send output to multiple sinks.  I think this pain can be hidden,  because other APIs hide it,  but it can be solved.

Another problem is a lack of support of composition.  For instance,  in the processing of Freebase,  I want to run a prefilter before I send data through PSE3.  It shouldn't be hard to compose two mapping operations in Hadoop but unfortunately it is.  Until the 2.0 line,  for instance the ChainMapper is only available for the v1 API,  which has worse options for multiple output than 2.0.

# Order of Battle

1. Native Hadoop
2. Pig
3. Cascading

Note that future is likely to contain some development or support for all of these tools,  it's a question of how much and when and all the details.

## Native Hadoop

A line of attack here would be to:  (i) introduce our own interfaces for composition,  (ii) develop a simple answer for multiple outputs.

A minus here is that in step (i) we are going to get further away from Hadoop-ish artifacts such as counters and the multiple output streams and lose some efficiency benefits.

One specific need is for multiple input streams that are sent out to `/toplevel/alternateC/part-m-*.gz` rather than `/toplevel/alternate-part-m-*gz' or whatever it is.  The issue is that most input tools seem to be geared up for the first rather than the latter,  which is how MultipleOutputs want to work by default.

A plus here is that we have the I/O code written,  also that it will be easier to use PrimitiveTriples,  Jena Triples and such without additional interposing type systems,  type conversions,  etc.

Another plus is that it is natural to express ideas like

* if A divert to stream A
* if B divert to stream B
* divert anything else to stream C

with the v2 API.

Certain types of RDF operations could easily be packaged to be composable inside a Mapper or inside of a reducer but the kind of global composition possible with Pig or Cascading is not so possible.  On the other hand,  the easy of use of Native RDF types make it easier to comply with standards,  express logic in RDF form,  etc.  Another advantage is that Haruhi is already wired up to run a conventional Hadoop app,  whereas packaging a Pig problem for cloud use is one more thing to figure out.  Unit testing of Mappers and Reducers is a pleasure with Mockito,  also.

## Pig

Although Pig has excellent support for composability in some respects,  in other respects it is severely lacking.

One trouble is that Pig does not have conventional control structures built in.  You can't use Pig to express any algorithm that involves a variable number of loop operations,  for instance.  If you are trying to pack up Pig scripts as applications sooner or later you are going to need some 'scripting' language rather than Pig,  and it could be anything,  even Java.  So instead of a nice set of Pig scripts that do a lot of things there is a set of Pig scripts that do things and then some lonely ones that work inside of a script.

Despite that,  Pig has the `SPLIT` operator which makes it natural to express the logic we need to express.

I think the worst thing about Pig is its model for testing.  By it's nature,  Pig operations only make sense when they are applied to a real cluster,  so that Pig tests are really integration tests.  If we have to run these to answer any questions about the behavior of the code,  development is never going to be really fast. 

I still like the idea of interactive experimentation with Pig,  but I don't like it as an option for stuff that is going to run every week.

## Cascading

One of our group members has spoken glowingly of Cascading,  and it looks appealing to me.  In particular,  there is an elegant solution for managing multiple inputs and outputs,  and also the design is much better for unit testing.

Immediate issues with cascading are (i) the lack of an RDF input plugin for it,  and (ii) finding the natural mechanism for splitting up a stream and diverting the non-matching nodes to their own stream.
