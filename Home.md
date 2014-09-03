## Supporting Infovore and :BaseKB

We spend hundreds of dollars a month to store,  transfer and process data files.  Please join
<a href="https://www.gittip.com/">Gratipay</a> and sign up to make a <a href="https://www.gittip.com/paulhoule/">small weekly contribution</a> to keep this data
free.

## Version 2

[![Build Status](https://travis-ci.org/paulhoule/infovore.png?branch=master)](https://travis-ci.org/paulhoule/infovore)

To address the challenge of larger files,  such as recent Freebase dumps,  the Infovore framework is being rebuilt on the Hadoop framework.  Progress is rapid on this now,  and [Join our Google Group](https://groups.google.com/d/forum/infovore-basekb) to follow it.

You will probably control Infovore 2 with the [Haruhi](wiki/haruhi) command line application.  Installed on your command line,  Haruhi can launch jobs on a locally available hadoop cluster (i.e. the "hadoop" command is in the `$PATH`) or it can provision a cluster in Amazon EMR for prices starting from 7.5 cents an hour.

Most of Infovore 2 is packaged in the [Bakemono](wiki/bakemono) super jar -- a jar that contains multiple Hadoop applications.  Infovore contains another [Haruhi](wiki/haruhi) super jar that can deploy a bakemono configuration to any Hadoop-compatible platform for ease of manual use and automation.

Bakemono contains a number of applications (see the [list of applications](wiki/listOfApplications)),  such as
[freebaseRDFPrefilter](wiki/freebaseRDFPrefilter) and [pse3](wiki/pse3),  [sieve3](wiki/sieve3),  and [ranSample](wiki/ranSample).

* perfecting the automation of a process that deploys :BaseKB Lime in the AMZN cloud weekly 
* developing tools for rapidly exploring large RDF files with Pig (the [Chopper](wiki/chopper) project)
* developing bakemono apps for further processing of data sets.

To get started quickly,  see [Hadoop for the Impatient](wiki/Hadoop-For-The-Impatient),  how to [run your own Jar](paulhoule/infovore/wiki/Running-your-own-JAR-with-Haruhi) and how to use [Persistent AWS Clusters](https://github.com/paulhoule/infovore/wiki/Persistent-AWS-Clusters)
Paul's gave a talk about the application of Infovore to Freebase at SemtechBiz 2013 NY -- see the [slides](http://www.slideshare.net/paulahoule/exploring-our-world-with-freebase). 

See [Academic Papers About BaseKB](/paulhoule/infovore/wiki/Academic-Papers-About-BaseKB) and [Projects that use :BaseKB](https://github.com/paulhoule/infovore/wiki/Projects-that-use-BaseKB)

### Infovore 2 Documentation

* Editions of :BaseKB
 * [:BaseKB-Lime](https://github.com/paulhoule/infovore/wiki/:BaseKB-Lime)
 * [:BaseKB-Lite](https://github.com/paulhoule/infovore/wiki/Basekb-lite)
 * [:BaseKB-Pro](https://github.com/paulhoule/infovore/wiki/BaseKB-Pro)
* Developer's Notes
 * [Building Infovore](https://github.com/paulhoule/infovore/wiki/Building-Infovore)
 * [Choosing the number of reducers](https://github.com/paulhoule/infovore/wiki/Choosing-the-number-of-reducers)
 * [Cluster Types Supported By Haruhi](https://github.com/paulhoule/infovore/wiki/Cluster-Types-Supported-By-Haruhi)
 * [Coding Conventions](https://github.com/paulhoule/infovore/wiki/Coding-Conventions)
 * [Design of a data processing path](https://github.com/paulhoule/infovore/wiki/Design-of-a-data-processing-path)
 * [External Documentation](https://github.com/paulhoule/infovore/wiki/Documentation-Links)
 * [Downloading Large Files](https://github.com/paulhoule/infovore/wiki/Downloading-Large-Files)
 * [Economics of Amazon EMR](https://github.com/paulhoule/infovore/wiki/Economics-of-Amazon-EMR)
 * [Primitive Triples and Primitive Nodes](https://github.com/paulhoule/infovore/wiki/Primitive-Triples-and-Primitive-Nodes)
 * [Using the Eclipse IDE](https://github.com/paulhoule/infovore/wiki/Using-The-Eclipse-IDE)
* Notes on Hadoop
 * [Alternative Frameworks For Hadoop Programs](https://github.com/paulhoule/infovore/wiki/Alternative-Frameworks-for-Hadoop-Programs)
 * [Fetching results out of Hadoop](https://github.com/paulhoule/infovore/wiki/Getting-Data-Easily-Out-of-Hadoop)
 * [Hadoop For the Impatient](https://github.com/paulhoule/infovore/wiki/Hadoop-For-The-Impatient)
 * [Organizing Pig Code](https://github.com/paulhoule/infovore/wiki/Organizing-Pig-Code)
 * [Real Multiple Outputs For Hadoop](https://github.com/paulhoule/infovore/wiki/Real-Multiple-Outputs-in-Hadoop)


* Major Components
 * [Haruhi](https://github.com/paulhoule/infovore/wiki/Haruhi)
* Particulars for Freebase
 * [Horizontal Divisions of Freebase](https://github.com/paulhoule/infovore/wiki/Horizontal-Divisions-of-Freebase)
 * [The top 25 URI Nodes in Freebase](https://github.com/paulhoule/infovore/wiki/Reading-The-Top-25-URI-Nodes-in-Freebase)
* Gotchas
 * [Don't upload Super JARs over slow connections](https://github.com/paulhoule/infovore/wiki/Bakemono-Gotcha:-Don't-Upload-Bakemono-Super-JAR-to-S3-over-a-DSL-Connection!)
 * [Cannot pass null to reducer](https://github.com/paulhoule/infovore/wiki/Cannot-pass-null-to-reducer)
 * [Empty Files Are Normal In Early Processing](https://github.com/paulhoule/infovore/wiki/Empty-Files-Are-Normal-In-Early-Processing)
 * [Type mismatch in key from map (expected)](https://github.com/paulhoule/infovore/wiki/Hadoop-Gotcha:-Type-mismatch-in-key-from-map)
 * [Unit Testing Hadoop Mappers and Reducers](https://github.com/paulhoule/infovore/wiki/Unit-Testing-Hadoop-Mappers-and-Reducers)

## Historical Versions of Infovore

The development of Infovore has passed through three phases so far.

* [Infovore 1.0](https://github.com/paulhoule/infovore/wiki/Infovore-1.0) -- a proprietary system for converting the old Freebase quad dump to RDF that was later released as open source
* [Infovore 1.1](https://github.com/paulhoule/infovore/wiki/Infovore-1.1) -- an open source toolset for processing data sets such as Wikipedia and Freebase;  like Infovore 1.0,  one-computer concurrency was enabled with our own Millipede framework.
* Infovore 2 -- as growing data sets broke components of Millipede,  we switched to Hadoop

### Documentation for era 1 Infovore

* [Command Line Utilities](https://github.com/paulhoule/infovore/wiki/Command-Line-Utilities)
* [Configuring Tools](https://github.com/paulhoule/infovore/wiki/Configure-tools)
* [Converting a Freebase Quad Dump to :BaseKB Pro](https://paulhoule/infovore/wiki/Converting-a-Freebase-Quad-Dump-to-:BaseKB-Pro)
* [Creating :BaseKB Lite](https://github.com/paulhoule/infovore/wiki/Create-basekb-lite)
* [Grounded SPARQL](https://github.com/paulhoule/infovore/wiki/Grounded-SPARQL)
* [Hydroxide](https://github.com/paulhoule/infovore/wiki/Hydroxide)
* [Infovore and Jena](https://github.com/paulhoule/infovore/wiki/Infovore-And-Jena)
* [Installing :BaseKB](https://github.com/paulhoule/infovore/wiki/Installing-:BaseKB)
* [Understanding the millipede framework](https://github.com/paulhoule/infovore/wiki/Millipede)
* [Running Integration Tests](https://github.com/paulhoule/infovore/wiki/Run-tests)
* [System requirements](https://github.com/paulhoule/infovore/wiki/System-Requirements)
* [UNA and the :BaseKB Point of View](wiki/POV)
* [User documentation for :BaseKB itself](http://basekb.com/docs/)

## Supporting Infovore and :BaseKB

We spend hundreds of dollars a month to store,  transfer and process data files.  Please join
<a href="https://www.gittip.com/">Gittip</a> and sign up to make a <a href="https://www.gittip.com/paulhoule/">small weekly contribution</a> to keep this data
free.

