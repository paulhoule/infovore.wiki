rdfDiff is a tool that,  given two sets of RDF facts,  will output the difference between them in the [RDF Patch](http://afs.github.io/rdf-patch/) format.

rdfDiff is not RDF-aware,  so it is capable of taking the set difference of any line-oriented record format (i.e. N-Quads)  Thus,  for correct operation,  RDF triple data should be run through the [Parallel Super Eyeball 3](wiki/pse3) tool before putting it through rdfDiff -- this converts RDF triples to a canonical form for which string equality and the equality of facts are equivalent.

Here is an example of applying rdfDiff to two different weeks of :BaseKB Now,

```
haruhi run job -clusterId smallAwsCluster rdfDiff \
    -R 4 \
    -dir s3n://basekb-now/2013-11-24-00-00/sieved \
    -left a,description,dotdot,key,keyNs,label,links,literals,name,notability,notableForPredicate,text,webpages \
    -dir s3n://basekb-now/2013-12-01-00-00/sieved \
    -right a,description,dotdot,key,keyNs,label,links,literals,name,notability,notableForPredicate,text,webpages \
    -output s3n://basekb-sandbox/allDiff
```

The `-R` option specifies the reducer count.  `-dir` sets a default directory (like the current working directory in Unix) that applies to subsequent arguments.  `-left` and `-right` specify the input paths for the two sets of paths being compared.

It is possible to specify multiple input paths separated by commas or to specify `-left` and `-right` multiple times.  You could specify the `-left` input like

```
   -left s3n://basekb-now/2013-11-24-00-00/sieved/a \
   -left s3n://basekb-now/2013-11-24-00-00/sieved/description \
   -left s3n://basekb-now/2013-11-24-00-00/sieved/dotdot \
   -left s3n://basekb-now/2013-11-24-00-00/sieved/key \
   -left s3n://basekb-now/2013-11-24-00-00/sieved/keyNs \
   -left s3n://basekb-now/2013-11-24-00-00/sieved/label \
   -left s3n://basekb-now/2013-11-24-00-00/sieved/links \
   -left s3n://basekb-now/2013-11-24-00-00/sieved/literals \
   -left s3n://basekb-now/2013-11-24-00-00/sieved/name \
   -left s3n://basekb-now/2013-11-24-00-00/sieved/notability \
   -left s3n://basekb-now/2013-11-24-00-00/sieved/notableForPredicate \
   -left s3n://basekb-now/2013-11-24-00-00/sieved/text \
   -left s3n://basekb-now/2013-11-24-00-00/sieved/webpages \
```

the parameter `-output` specified the output path.

Facts that appear on the `-right` side but not the `-left` are considered to be added.  Facts that appear on the `-left` side but not the right are considered to be deleted.