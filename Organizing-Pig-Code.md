# Overview

I've been writing Pig jobs for a while but I haven't checked them into version control yet because I haven't really decided how I want to organize Pig scripts.

# Language-based tools

Like other scripting languages such as Perl and PHP,  Pig has mechanisms for reading in code from a file.  These are [http://pig.apache.org/docs/r0.11.1/cmds.html#exec](exec) and [http://pig.apache.org/docs/r0.11.1/cmds.html#run](run).

running a Pig script with exec

```
exec directory/file.pig
```

is much like running a shell script like

```
sh directory/file.sh
```

because the script is run in a new Pig context,  aliases defined in `file.pig` will not appear in the current environment.  Also `DEFINE` and `REGISTER` operations in `file.pig` will not have an effect;  the only way that an `exec`(ed) job can have an effect is by having the side effect of writing files to HDFS.

On the other hand,  the run command

```
run lib/chopper.pig
```

is like the `source` command in the shell in that the contents of `chopper.pig` are executed in the current environment so aliases defined here are respected in other places.

You can use `exec` and `run` both in scripts and in the interactive shell

# Dreaming about large-scale organization

In a Pig script you can separate out the defining of the aliases from the DUMP and STORE functions that write the data out.

If these are physically separated,  Pig will materialize only the relations that you ask to materialize,  and it will do all of them together,  so that it can re-use any intermediate artifacts and otherwise optimize for your specific workload.

It would be nice to offer "one big library" full of relations,  and then people could point Chopper at a data set and materialize any of the relations defined in Chopper or make their own relations based on them.

I run into two problems thinking this through,  one of which is that Pig does a poor job when a non-MR calculation has to be introduced into the chain,  and this turns up in situations even simpler that the Computation of Page Rank.  The production of any artifact that requires external control of Pig requires some unit of control bigger than Pig.  (Java?)

Another issue is that's desirable to do some 'data warehousing' on the triples when they come in,  so certain things should be materialized.  For instance,  because URI Nodes vary so dramatically in occurrence frequency,  a high level of compression can be had by applying entropy or arithmetic compression.  Triples where the ?o is a URI node should be segregated into a different file than literals,  which themselves should be organized for easy and fast querying.

The answer to this is not immediately a general system but something organized into phases so that Phase I produces some product that Phase II uses as an input.

# Requirements in terms File naming, organization, etc.

One organizational principle for Pig **data** as opposed to **code** is that we expect to run the same software multiple times against the same data.  For instance,  a general analysis script might run over

* The Freebase dump at point in time A
* The Dbpedia Live dump at point in time B
* The Freebase dump at point in time C
* 5% of the Freebase dump being used on a test cluster

Another thing I know is that the script may generate a number of tables,  for instance,  one might want to have statistics about various properties of ?s, ?p, ?o and combinations thereof.

A fairly obvious idea is that we organize these like

```
${pigpen}/${product name}/${pigfile}
```

where this might resolve in practice to something like

```
s3://pig-pen/freebase-rdf-yyyy-mm-00-00/compressedLinkFacts.gz
```

