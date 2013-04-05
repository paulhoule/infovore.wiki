## Version 1.1

### Overview 
Infovore 1.1 is a complete RDF processing framework that contains several supported components including

* [millipede](wiki/Millipede),  a Map/Reduce framework for memory efficient parallel processing processing of RDF and related data 
* [hydroxide](wiki/Hydroxide),  a Millipede application that converts a Freebase quad or RDF dump to valid RDF.

Current development on Infovore is focused on exploitation of both DBpedia and the the Freebase RDF export.  Release [v1.1](https://github.com/paulhoule/infovore/tree/v1.1) can convert Freebase RDF to a product called [:BaseKB Lime](wiki/:BaseKB Lime) which is refreshingly compatible with industry standard RDF tools.  

:BaseKB Lime has been designed to support the construction of a number of useful data products,  on which research is under way.

### Using Infovore 1.1

#### Building

Get a [tarball](https://github.com/paulhoule/infovore/archive/v1.1.tar.gz) and unpack it.  Build as follows:





## Version 1.0

An earlier version of Infovore,  the [1.0 tag](https://github.com/paulhoule/infovore/archive/v1.0.tar.gz) can process the old Freebase quad dump into products such as [:BaseKBPro](wiki/Converting-the-quad-dump) and 
[:BaseKBLite] (wiki/Create-BaseKB-Lite);  it contains an implementation of [Grounded SPARQL](wiki/Grounded Sparql), which emulates the name resolution process of graphd,  the Freebase proprietary database and a 
[Test Suite] (wiki/Run-Tests) for the knowledge base and Grounded SPARQL system.

## Additional Topics

* [UNA and the :BaseKB Point of View](wiki/POV)
* [User documentation for :BaseKB itself](http://basekb.com/docs/)

