Out of the box,  `haruhi` will run the `bakemono` JAR as packaged in a public EC2 bucket.

`haruhi` can run any other Hadoop application if you tell it where to find the JAR.  Here's how.  Haruhi looks for configuration information in

```
$HOME/.haruhi/applicationContext.xml
```

The contents of this will look like

```
[ec2-user@ip-10-196-30-248 infovore]$ less ~/.haruhi/applicationContext.xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:context="http://www.springframework.org/schema/context" xsi:schemaLocation="http://www.springframework.org/schema/beans              http://www.springframework.org/schema/beans/spring-beans.xsd                       http://www.springframework.org/schema/context                                http://www.springframework.org/schema/context/spring-context.xsd">
  <bean name="awsCredentials" class="com.amazonaws.auth.BasicAWSCredentials">
    <constructor-arg value="*aws key*"/>
    <constructor-arg value="*aws secret*"/>
  </bean>
  <bean name="awsSoftwareBucket" class="java.lang.String">
    <constructor-arg value="s3://myJarBucket/"/>
  </bean>
<bean name="myJar" class="com.ontology2.haruhi.MavenManagedJar">
  <property name="groupId" value="com.example" />
  <property name="artifactId" value="myJar" />
  <property name="version" value="1.0-SNAPSHOT" />
  <property name="classifier" value="job" />
</bean>
```

We're assuming that you're using Maven,  Gradle or something compatible to build your project,  so the system wants the maven coordinates for your JAR.  If you're running the JAR locally,  the system will find it in your local maven repository,  and if you're running it in S3,  it will expect to find the file installed in a bucket like so:

```
s3n://myJarBucket/myJar-1.0-SNAPSHOT-job.jar
```

If you're building your project with maven you can install it in S3 like so:

```
cd myJar
mvn install
s3cmd put target/myJar-1.0-SNAPSHOT-job.jar s3n://myJarBucket/
```

now you can just type

```
haruhi run job -clusterId smallAwsCluster -jarId myJar .. arguments for your hadoop job .. 
```

