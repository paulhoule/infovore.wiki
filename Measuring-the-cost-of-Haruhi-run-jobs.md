One issue with EMR is the cost,  so you have to be aware of the cost.

I see two strategies for measuring job cost.  One of them is to look at EC2's own accounting information,  the other one is to estimate the cost of the job based on "dead reckoning".  If we know the job ran for 3 hours and 20 minutes it's pretty fair we can multiply 4 hours by the sum of what we're paying for the machines per hour.  We might have some times,  however,  when we are aiming for 57 minutes so it does matter that we can determine the exact time Amazon gives.

= Direct Measurement

It seems like you have to configure an S3 bucket to receive detailed billing information:

https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/usage-reports.html#usage-reports-prereqs

It also seems that this information is updated several times a day,  not up to the minute,  so probably
we can't get a measurement of a job's cost right after the job runs,  which is really a bummer.  If all the instances in a job share the same tag,  we can certainly pick this data out of the GUI if not out of some API or out of the S3 files directly.  One issue is knowing what is already tagged for jobs (if they had the flow id as a tag that would be good because we use the flow id to refer to the tag.

Anyhow,  I am going to be looking at my reports next week to see if I can fix this.

= Estimation