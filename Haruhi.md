Haruhi is a Java application for managing Hadoop jobs and Hadoop clusters.  It lets you submit a job to an existing cluster,  or to a temporarily provisioned cluster in Amazon Elastic Map Reduce.

To take a specific example,  I can run a task on my development cluster with

```
$ haruhi run job pse3 /input /output
```

and I can run the same task in Amazon EMR by typing

```
$ haruhi -clusterId largeAwsCluster run job pse3 s3://my-bucket/input s3://my-bucket/output
```

When Haruhi starts,  Spring looks for configuration in two places:  (i) an `applicationContext.xml` contained in the Haruhi jar,  and (ii) the file `$HOME\.haruhi\applicationContext.xml` if it exists.  Definitions in your local file will override.

If you wish to use Amazon Web Services you need only to configure your access credentials in your local `applicationContext.xml`

```
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
  xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:context="http://www.springframework.org/schema/context"
  xsi:schemaLocation="http://www.springframework.org/schema/beans
         http://www.springframework.org/schema/beans/spring-beans.xsd
         http://www.springframework.org/schema/context
         http://www.springframework.org/schema/context/spring-context.xsd">
   <bean name="awsCredentials" class="com.amazonaws.auth.BasicAWSCredentials">
        <constructor-arg value="access Key Id"/>
        <constructor-arg value="secret Access Key"/>
   </bean>
</beans>
```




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