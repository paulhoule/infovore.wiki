## Setup
Haruhi contains a simple program that can tell you the cost of jobs you've run in AWS.  To you use it you need to do a few things.

### Enable Detailed Billing Reports

You need to configure Amazon to produce the "monthly cost allocation report" and deliver it into an S3 bucket:

http://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/useprogramaccess.html

This report will be automatically updated several times a day so don't expect results to be available immediately after you run a job.

### Run a haruhi job

To configure billing,  you will need to add a tag to your cost allocation report,  but to do that,  the tag has to exist.  Running a job with Haruhi will automatically place the `com.ontology2.jobFlowId` tag on resources associated with the job,  and will ensure that you see this choice when you follow the next step.

### Add our tracking tag to your billing reports

Instructions for this are here:

http://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/configurecostallocreport.html

The `com.ontology2.jobFlowId` will appear on your list of tags if you have recently run a Haruhi job.  Select it,  and the system will start recording tags for billing purposes.  Tags were not recorded below this step so you will not be able to see the job you ran in the step above or any other jobs prior to this point in time.

### Configure haruhi

In `$HOME\.haruhi\applicationContext.xml` you will need to configure your AWS credentials and the name of your bucket where you are storing your billing reports:

```
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans" 
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
    xmlns:context="http://www.springframework.org/schema/context"
     xmlns:c="http://www.springframework.org/schema/c"
     xmlns:p="http://www.springframework.org/schema/p"
    xsi:schemaLocation="http://www.springframework.org/schema/beans
         http://www.springframework.org/schema/beans/spring-beans-4.0.xsd
         http://www.springframework.org/schema/context
         http://www.springframework.org/schema/context/spring-context-4.0.xsd">
  <bean name="awsCredentials" class="com.amazonaws.auth.BasicAWSCredentials">
    <constructor-arg value="*userid*"/>
    <constructor-arg value="*secret*"/>
  </bean>
  <bean name="awsBillingBucket" class="java.lang.String">
    <constructor-arg value="*billing bucket*" />
  </bean>
</beans>
```

## Generating reports

You can now run reports with the greatest of ease:

```
$ haruhi run accountant
```

getting back a report that looks like

```
 j-2GX2DG6VE5J8C      0.03
 j-32W55MCLWOSMG      0.03
 j-340E7SY0R501Q     15.80
 j-2X8DDGUYQZEEO      0.03
  j-CRMI4JVKCLHM     15.80
 j-2UJ7P69805X8B      1.39
 j-3HOMQZYRXWVEA      1.39
  j-87JY5FJR3082      0.03
 j-2C8CDXG5ZSINW      1.39
```

where column one is a job id and the second column is total cost in dollars and cents.

### Future Possibilities

`accountant` is deliberately a minimal viable product,  so many improvements are possible.

Right now,  the system downloads a fresh copy of the cost allocation report whenever you run the `accountant` app.  My cost allocation reports are under 100k (uncompressed) for a reasonably active AWS account,  so this is OK.  If your cost allocation reports were much larger you'd benefit from a cache.

It would also be nice to add some information about the jobs (start time, size, duration, cluster arguments, etc.) and this could be joined in from the EMR system.

A typical job has several line items and it would be possible to break these down.

Amazon can also produce an hourly usage report with tags.  A ZIP-compressed hourly report for my account is about 2MB a month,  although it can certainly get much bigger.  If you add the cost of the line items matching a job in the hourly report it should match the cost allocation report.  It would be possible to guess at the job start and end with this,  and also to visualize the time history of a job's cost -- this isn't so interesting for simple cases,  where we start up a fixed size cluster and run it for a certain time,  but could be interesting if we were adding and removing machines from the cluster while it runs.
