# Millipede

# Overview

Millipede is a Map/Reduce framework designed for processing RDF and Freebase quad data on a single multi-threaded workstation or server.  Unlike other RDF tools,  it works in a streaming mode that requires that we only hold a small fraction of the triples in memory.  Unlike Hadoop,  it is simple to operate,  compatible with
both Windows and Unix,  and is optimized for handling data sets around one billion triples.

# Concepts

It's a general policy in millipede that exceptions be thrown upward as high as is correct,  so most methods of most interfaces throw ```Exception```.

**Sink** A [Sink](https://github.com/paulhoule/infovore/blob/master/millipede/src/main/java/com/ontology2/millipede/sink/Sink.java) is a consumer for push-mode processing.  A Sink may write to a file (see [CodecSink](https://github.com/paulhoule/infovore/blob/master/millipede/src/main/java/com/ontology2/millipede/sink/CodecSink.java) or [NTriplesSink](https://github.com/paulhoule/infovore/blob/master/millipede/src/main/java/com/ontology2/millipede/sink/NTriplesSink.java),  collect triples in a Jena model (see [JenaModelSink](https://github.com/paulhoule/infovore/blob/master/millipede/src/main/java/com/ontology2/millipede/sink/JenaModelSink.java)) or process the stream and pass results to one or more output sinks (see [ProgressReportingSink](https://github.com/paulhoule/infovore/blob/master/millipede/src/main/java/com/ontology2/millipede/sink/ProgressReportingSink.java) or [FilterSink](https://github.com/paulhoule/infovore/blob/master/millipede/src/main/java/com/ontology2/millipede/sink/FilterSink.java)).  In this way,  "Map" operations can be implemented

**GroupingSink** A [GroupingSink](https://github.com/paulhoule/infovore/blob/master/millipede/src/main/java/com/ontology2/millipede/sink/GroupingSink.java) implements an abstract class to implement a "Reduce" operation.  Assuming that the stream passing through it is ordered by group key,  a GroupingSink receives notifications when a group begins and ends,  so it can process a group of facts together.  The [AssemblerSegment](https://github.com/paulhoule/infovore/blob/master/hydroxide/src/main/java/com/ontology2/hydroxide/assembler/Assembler.java) is an example of a GroupingSink that gathers all triples sharing a common subject into an in-memory Jena model and performs SPARQL operations on it.