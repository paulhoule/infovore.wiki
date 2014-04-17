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

-----

The first step I've taken towards this is making a snapshot of the EBS volume that contains a copy of :BaseKB Gold that is attached to the Torrent server.  We can attach this volume to whatever server we'll use to run the triple store.

The next step is to create an AMI that has the Open Source edition of Virtuoso installed.  I think I want to have the OS root and the Virtuoso software on an EBS volume,  but I want the Virtuoso data to go onto an SSD.  I'm not sure how feasible this in because of the details of the AMI creation process.  I may end up putting everything on the root filesystem (instance-backed storage) for the first try

After that we load the data into Virtuoso,  the last step is to make the AMI.  Looking at the [EBS-backed docs](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/creating-an-ami-ebs.html) and the [Instance Storage docs](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/creating-an-ami-instance-store.html#creating-ami-linux-instance) it may be difficult or impossible to use the first but the second ought to work.

If things go well with the load and we can do it in 5 hours,  AMI creation may the long and error prone operation.

----

Some more notes.  I want to run a 64 bit Ubuntu 14.04 in an instance.  That's fine.  We have a choice between paravirtualization (ami-7fe7fe16) and hvm (ami-1f958c76).  I hear the second performs better in most cases,  but the [R3 docs](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/r3-instances.html) tell us to use HVM. 

I set the system to allow port 8890 access from my DSL and wait for it to boot.  I attend to other things and find I can log in 30 minutes later.  Boot time shown in the syslog is 8 seconds,  but it must have taken more time than that to get the root partition loaded.  It looks like the root partition is 10GB so we can get another 70GB (presumably just enough to fit the "favorite subset" but no room for growth.  9% of the partition is free so hopefully we can build Virtuoso here.  I'm going to try building Virtuoso first because we might get a smaller and faster loading snapshot that way.

```
$ sudo parted /dev/xvda

(parted) print
Model: Xen Virtual Block Device (xvd)
Disk /dev/xvda: 10.7GB
Sector size (logical/physical): 512B/512B
Partition Table: gpt

Number  Start   End     Size    File system  Name  Flags
14      1049kB  5243kB  4194kB                     bios_grub
15      5243kB  116MB   111MB   fat32              boot
 1      116MB   10.7GB  10.6GB  ext4
```
we find out that /dev/xvda is only about 10GB and if we go looking we find

```
buntu@ip-10-95-179-220:~$ ls -l /dev/xvd*
brw-rw---- 1 root disk 202,  0 Apr 17 19:56 /dev/xvda
brw-rw---- 1 root disk 202,  1 Apr 17 19:06 /dev/xvda1
brw-rw---- 1 root disk 202, 14 Apr 17 19:06 /dev/xvda14
brw-rw---- 1 root disk 202, 15 Apr 17 19:06 /dev/xvda15
brw-rw---- 1 root disk 202, 16 Apr 17 19:06 /dev/xvdb
```

Focusing on installing Virtuoso,  let's try

```
sudo apt-get install git make
sudo apt-get install autoconf automake libtool
sudo apt-get install bison flex gperf
sudo apt-get install libssl-dev gawk


git clone git://github.com/openlink/virtuoso-opensource.git
cd virtuoso-opensource
git checkout -b stable/7
sh autogen.sh
./configure
make
sudo make install
```

Now the compiler barfs on us, [the ticket is written up at the virtuoso site](https://github.com/openlink/virtuoso-opensource/issues/160).

I'm going to try building it on my local VM with Ubuntu 13.10 to see if the problem is new.  The build worked!  It looks like `ami-d7dbc7be` is the right AMI to use so let's try it and see how it goes.

The build succeeds on AWS.

== What is to be done?

I'm leaving the machine on overnight (12 hrs * 0.35 $/hr = $4.20;  less than an hour of work at US minimum wage) and will tomorrow try to get Virtuoso up on it's feet and hopefully add it to the init system so it starts up on boot (can't test that without forming an image) and then freeze it and produce a base image that has Virtuoso installed.

After that,  I'll start one of them up,  try loading Virtuoso,  then snapshot it.  I've got a little fear that the standard snapshotting mechanism might not work,  but if it doesn't I can find another answer.
