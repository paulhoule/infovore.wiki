# Overview

Haruhi is a Java application for managing Hadoop jobs and Hadoop clusters.  It lets you submit a job to an existing cluster,  or to a temporarily provisioned cluster in Amazon Elastic Map Reduce.  From the source code directory,  you can configure your shell for `haruhi` by writing

```
$ source haruhi/path.sh
```

Now I can run a task on my development cluster with

```
$ haruhi run job pse3 /input /output
```

(this works by running the local `hadoop` binary.)  I can run the same task in Amazon EMR by typing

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

Although the configuration can involve wordy XML,  it's as simple as that most of the time while keeping it possible (with no dev time on my part) to create your own custom configurations.  In the case of EMR,  for instance,  you have full access to the model objects describing your cluster,  so you are free to build out additional instance groups and populate them with spot instances.

# Usage

The following text was copied from the usage information of the Haruhi App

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

# Architecture, Requirements, Evolution

Haruhi is independent of Hadoop,  bakemono and the many dependencies that could come from those sources.

The HaruhiShell inherites from the CentipedeShell defined in the centipede framework and represents the most complex application made yet of the CentipedeShell;  in fact,  there is functionality in the HaruhiShell that ought to be backported to CentipedeShell and it all should be moved there,  firmed up and tested.

`JobApp` uses a `PeekingIterator` to eat dash-options from command lines,  and I like that as an approach to the `getopt` problem but there is an issue with that.

Some kind of input validation is necessary for large jobs run on AWS.  For instance,  the largeInstance provisions 13 machines at about 70 cents/hour.  Amazon rounds up to the next hour,  so if your job fails at initialization,  you get dinged $9,  which gets painful,  particularly when you could have made the same mistake for $0.075 with a single m1.small.

There are answers for this,  such as write shell scripts,  and "being careful" but it's just a matter of time before you fail a big job.  Some kind of validation system would make use of the system less stressful.

The most common problems,  by far,  are people entering the wrong name for the input file or pointing to an output file that preserves,  and a system that prevents this (even if imperfect) will save a lot of pain and $.

So far I have looked at three alternatives.

One of them is to submit a cheap 'probe' job that runs in a tiny AWS cluster that will validate the configuration,  then shuts down.  This insurance costs 7.5 cents and less than 10 minutes of wallclock time.  It may not work for Hadoop applications in general,  but we could add a `validate` action to Bakemono and organize Bakemono apps so this validation is possible.

Another one is to run the real validation step inside Haruhi (which means making it bakemono and hadoop dependent,  which I don't want but might accept)

A third is to simulate the validation step inside Haruhi.  If we had machine-readable `getopts()` that would let us identify input and output files,  for instance,  the problem would be solved.  Even something stupid based on regexes could eliminate 75-80% of the pain.  Metadata can be easily exported by having bakemono compile a special JAR with a `-client` classifier.

The last two have the advantage of interactive (few second) turnaround,  which makes developers more productive.

Right now all of the classes in Haruhi are organized into a single package.  if I decide to move things around into smaller packages,  this would break your Spring configuration files and I wouldn't want to do that to myself,  never mind you.  Perhaps this is a commitment to keep Haruhi small.

# Extensibility

Just as the HaruhiShell extends the CentipedeShell,  you can write your own shell that extends the HaruhiShell.  By writing Java classes and wiring them up through Spring,  you can define new cluster types,  commands,  etc.


