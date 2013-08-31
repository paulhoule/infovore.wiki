## Version 2

To address the challenge of larger files,  such as recent Freebase dumps,  the Infovore framework is being rebuilt on the Hadoop framework.  Progress is rapid on this now,  and [Join our Google Group](https://groups.google.com/d/forum/infovore-basekb) to follow it.

You will probably control Infovore 2 with the [Haruhi](wiki/haruhi) command line application.  Installed on your command line,  Haruhi can launch jobs on a locally available hadoop cluster (i.e. the "hadoop" command is in the $PATH) or it can provision a cluster in Amazon EMR for prices starting from 7.5 cents an hour.

Most of Infovore 2 is packaged in the [Bakemono](wiki/bakemono) super jar -- a jar that contains multiple Hadoop applications.  Infovore contains another [Haruhi](wiki/haruhi) super jar that can deploy a bakemono configuration to any Hadoop-compatible platform for ease of manual use and automation.

The two applications supported now are [freebaseRDFFilter](wiki/freebaseRDFFilter) and [pse3](wiki/pse3),  tools that produce a purified extract of freebase known as :BaseKB Lime.  Some immediate topics of work are

* perfecting the automation of a process that deploys :BaseKB Lime in the AMZN cloud weekly 
* developing tools for rapidly exploring large RDF files with Pig (the [Chopper](wiki/chopper) project)
* developing bakemono apps for further processing of data sets.

To get started quickly,  see [Hadoop for the Impatient](wiki/Hadoop-For-The-Impatient), and [Using the Eclipse IDE](wiki/Using-The-Eclipse-IDE).

Paul Houle's talk on the motivations behind Infovore has been given in Ithaca and San Francisco -- see the [slides](http://www.slideshare.net/paulahoule/ithaca-thirdtuesday)

## Version 1.1

### Purpose

Infovore addresses many problems that come up when working with billion-triple RDF data sets such as Freebase and DBPedia.

Conventional RDF tools,  such as triple stores,  run into performance limitations as the quantity of data exceeds the size of main memory.  Infovore contains a simple Map/Reduce framework tuned for operation on a single computer with four processor cores that makes it easy to work with billion-triple data sets on any ordinary computer.  Infovore works well,  and has been tested,  on both Linux and Windows using the Cygwin environment.

It's unfortunately true that most large RDF data sets contain invalid triples,  and also that many RDF tools deal poorly with data sets that contain invalid triples.  Infovore contains a tool,  called `parallelSuperEyeball` that can rapidly sift through a collection of "triples" and separate valid and invalid facts.

Infovore's unique capabilities can help you get better results with other RDF tools.  By removing invalid triples and filtering exactly the data you want,  you can complete projects which would be difficult, expensive or impossible to do with a triple store alone.

Current development on Infovore is focused on exploitation of both DBpedia and the the Freebase RDF export.  Release [v1.1.1](https://github.com/paulhoule/infovore/tree/v1.1.1) can convert Freebase RDF to a product called [:BaseKB Lime](wiki/:BaseKB Lime) which is refreshingly compatible with industry standard RDF tools.  

:BaseKB Lime has been designed to support the construction of a number of useful data products,  on which research is under way.

### Using Infovore 1.1

#### Building

Get a [tarball](https://github.com/paulhoule/infovore/archive/v1.1.1.tar.gz) and unpack it.  Build as follows:

    mvn clean install

#### The infovore shell

if you use the bash source command like so

    source infovore-apps/path.sh

your path will be configured to run the infovore shell,  which is used to run all infovore applications.

#### Infovore storage

Infovore storage is used by infovore to store intermediate and final results.  It can be set with the `$INFOVORE_BASE` environment variable and defaults to `$HOME/infovoreStorage` if this is not set.  Infovore storage is subdivided into a number of instances,  which are selected with the $INFOVORE_INSTANCE environment variable.  A typical infovore file is written a location like

    $INFOVORE_BASE/data/$INFOVORE_INSTANCE/baseKBLime

If you don't set `$INFOVORE_INSTANCE` it defaults to `default`.  

Infovore runs out of the box without setting any parameters,  but as it is easy to process very large files with Infovore,  it wise to locate infovore storage on a large non-system partition.

#### Partitioning RDF Data

To load RDF data into Infovore storage,  you must partition it.  Infovore 1.1 comes with two partitioners:

(1) `partitionNTriples` lightly parses standard N-Triples files,  partitions on a hash of the subject,  and puts data into Infovore storage.  `partitionNTriples` can be used to load data from dbpedia like so:

    infovore run partitionNTriples dbpedia_2013_03_04.nt.bz2 dbpediaLive

(2) `partitionFreebaseRDF` partitions the RDF data dump produced by Freebase,  which is in a subset of Turtle that is similar to N-Triples.  This program processes the prefix declarations in the RDF dump and also does some filtering of predicates,  such as `fbase:type.type.instance` that impair the scalability of parallel processing.

     infovore run partitionFreebaseRDF freebase-rdf-2013-03-03-00-00-00.gz baseKBLime

Note that the partitioning process does not parse individual RDF nodes,  so that the result is a file of "primitive triples" which may contain invalid nodes -- this raw output file may not be valid RDF;  in the
case of the `baseKBLime` load above,  the primitive triples are deposited in

     $INFOVORE_BASE/data/$INFOVORE_INSTANCE/baseKBLime/rawPartitioned,  and
     $INFOVORE_BASE/data/$INFOVORE_INSTANCE/baseKBLime/rawRejected.tsv

the first is a directory that contains 1024 partitions of data accepted by the partitioner,  and the second is a single file that contains grossly ill-formed lines that could not be separated into primitive triples.

#### Cleaning RDF data

Large RDF data files often contain invalid triples that can cause problems processing data.  Infovore uses the
`parallelSuperEyeball` tool to parse primitive triples produced by the partitioner and remove invalid data to produce pure standards-compliant RDF in N-Triples format.  Once you have data partitioned,  you can write

    infovore run parallelSuperEyeball baseKBLime

to remove separate valid from invalid RDF data.  In this case the output RDF is written to

    $INFOVORE_BASE/data/$INFOVORE_INSTANCE/baseKBLime/accepted,  and
    $INFOVORE_BASE/data/$INFOVORE_INSTANCE/baseKBLime/rejected

## Version 1.0

An earlier version of Infovore,  the [1.0 tag](https://github.com/paulhoule/infovore/archive/v1.0.tar.gz) can process the old Freebase quad dump into products such as [:BaseKBPro](wiki/Converting-the-quad-dump) and 
[:BaseKBLite] (wiki/Create-BaseKB-Lite);  it contains an implementation of [Grounded SPARQL](wiki/Grounded Sparql), which emulates the name resolution process of graphd,  the Freebase proprietary database and a 
[Test Suite] (wiki/Run-Tests) for the knowledge base and Grounded SPARQL system.

## Additional Topics

* [UNA and the :BaseKB Point of View](wiki/POV)
* [User documentation for :BaseKB itself](http://basekb.com/docs/)

