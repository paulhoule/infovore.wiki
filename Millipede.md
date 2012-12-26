# Millipede

# Overview

Millipede is a Map/Reduce framework designed for processing RDF and Freebase quad data on a single multi-threaded workstation or server.  Unlike other RDF tools,  it works in a streaming mode that requires that we only hold a small fraction of the triples in memory.  Unlike Hadoop,  it is simple to operate,  compatible with
both Windows and Unix,  and is optimized for handling data sets around one billion triples.

# Concepts

It's a general policy in millipede that exceptions be thrown upward as high as is correct,  so most methods of most interfaces throw ```Exception```.

**sink** A [Sink](https://github.com/paulhoule/infovore/blob/master/millipede/src/main/java/com/ontology2/millipede/sink/Sink.java) is a consumer for push-mode processing.  A Sink may write to a file (see [CodecSink](https://github.com/paulhoule/infovore/blob/master/millipede/src/main/java/com/ontology2/millipede/sink/CodecSink.java) or [NTriplesSink](https://github.com/paulhoule/infovore/blob/master/millipede/src/main/java/com/ontology2/millipede/sink/NTriplesSink.java),  collect triples in a Jena model [JenaModelSink](https://github.com/paulhoule/infovore/blob/master/millipede/src/main/java/com/ontology2/millipede/sink/JenaModelSink.java)