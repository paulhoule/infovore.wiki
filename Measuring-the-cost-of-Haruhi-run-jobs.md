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

# Estimation

In the case of a simple situation where the cluster size doesn't change,  this is simple. Determine the number of hours,  determine the cost per hour and multiply.  While the cluster is running we can keep track of time and display a cost figure that updates every hour)

It would be nice if we could get exact numbers out of AWS such as the duration of the job and what the instance types cost.  We could build a cost table in,  but AWS changes the costs frequently and I don't want to work hard at keeping it up to date.

Getting the official duration of a cluster is probably not too hard.  There is a ClusterTimeLine object in the AWS SDK for Java that has the creation, ready and end dates of the cluster.  Probably the answer is creation-end,  although I've had a few jobs that never really started to spin up and claimed to bill zero hours.



