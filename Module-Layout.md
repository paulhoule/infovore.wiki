#Module Layout

#supported modules

The following modules are supported in Infovore 1.0

•basekb-core
•basekb-tests
•basekb-apps
*hydroxide
*hydroxide-apps
*millipede

**basekb-core** provides the facilities for using :BaseKB in other applications. If you wish to use [Grounded SPARQL](wiki/Grounded+SPARQL) in your project, this is the only module you need to include 

basekb-tests contains a test suite that tests the correct operation of :BaseKB and the basekb-tools. 

basekb-reports will contain a report generation facility that generates formatted reports from SPARQL queries; like basekb-tests, basekb-reports are intended to explore data quality in :BaseKB 

basekb-apps is a placeholder project for creating command-line utilities based on the software in the other projects; it uses the appassembler Maven plugin to create Unix shell and Windows .bat scripts to run Java programs. See CommandLineUtilities 

##unsupported modules

*basekb-reports
*inspector