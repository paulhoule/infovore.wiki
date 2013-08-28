Haruhi is a Java application,  not dependent on Hadoop,  that runs jobs on Hadoop-compatible clusters.  It abstracts away the difference between development clusters,  production clusters,  possibly provisioning capacity from a cloud service such as Amazon EMR.

The Haruhi process produces a super JAR that can be run as an executable JAR.

Haruhi is packaged as an executable jar,  so if you run

```
source haruhi/path.sh
```

it loads an alias file,

```
#!/bin/sh

alias haruhi="java -jar $HOME/.m2/repository/com/ontology2/haruhi/2.0-SNAPSHOT/haruhi-2.0-SNAPSHOT-jar-with-dependencies.jar"
```

and then you can type something like

```
$ haruhi run job freebaseRDFPrefilter /005percent.bz2 /005ntriples
```

in which case the default cluster and default jar are used.  These are defined in the {{applicationContext.xml}} packaged in the resources in the app,  but can be overridden by any bean definitions in `$HOME\.haruhi\applicationContext.xml` if that file exists.

Here is the `usage()` text from this application: 

```
To submit a job to the JobApplication do the following:

haruhi run job [options] jar_args ...

The system will pass on any arguments beyond the options to
the Hadoop application.  The system will use default options for the cluster
and JAR configuration unless you override them with the following options:

 -clusterId <clusterId>
 -jarId <jarId>

both of these arguments are Spring bean names.  If you want to add new
configurations,  this application searches

$HOME/.haruhi/applicationContext.xml

where you can override existing bean definitions or define new ones.
```