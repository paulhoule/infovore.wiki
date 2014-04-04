One issue with EMR is the cost,  so you have to be aware of the cost.

I see two strategies for measuring job cost.  One of them is to look at EC2's own accounting information,  the other one is to estimate the cost of the job based on "dead reckoning".  If we know the job ran for 3 hours and 20 minutes it's pretty fair we can multiply 4 hours by the sum of what we're paying for the machines per hour.  We might have some times,  however,  when we are aiming for 57 minutes so it does matter that we can determine the exact time Amazon gives.

# Direct Measurement

It seems like you have to configure an S3 bucket to receive detailed billing information:

https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/usage-reports.html#usage-reports-prereqs

It also seems that this information is updated several times a day,  not up to the minute,  so probably
we can't get a measurement of a job's cost right after the job runs,  which is really a bummer.  If all the instances in a job share the same tag,  we can certainly pick this data out of the GUI if not out of some API or out of the S3 files directly.  (These are zipped CSV files)

http://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/DetailedBillingReports.html#reportstagsresources

One issue is knowing what is already tagged for jobs (if they had the flow id as a tag that would be good because we use the flow id to refer to the tag.

Anyhow,  I am going to be looking at my reports next week to see if I can fix this.

So I've been looking at the reports and here is the simple take.  Right now I am NOT putting a tag on clusters,  with the result that the story is harder to piece together.

What I notice is that a job results in two kinds of billing events.

I am looking at the "aws-billing-detailed-line-items-with-resources-and-tags" and see two kinds of line items associated with jobs.  I'm looking at it in Excel right now so I'm going to explain it with Excel speak.  (This isn't such a great idea -- Excel sees some identification numbers and treats them as floating point,  which is wrong).  Anyway,  in field $F there the name of an Amazon service spelled out.  One record is for the management fee for Amazon EMR and has "Amazon Elastic MapReduce" and the other record(s) are for "Amazon Elastic Compute Cloud".  The first kind of record has something like 

```
arn:aws:elasticmapreduce:us-east-1:741501118166:cluster/j-2VDKNKHQU8M9
```

in the $T field,  which contains the cluster id that we want to know because we can cross-reference it against other things.  Note that this fee is charged for both the master node and also for the slave nodes that actually do the work.  We are charged separately for the cost of running the nodes in EC2,  and each node gets its own line item.

Well,  to get measured costs,  we need to assign some kind of tag to the job.  I thought we were assigning a tag in Haruhi but now I look at the code and it seems like we aren't.  If we assigned a GUID to the job and if the GUID showed up in both the EMR line items and in the EC2 line items we should be able to correlate them.

Also,  here are observations as to time history.

First,  AMZN gave me one 'big' ZIP file for the whole month of billing.  AMZN had this data somewhere in this system already,  so the reports cover the part of the month BEFORE I asked for detailed billing.  (Kinda makes sense,  in case of a dispute they need the detailed report.)  The detailed report with tags consumes about 3MB for a month (it's the 30th of March) for my system that involves 4 machines that run all the time,  3 or so machines that I fire up when I need to use them for R and D and perhaps two big EMR jobs a month as well as maybe 20 tiny EMR jobs.

Also,  I downloaded the accounting file while I had a job running and found that the latest job wasn't represented in the file (the job ran for 1.75 hrs or so) so you can't expect to get instant results from this.

Going through a few cycles,  I come to the conclusion that AWS writes only the tags to the billng log that you've enabled to see in the report,  so enabling a new tag in the report won't show you that tag from jobs you ran yesterday.  If you enable the report and wait to get a new report you won't see the columns for the new tags to appear until you actually run a job that has the tag.

Now AWS automatically puts a tag called `aws:elasticmapreduce:job-flow-id` on the line items for the instances associated with an EMR job.  However there is at least one more line item that appears for the EMR mangement cost which is not so tagged.  We could pick this one up by looking in the resource ID field,  which contains the job-flow-id in it,  or we could just tag it all and that's what we do.

# Estimation

In the case of a simple situation where the cluster size doesn't change,  this is simple. Determine the number of hours,  determine the cost per hour and multiply.  While the cluster is running we can keep track of time and display a cost figure that updates every hour)

It would be nice if we could get exact numbers out of AWS such as the duration of the job and what the instance types cost.  We could build a cost table in,  but AWS changes the costs frequently and I don't want to work hard at keeping it up to date.

Getting the official duration of a cluster is probably not too hard.  There is a ClusterTimeLine object in the AWS SDK for Java that has the creation, ready and end dates of the cluster.  Probably the answer is creation-end,  although I've had a few jobs that never really started to spin up and claimed to bill zero hours.
