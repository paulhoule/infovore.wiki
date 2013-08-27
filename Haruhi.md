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
$ haruhi run job localCmdCluster 2.0-SNAPSHOT/bakemono-2.0-SNAPSHOT-job.jar run freebaseRDFPrefilter /005percent.bz2 /005ntriplesB
```

```