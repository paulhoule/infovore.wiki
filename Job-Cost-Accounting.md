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

In `$HOME\.haruhi\applicationContext.xml` you will need the following:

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
    <constructor-arg value="*billing bucket" />
  </bean>
</beans>
```


