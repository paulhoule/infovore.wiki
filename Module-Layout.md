 #Module Layout

#supported modules

The following modules are supported in Infovore 1.0

* basekb-core
* basekb-tests
* basekb-apps
* hydroxide
* hydroxide-apps
* millipede

**basekb-core** provides the facilities for using :BaseKB in other applications. If you wish to use [Grounded SPARQL](wiki/Grounded Sparql) in your project, this is the only module you need to include 

**basekb-tests** contains a test suite that tests the correct operation of :BaseKB and **basekb-core**.  To run the basekb-tests you need to load :BaseKB Lite or :BaseKB Pro into a triple store.  Running ```mvn install``` in the top level directory will not run the tests since you need to build everything else before you run the tests 

**basekb-apps** is a placeholder project for creating command-line utilities based on the software in **basekb-core**; it uses the appassembler Maven plugin to create Unix shell and Windows .bat scripts to run Java programs. See [Command Line Utilities](wiki/Command Line Utilities)

**hydroxide** is a system for converting a Freebase quad dump to usable RDF.

**hydroxide-apps** is a placeholder project that contains command-line programs generated for applications derived in **hydroxide**

**millipede** is a Map/Reduce framework especially designed for processing RDF using multiple threads on a single computer;  **hydroxide** depends on millipede.  (See [Millipede](wiki/Millipede))

##unsupported modules

Unsupported modules are included in the source code but they are not supported in Infovore 1.0.

* basekb-reports
* inspector

**basekb-reports** is a planned report generation framework for :BaseKB and other RDF data sets.  **basekb-reports** is designed to generate reports based on data stored in a triple store using **basekb-core** to rewrite queries.

**inspector** is an unsupported set of tools for examination and validation of RDF data sets.  This is likely to migrate to something based on **millipede**.