## General

Infovore depends on JDK 7.  The 1.0 tag of Infovore has been tested on the following systems:

* Microsoft Windows 7 w/ Cygwin, 4-core intel processor, 32 GB RAM
* The same computer running 64-bit Ubuntu Linux inside Virtualbox with 8 GB of RAM allocated to Linux (the triple store was run inside of Windows)
* An AWS c1.xlarge with 7 GB of RAM and 8 virtual cores 

## Running hydroxide

The creation of :BaseKB Pro and :BaseKB Lite has modest hardware requirements compared to loading either one into a triple store.  However,  it is definitely possible for the process to fail because of resource exhaustion if you run it on an underpowered computer.  Hydroxide will attempt to adjust itself to get the maximum level of concurrency available on a given computer,  but in some cases you may be able to avoid resource exhaustion by reducing the thread count.

## Working with :BaseKB in a triple store

Loading all of :BaseKB Lite or Pro into a triple store (necessary to run the tests) will require at least 24 GB of RAM on a computer running a 64 bit operating system.  I can load :BaseKB Lite into OpenLink Virtuoso on such a machine in roughly an hour.  :BaseKB Pro takes longer.

So far I've experienced poor performance using EBS volumes in EC2 so I've yet to load :BaseKB Lite into an AWS instance.

The basekb-tools are not specific to OpenLink Virtuoso,  however,  the basekb-tools and basekb-tests,  as they exist today,  expect that you use a triple store that supports named graphs.  Code modifications would be necessary to run them against a triple store that supports only a single graph.

