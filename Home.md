Infovore is a complete RDF processing framework that contains several supported components including

* [millipede](wiki/Millipede),  a Map/Reduce framework for memory efficient parallel processing processing of RDF and related data 
* [hydroxide](wiki/Hydroxide),  a Millipede application that converts a Freebase quad or RDF dump to valid RDF.

Current development on Infovore is focused on exploitation of the Freebase RDF export.  Release [t20130213](https://github.com/paulhoule/infovore/archive/t20130213.tar.gz) can convert Freebase RDF to a product called [:BaseKB Lime](wiki/:BaseKB Lime) which is refreshingly compatible with industry standard RDF tools.  

If you're interested in processing an old Freebase quad dump into :BaseKB,  you'll want to get the [1.0 tag](https://github.com/paulhoule/infovore/archive/v1.0.tar.gz).  Pre-computed versions of :BaseKB Pro and :BaseKB Lite can also be [downloaded](http://basekb.com/).

Infovore also contains two modules that are not supported in the 1.0 version:

* basekb-reports,  for generating reports based on Freebase data
* inspector,  scalable tools for superficial analysis and validation of RDF data.

There are four specific tasks that you may wish to accomplish with Infovore

* [Create :BaseKBPro from a Freebase Quad Dump](wiki/Converting-the-quad-dump)
* [Create :BaseKBLite from :BaseKBPro] (wiki/Create-BaseKB-Lite) 
* [Run the basekb-tests over :BaseKBPro or :BaseKBLite] (wiki/Run-Tests)
* [Run Grounded SPARQL queries over :BaseKBPro or :BaseKBLite] (wiki/Grounded Sparql)

Additional topics:

* [UNA and the :BaseKB Point of View](wiki/POV)
* [User documentation for :BaseKB itself](http://basekb.com/docs/)

