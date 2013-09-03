# Overview

Cluster types are configured in the `applicationContext.xml` file packaged inside the Haruhi Jar.  This page gives a quick summary of the cluster types available.

# localCmdCluster

localCmdCluster starts a Hadoop job by exec()-ing the `hadoop` binary on your local machine.  If you have Hadoop installed in your shell environment,  this will probably work without any configuration.

The localCmdCluster expects to find jars file stored in the `$HOME/.m2/repository` directory,  stored as maven stores them after you type `mvn install`.  This can be changed in run-time configuration

# Amazon EMR Cluster types

Haruhi comes with many Amazon cluster types included to give you some choices in terms of cost and capacity.  You can define new cluster types in your own `applicationContext.xml` file if you want something different.

## tinyAwsCluster

The `tinyAwsCluster` is a single `m1.small`,  on which runs the jobtracker,  a datanode, the nametracker and at least one tasktracker.  This is similar to running Hadoop in the 'pseudo-distributed' mode;  this cluster can plod for a long time and process a fair quantity of data.

At 7.5 cents an hour,  this is the cheapest cluster possible and it's a very good place to run tests,  because failures are inexpensive.  (Even if a job fails in the first five minutes,  AMZN charges you for the whole hour.)

## smallAwsCluster

This cluster contains 2 `c1.xlarge1` instances herded by an `m1.medium1`.

## mediumAwsCluster

This cluster contains 6 `c1.xlarge1` instances herded by an `m1.medium1`.

## largeAwsCluster

This cluster contains 12 `c1.xlarge1` instances herded by a `m1.large`.  At roughly $6 an hour,  this cluster can do intense processing on Freebase in just a few hours.

