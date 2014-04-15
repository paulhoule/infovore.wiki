People are asking for a distribution of :BaseKB that is pre-loaded into a triple store,  similar to the [Freebase distribution published by SindiceTech](http://www.sindicetech.com/freebase-distribution.html).

Here is some analysis of what is involved,  what costs are involved in creating it,  running it,  etc.  The goal here is not just to give you a fish,  but to teach you to fish.

A year or two ago I had a hard time loading large RDF databases into Virtuoso 6 on Amazon instances that were using EBS.  Today Virtuoso 7 is a stronger product,  and Amazon is also offering instance types with SSD storage.  I can load my [favorite subset](https://groups.google.com/forum/#!topic/infovore-basekb/m7FL5nqVDbI) of :BaseKB in four hours on my laptop which has four real cores,  32GB of RAM,  and a Samssung 720 Pro SSD.  There are [new instance types](https://aws.amazon.com/about-aws/whats-new/2014/04/10/r3-announcing-the-next-generation-of-amazon-ec2-memory-optimized-instances/?sc_ichannel=ha&sc_ipage=homepage&sc_icountry=en&sc_isegment=c&sc_iplace=hero1&sc_icampaigntype=product_launch&sc_icampaign=ha_en_EC2_IntroducingR3_2014_04&sc_icategory=compute_networking&sc_iproduct=ec2&sc_idetail=none&sc_icontent=default) on Amazon that have SSD storage and similar specs,  so I'm going to work from that experience.

The `r3.xlarge` has 4 CPU,  30.5 GB of RAM,  and 80 GB of SSD.  When I loaded my subset on the laptop,  the database file consumed 65GB,  so it certainly fits on this machine.  Let's say cloud overhead causes this to take 5 hours;  each costs 0.35 cents an hour to run,  so the cost of loading the data into a triple store could be $1.75.

The weekly batch costs $16 to run,  so possibly we can make a triple store distribution at little added cost.  I do know it will cost many times more than $1.75 to do it the first time!

Let's say overhead makes this distribution cost 70 GB to store,  and we are paying the S3 rate of 0.03 a month/GB,  it costs $2.10 a month to keep around,  which is not bad.  The distribution could be 7zipped to 25GB or less,  but loading time would suffer.

Moving the data from S3 to the SSDs would on startup would take a while.  It would take a while to move 70GB over a USB cable or your WiFi.  It could take 30-60 minutes to start an instance of this sort and get it up to steam,  and maybe even twice that.

Running cost for a day would be $8.40,  and for a month would be $256.  (Compared to $64 for four weeklies)You could get that down with reserved instance,  spot instances and the like.

Amazon offers many other SSD backed instances such as the m3, c3 and r3 series.  It would be nice to be able to "build once" and run in different instance sizes to meet varying workloads.  (Digital Ocean has a [competitive offering](https://www.digitalocean.com/pricing/) as well.)

The prospects at this point look good.