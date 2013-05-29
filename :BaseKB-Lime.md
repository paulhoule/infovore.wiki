:BaseKB Lime is the first :BaseKB product based on the new Freebase RDF dump.  :BaseKB Lime partitions the triples supplied by Freebase into a set of (currently about 716 million) valid facts and a set of (currently about 13 million) invalid facts.  :BaseKB Lime also removes approximately 200 million superfluous triples,  most notably statements with the `fbase:type.type.instance` predicate.

Unlike :BaseKB Pro and Lite,  :BaseKB Lime makes no major changes to the vocabulary used in Freebase, other than converting the predicate `fbase:type.object.type` to `rdf:type`.  :BaseKB Lime is particularly useful as 
valid source material for further transformations and explorations of Freebase data.

A copy of :BaseKB Lime derived from the 2012-02-10 Freebase RDF dump is available at the [:BaseKB Site](http://basekb.com/),  or you can produce a copy from any Freebase quad dump using the following steps:

Check out Infovore from trunk,  or for quality assurance,  use the 
[t20130213](https://github.com/paulhoule/infovore/archive/t20130213.tar.gz) tag.
 
    cd infovore
    mvn clean install
    cd hydroxide-apps
    mvn appassembler::assemble
    cd ..
    source ./hydroxide-apps/path.sh
    export INFOVORE_BASE=/freebase/
    export INFOVORE_FREEBASE_FILE=/freebase/freebase-rdf-2013-01-27-00-00.gz
    export INFOVORE_INSTANCE=2013-01-27
    mkdir /freebase/data/$INFOVORE_INSTANCE
     
    partitionFreebaseRDF
    superParallelEyeball
