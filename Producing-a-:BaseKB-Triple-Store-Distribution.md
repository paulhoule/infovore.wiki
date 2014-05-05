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
sudo apt-get install -y git make autoconf automake libtool bison flex gperf libssl-dev gawk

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

## What is to be done?

I'm leaving the machine on overnight (12 hrs * 0.35 $/hr = $4.20;  less than an hour of work at US minimum wage) and will tomorrow try to get Virtuoso up on it's feet and hopefully add it to the init system so it starts up on boot (can't test that without forming an image) and then freeze it and produce a base image that has Virtuoso installed.

After that,  I'll start one of them up,  try loading Virtuoso,  then snapshot it.  I've got a little fear that the standard snapshotting mechanism might not work,  but if it doesn't I can find another answer.

## Next morning

I started with the init script that mox601 supplies here

http://boards.openlinksw.com/phpBB3/viewtopic.php?f=12&t=961#p3000

I fixed a few things,  the most outrageous of which was that that init script will have virtuoso running as `root`.  Given that this is a single-service machine,  I felt OK running virtuoso as `ubuntu`.  Another minus is that the script needs a hard-coded username and password for shutdown,  and I'm currently setting it to the default "dba/dba",  so if you change the password the shutdown you'll need to edit the shutdown script if you expect it to work.  It ought to be possible to have a dedicated account for this purpose (created by an ISQL script so you can set it up again after nuking the database,  but I'm not worrying about it now because shutting this machine down will mean losing all your data anyway.

The following init script is installed at `/etc/init.d/virtuoso`,

```
#!/bin/sh
PATH=/usr/local/sbin:/usr/local/bin:/sbin:/bin:/usr/sbin:/usr/bin
TOPDIR="/usr/local/virtuoso-opensource"
DAEMON=$TOPDIR/bin/virtuoso-t
CONFIG_DIR="/usr/local/virtuoso-opensource/var/lib/virtuoso/db/"
ISQL_BIN=$TOPDIR/bin/isql
# [path to virtuoso-t, starting from virtuoso.ini directory]
EXEC_STRING="../../../../bin/virtuoso-t"
PARAMETERS="+configfile /usr/local/virtuoso-opensource/var/lib/virtuoso/db/virtuoso.ini"

NAME=virtuoso
DESC="OpenLink Virtuoso Opensource"
RUNAS=ubuntu
DB_USER=dba
DB_PASSWORD=dba

test -x $DAEMON || exit 0

set -e

case "$1" in
start)
echo -n "Starting $DESC: $NAME "
# I cd to that directory so the logfiles are written there
cd $CONFIG_DIR
# PARAMETERS could be omitted
sudo -u $RUNAS $EXEC_STRING $PARAMETERS
echo "."
;;
stop)
echo -n "Stopping $DESC: $NAME "
sudo $ISQL_BIN localhost:1111 $DB_USER $DB_PASSWORD -K
echo "."
;;
*)
N=/etc/init.d/$NAME
# echo "Usage: $N {start|stop|restart|reload|force-reload}" >&2
echo "Usage: $N {start|stop|restart|force-reload}" >&2
exit 1
;;
esac

exit 0
```
For the virtuoso.ini,  I set

```I
NumberOfBuffers          = 2720000
MaxDirtyBuffers          = 2000000
```

(the perfect version sets this based on machine size) and then I eliminate the timeouts for SPARQL endpoints and increase the MaxRows (I haven't had good luck getting millions of rows back so I set it to something modest.)

```
ResultSetMaxRows                = 100000
MaxQueryCostEstimationTime      = 0     ; in seconds
MaxQueryExecutionTime           = 0     ; in seconds
```

for the good of bulk loading,  I also set

```
DirsAllowed = /mnt,.,/usr/local/virtuoso-opensource/share/virtuoso/vad
```

My plan is to mount an EBS volume that has the turtle files somewhere under /mnt and when doing a real data load,  mount an instance volume on top of /usr/local/virtuoso-opensource/var/lib/virtuoso/db.

At this point,  I want to make an AMI out of this system so I have the software ready to go.

To make a long story short,  I went through the process to create a new [instance store AMI](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/creating-an-ami-instance-store.html) and produced an AMI.  The AMI doesn't boot and at the moment I don't have an explanation why.

The more I look at it,  however,  the less I like the idea of an instance store AMI.  It appears,  for instance,  that it will only snapshot the root volume and also that it wants to write the image file onto a disk and then split it,  compress it and such,  so there would not be enough room on a machine with 80GB of storage to pack up the contents the way that the system wants to.  I experienced plenty of bad smells such as complaints that the image building process would break software updates because it strips away all cryptographic keys,  many details that you're supposed to get right so that it will boot properly,  etc.

I am leaning now towards using EBS AMIs.  The plan I am thinking of is like this:

(1) Create a base AMI that has all the AMI-specific stuff installed
(2) Create a Virtuso AMI that has Virtuoso installed
(3) Point Virtuoso at the SSD and do the big load
(4) Copy the conents of the SSD to an EBS disk
(5) Point Virtuoso at the EBS disk
(6) Snapshot the machine

Now when you restore that snapshot,  the machine ought to come up in one step,  although it may take a while to duplicate the EBS volume.  Performance will probably not be as good as running off the SSD,  but queries should not be as demanding as the load,  so it may be "good enough".  The cost of the EBS volume would be $3.80 a month or so,  which is the cost of running the machine for ten hours.

A next step up from this would be to copy the data from the EBS volume to the SSD when the machine boots.  This would be easy to do but it would take a while.  A slick version of this could read the user data for the instance and operate in either mode.  I might think of moving up to the next sized instance to get faster networking.

Another possibility is to create a base AMI that looks to the user data and then downloads the database file itself out of S3.  This gets the data on SSD without a double-copy but the first thing is to make something that works.

# Try 2

This time is plan is to make an EBS-backed system.  The latest 13.10 Ubuntu at this point is `ami-2525264c`.  I have it running now Let's be tidy and leave the source code distribution at `src/virtuoso-opensource`.  I add this to the .bashrc to put command-line functions on my fingertips:

```
export PATH=/usr/local/virtuoso-opensource/bin:$PATH
```

Now you can log into the "ubuntu" account and access the database with the SQL monitor:

```
$ isql
OpenLink Interactive SQL (Virtuoso), version 0.9849b.
Type HELP; for help and EXIT; to exit.
SQL>
```

You can also access the http interface like so

```
http://public_ip_address:8890/conductor
```

from outside the Amazon cloud and

```
http://private_ip_address:8890/conductor
```

from inside.

So let's talk about security and the lack thereof.  Right now this system is starting out with the default `dba/dba` password to log into Virtuoso.  Thus anybody can access your database unless you lock it down.  I set up the security rules for my own instance so only my office IP can connect to port 8890.  You can also change the password in the usual way,  but this breaks the init script which needs Virtuoso log credentials to shut the server down.  (There ought to be a ticket for that)

Virtuoso is installed at `/usr/local/virtuoso-opensource/`.  I remember to edit the config file at `/usr/local/virtuoso-opensource/var/lib/virtuoso/db/virtuoso.ini`.

Virtuoso starts when the system boots because I ran

```
sudo update-rc.d virtuoso defaults
```

If the passwords match you can stop the server like

```
sudo service stop virtuoso
```

and then start it again with

```
sudo service start virtuoso
```

So far so good.  I'm going to shut the machine down now and create an EBS AMI.  I use the web interface,  to make sure I have access to the Instance Storage,  I click "Add New Volume" and map "Instance Store 0" to /dev/sdb.  Then I wait for the snapshot to arrive.

== Switching over to the SSD drive

We shut down the server,  move the `var` directory sideways,  create and mount the SSD filesystem, copy the var files and restart

```
sudo service virtuoso stop
cd /usr/local/virtuoso-opensource/
sudo mv var var.orig
sudo mkdir var
sudo parted /dev/xvdb
sudo mkfs.ext4 /dev/xvdb
sudo mount /dev/xvdb var
sudo cp -r var.orig/* var
sudo chown -R ubuntu var
sudo service virtuoso start
```

Now Virtuoso is running on SSD.  Next step is to mount the volume that has the data files.  This is attached as `/dev/sdp`.  (Triple store drives work up from the beginning,  other drives work down from the end.)

```
sudo mkdir /mnt/data
mount /dev/sdp1 /mnt/data
sudo mount /dev/xvdp1 /mnt/data
```

Now we just do the load

```
isql
ld_dir('/mnt/data/sieved/a/','*.gz','http://basekb.com/graph/BaseKB');
ld_dir('/mnt/data/sieved/literals','*.gz','http://basekb.com/graph/BaseKB');
ld_dir('/mnt/data/sieved/links','*.gz','http://basekb.com/graph/BaseKB');
ld_dir('/mnt/data/sieved/label','*.gz','http://basekb.com/graph/BaseKB');
ld_dir('/mnt/data/sieved/key','*.gz','http://basekb.com/graph/BaseKB');
rdf_loader_run()
```

In the V6 era I used to run as many rdf_loader_run()(s) in parallel as I could.  Now I see that one instance is consuming 250% or so of CPU so now this process causes multiple threads to run and I don't know what the optimal numbers.  It's true now we're not taking full advantage of the CPU on this machine.  I start a second "rdf_loader_run" and it runs at 399% utilization,  which looks like peak.

I came back in 2 hours or so and found that the load seems to be done according to the SQL monitor but that the database is still working very hard.  After observing this for maybe 15 minutes,  the system seems to quiet down.

![cpu history](https://raw.githubusercontent.com/paulhoule/images/master/CpuForVirtuosoLoad.PNG)

## Loading :SubjectiveEye3D

```
sudo mkdir /mnt/data/local
cd /mnt/data/local
wget https://subjective-eye.s3.amazonaws.com/0.9/subjectiveEye3D/part-r-00000.gz
isql
 ld_dir('/mnt/data/local','*.gz','http://basekb.com/graph/BaseKB');
```

## Ooops...

I found out at this point that I screwed up an important URI and I have to fix it.  So I'll throw this one away,  write a script to handle this job and try it again another day.

# RDFeasy

I made another repository to hold the scripts that are packaged to manage the distribution

https://github.com/paulhoule/RDFeasy

These scripts are installed at ~ubuntu/RDFeasy.  Because I don't want to leak my Github credentials,  I edit the files on my local machine and then send them to the server that I test them on as I make changes.

I have the basic scripts done now and I have the process running and the last critical piece left is something that knows when the load is done.  I wrote a `still_loading` script that checks the queue,  but I also want to see inactivity before I say we are out of the woods.  The load average looks hot during the load

```
$ cat /proc/loadavg
2.37 1.95 1.95 5/163 3051
```

I like load average because it is averaged over some long time so we know if load average is low the system has been quiet for an extended time.  Note the $1, $2 and $3 fields are averaged over 1, 5 and 15 minutes.

I think we'd get OK results with a script like

```
awk '{print ($1>0.05) ? 1 : 0}' < /proc/loadavg
```

so we pack that up as still_thinking.  The script `still_active` checks that the system is either loading or active and writes `1` to zero out if it is unsafe to shutdown.  You can check this by hand,  but it is also good for a programmatic check running inside or outside the system.

You can do what you want,  but when I am working on anything that is going into an AMI,  I want to avoid keeping any credentials or passwords for services outside the server inside the server.  If we want to fully automate the process of creating an AMI (a worthy goal) the executive function needs to have a point-of-residence outside of the Virtuoso instance.  That could go into Haruhi.  If it's done that way,  any time that we need to do an AWS API call to change configuration,  it would be done outside the machine.

The chink I see in that armor is that it would be reasonable for somebody (maybe even us) to load content from S3.  This could be moved with s3cmd onto an EBS disk created by the process,  or possibly using spare space on a SSD.

## Packaging

OK,  now we need a ~75GB EBS volume to keep the data on so we create and attach.

```
  sudo mkfs.ext4 /dev/xvdf
  sudo mkdir /mnt/database
  sudo mount /dev/xvdf /mnt/database
  sudo chown -R ubuntu /mnt/database
  sudo service virtuoso stop
  time cp -r /usr/local/virtuoso-opensource/var/* /mnt/database
  sudo service virtuoso start
```

the database boots up and answers queries so let's shut the database down and snapshot

```
  sudo service virtuoso stop
```

We also want to add something to the fstab so the new drive works

```
sudo su
echo "/dev/xvdf /usr/local/virtuoso-opensource/var/ auto defaults,noatime 0 3" >> /etc/fstab
```

Note that it took about one hour to copy the data from SSD to EBS and it will probably be similar going back

```
sudo mkfs.ext4 /dev/xvdb
sudo mount /dev/xvdb /mnt/database
sudo chown -R ubuntu /mnt/database
time cp -r /usr/local/virtuoso-opensource/var/* /mnt/database
```

The copy back took 18 minutes once when I did it on the r3.xlarge and an hour when I did it on the r3.xlarge.  It could be I got lucky once and unlucky the other.  I smashed my last database because I ran out of disk running a (simple but hard) query,  and the fact that my database took up 90% of the disk maybe meant I need more headroom,  so I've upgraded to the r3.2xlarge.  I have it stacked and I'm about ready to run Virtuoso

I submit the query of doom with `isql`.

```
sparql select ?s count(?s) as ?cnt { ?s ?p ?o .} group by ?s order by desc(?cnt) limit 10;
```

and now I watch the virtuoso-temp.db file swell in size to more than 8GB.  Virtuoso is often running the system around 300% of CPU and I am seeing SSD I/O is bursty up to 50% busy.  (If we have to delete stuff,  shouldn't we enable TRIM on the SSD?)

The query finished in 1600 seconds and the temp database expanded in size up to 13GB.  If you want to be paranoid,  let's say the temp database could be up to 1/3 of the size of the real database,  we shouldn't fill the disk more than 75%.  We could drop the `reserved-blocks-percentage` for the filesystem to zero since nothing runs as root on this partition,  thus free up a little space.  It looks like there is an option for TRIM support in mkfs.ext4 but this only affects the actual filesystem construction process.  It looks like supplying 'discard' to mount is a different business.

Looking through [my old notes](http://basekb.com/docs/virtuoso.php),  I also see that I used to crank up the `MaxCheckpointRemap` to a high number and found this was essential in Virtuoso 6.  I'm wondering if this may help with the odd problem I'm experiencing that the system has a high CPU load for along time after the load is officially complete.

Some more thoughts about optimization.  Since an SSD volume is ephemeral and will go away if this instance is destroyed,  we could live dangerously and choose mount options and Virtuoso options that are focused on performance more than durability (if the power goes out we are dead) so according to [this article](http://blog.loxal.net/2009/04/tuning-ext4-for-performance-with.html) we should add the option values

```
noatime
data=writeback
barrier=0
noatime
commit=60      // something longer than the 5 which is usually used
nouser_xattr
```

Tomorrow let's work out what we can do from the Virtuoso side.  An oh yeah,  here are the things that come up when you run the 'top 10' query for subjects.

```
http://rdf.basekb.com/ns/m.02lx2r                                                 677802
http://rdf.basekb.com/ns/m.0bnv1wf                                                375346
http://rdf.basekb.com/ns/m.02hrh1q                                                364886
http://rdf.basekb.com/ns/m.0290ngj                                                297244
http://rdf.basekb.com/ns/m.0bnv1sz                                                279784
http://rdf.basekb.com/ns/m.092s60c                                                274434
http://rdf.basekb.com/ns/m.08mbj32                                                273731
http://rdf.basekb.com/ns/m.08mbj5d                                                266589
http://rdf.basekb.com/ns/m.08vh4w5                                                210193
http://rdf.basekb.com/ns/m.02jbfk                                                 193498
```

= Same load,  bigger machine

To see if we can get some more headroom,  let's try scaling up to a bigger machine.  I make optimizations aimed at the file system and virtuoso.  It all goes great for a while,  I have three rdf_loaders_run() running,  and almost 800% CPU consumption (great!) and then the three loaders completed,  then it runs for a few minutes at 200% CPU,  I do status(),  there is nothing running except for status(),  then I note CPU consumption went to 0%,  then I can't do status() because the Virtuoso endpoints at 1111 and 8890 are both dead although the process is still there.  Probably the normal shutdown script won't work,  so I guess it's killing time,  let's try for the hell of hit

```
sudo kill -HUP 2222
18:38:17 Server received signal 1
sudo kill 2222
18:40:37 Server received signal 15
```

that strikes me as a little insubordinate,  so I go for the kill -9 and I see it in the list as a <defunct> process with condition Zsl.

I restart Virtuoso and find the crash recovery is working.

```
18:43:41 built-in procedure "repl_undot_name" overruled by the RDBMS
18:43:41 Roll forward started
18:43:45     1000 transactions, 6108644 bytes replayed (0 %)
18:43:50     2000 transactions, 14046528 bytes replayed (1 %)
18:43:56     3000 transactions, 21912513 bytes replayed (1 %)
18:44:01     4000 transactions, 29616737 bytes replayed (2 %)
...
18:58:02     162000 transactions, 1232570069 bytes replayed (98 %)
18:58:07     163000 transactions, 1239725652 bytes replayed (99 %)
18:58:12     163936 transactions, 1246404042 bytes replayed (100 %)
18:58:12 Roll forward complete
18:58:21 Checkpoint started
18:58:21 Checkpoint finished, log reused
```

Note we have huge files,  one at 60G,  but the real trouble is that

```
sparql select count(*) {?s ?p ?o . }
```

gives just 5764 triples,  which is what is in an 'empty' Virtuoso server.  We wound up with an empty database so this was a complete failure.

One of the ideas of the last load was to make checkpoints few (and presumably big.)  An alternate approach is to make the checkpoints frequent so that they don't become big enough to have problems.  The checkpoints will compete with the other tasks,  but perhaps that won't be a problem.

I set the checkpoint to a minute and ran it again and got even worse results.  One file had an error in the status table that said the transaction had been rolled back.  At that point I think a script could go through a list and re-load the files that failed.  Then I go upstairs to brush my teeth and come back to see the Virtuoso process is dead and it wailed in pain as it died

```
19:38:48 * Monitor: System is under high load. Adding cluster nodes or using more replicated copies may needed
19:38:18 Free blob page refd start = 1353215 L=1353215
19:38:18 Blob starting L=1353215 inconsistent before delete.  Not deleted
19:38:48 * Monitor: System is under high load. Adding cluster nodes or using more replicated copies may needed
19:41:28 ../../../../bin/virtuoso-t() [0x8bf48a]
19:41:28 ../../../../bin/virtuoso-t() [0x8bf4e8]
19:41:28 ../../../../bin/virtuoso-t() [0x475ab2]
19:41:28 ../../../../bin/virtuoso-t() [0x47a28f]
19:41:28 ../../../../bin/virtuoso-t() [0x517fa0]
19:41:28 ../../../../bin/virtuoso-t() [0x80c3bd]
19:41:28 ../../../../bin/virtuoso-t() [0x810bd1]
19:41:28 ../../../../bin/virtuoso-t() [0x628fa3]
19:41:28 ../../../../bin/virtuoso-t() [0x629c25]
19:41:28 ../../../../bin/virtuoso-t() [0x5c3c67]
19:41:28 ../../../../bin/virtuoso-t() [0x5dd8f9]
19:41:28 ../../../../bin/virtuoso-t(insert_node_input+0x5d) [0x5c3f1d]
19:41:28 ../../../../bin/virtuoso-t() [0x59a613]
19:41:28 ../../../../bin/virtuoso-t() [0x59a6f9]
19:41:28 ../../../../bin/virtuoso-t() [0x599295]
19:41:28 ../../../../bin/virtuoso-t() [0x5c15a0]
19:41:28 ../../../../bin/virtuoso-t() [0x5cb9da]
19:41:28 ../../../../bin/virtuoso-t() [0x6504b1]
19:41:28 ../../../../bin/virtuoso-t() [0x6518c2]
19:41:28 ../../../../bin/virtuoso-t() [0x593908]
19:41:28 ../../../../bin/virtuoso-t() [0x59bd27]
19:41:28 ../../../../bin/virtuoso-t() [0x5c1662]
19:41:28 ../../../../bin/virtuoso-t() [0x5cb9da]
19:41:28 ../../../../bin/virtuoso-t() [0x4150bb]
19:41:28 ../../../../bin/virtuoso-t() [0x4155b8]
19:41:28 ../../../../bin/virtuoso-t() [0x8c74fc]
19:41:28 /lib/x86_64-linux-gnu/libpthread.so.0(+0x7f6e) [0x7fe8be819f6e]
19:41:28 /lib/x86_64-linux-gnu/libc.so.6(clone+0x6d) [0x7fe8be03c9cd]
19:41:28 GPF: disk.c:1046 buffer not in the hash of the would be space of residence
```

This is not so good.  I wonder how it is I seem to have a much easier time with my laptop.  Another obvious thing to try is a lower concurrency version just hoping we can reduce the error rate enough that jobs can be done most of the time.  Another obvious thing is to look at BigData.

Ok,  I did it again with 5 min between checkpoints and one single `rdf_loader_run()`;  it seems that the single bulk loader instance increased concurrency because eventually I saw CPU in the 700% range,  so there is no point in running more than one in Virtuoso 7.

We got into the state where the load was officially done but the CPU consumption was around 200%.  I tried running `status()` and guess what...  at that point Virtuoso CPU consumption went to 0% and then I couldn't get any queries to work.  So it looks like I broke it again.  Let's try something else tomorrow.

----

Today I'm feeling conservative and seeing that CPU is the bottleneck here,  not I/O,  I decide to back off all of those heavy customizations aimed at increasing I/O efficiency.  I also don't see any evidence that the system is accumulating large numbers of "double-copied" pages,  so I'm not cranking up that number.  On top of
the current base (all this will go into the next base) I do

```
git clone https://github.com/paulhoule/RDFeasy.git
sudo apt-get -y install atop
echo >> .bashrc
echo 'source $HOME/RDFeasy/lib/myBashRc' >> .bashrc
```

to install the tools,  then I mount the /dev/sdp filesystem from the console,  then I mount it

```
mkdir /mnt/data
sudo mount /dev/xvdp1 /mnt/data
```

then

```
initialize_ssd
schedule_small_load
rdf_loader_run
```

Now the plan is to let it run (just one rdf_loader_run) until the load list is empty and the 5-min load average drops below 0.1 and whatever I do,  I do not run `status()`.  I'll shut the database down with

```
sudo service 
```

once I got the machine started I realized I had not raised the RAM limit but I know we are staying CPU bound almost all the time,  so I don't think we're running out of buffers.

Ok,  after a few hours I try a few things.  I try `CHECKPOINT` and that completes in 7 seconds and the machine keeps barreling alone.

I was impatient enough to try status() and I got another 'crash';  in this case note what happens is that you can no longer run queries through isql or port 8890.  The server process is still there,  it just is no longer responsive.

Here's another plan.  Let's nuke the database,  reload,  and this time try shutting down after the load is done but the CPU is still high.  Let's see what happens.

Ok,  I shut Virtuoso down a few minutes after the load stopped,  then restarted it.  Shutdown took maybe a minute,  but then when I restarted I did

```
sparql select count(*) { ?s ?p ?o . };
```

and got back the answer

```
776100175
```

this is as expected.  So let's say that this is the procedure.  Note that I'm seeing a Virtuoso db that is 52 GB,  less than I've seen at other times.  Note after the reboot Virtuoso is not consuming CPU so it doesn't seem to be completing unfinished work from whatever it was doing before.

Let's be super-conservative and allocate 85GB for the EBS volume.  I go to the console to create the volume,  mount on /xvdf/.

== Next steps

I'd feel more comfortable about the different sized database issue if I knew what was going on,  but it's very possible that the size of a database is sensitive to it's loading history.  If I'm putting a product up it's going to be a free alpha test loader to send over to the OpenLink people so they can reproduce my 'irreproducable' bugs.

Think about other things,  work on business development,  if I'm going to do anything in this area it is improve the automation by backporting the RDFeasy directory and other configuration changes back into the base image.  With that done I can ship out an AMI and instructions on how to break it over the wall to upstream.

== Shrinking the problem

The goal now is to create an AMI that demonstrates the strange behavior (CPU runs long after load is 'complete')  This shouldn't be too hard.

Here is what I did.  I created a new base AMI that adds the RDFEasy directory,  atop and such.  I started an r3.large. I created a `schedule_tiny_load` script which contains

```
cd /mnt/data/sieved

schedule_load_basekb a
schedule_load_basekb key
schedule_load_basekb label
```

and I mounted the EBS volume with the RDF data files.  My belief is that there is some set of files I can run,  other than the complete set,  which will trigger the problem.  Here are a couple of possibilities

1. This always happens (but doesn't get noticed when the data is small)
2. This happens when the number of triples (or size of data) hits a threshold
3. There is some particular file that contains toxic data that causes the problem.

I don't believe (1) because I've never noticed this behavior when I was loading the 'a' file.  To search for (2) a logical approach is to do a binary search,  which ought to find the threshold in 3 steps.  It might be interesting to do a run loading only the threshold file since there is some possibility that's a toxic file.

I just did the experiment,  ran that set,  and found that VOS was running about 200% of CPU after those three files completed loading.

Now I believe the "toxic file" hypothesis,  because I think what's happening is that the system is doing full text indexing in the background.  This explains all of the observations such as CPU running forever,  database size increasing and such.

I predict then that text-heavy files such as key or label will provoke the "problem" but that it won't be provoked by files like a or links that have nothing linkable in them.

I want to test this idea by disabling full text search and seeing if the phenomenon stops.  The FT index stuff is documented here:

http://docs.openlinksw.com/virtuoso/sparqlextensions.html

And if I look at the rules table

```
select * from rdf_obj_ft_rules;
```

I see that the system is configured to index all triples.  I can just turn this off and the problem goes away.  I try to provoke the "status()" bug.  The first time I try it takes a while and I thought maybe I killed it,  but it comes back in a few seconds.  The second time I call it I get back what's below.  The interesting thing is I've seen that IER INTERNAL thing the last time status() worked before.

```
OpenLink Virtuoso  Server
Version 07.10.3208-pthreads for Linux as of Apr 18 2014
Started on: 2014-04-28 19:30 GMT+0

Database Status:
  File size 0, 5453568 pages, 1574714 free.
  2720000 buffers, 2703681 used, 1341179 dirty 0 wired down, repl age 10629179 0 w. io 1 w/crsr.
  Disk Usage: 339516 reads avg 0 msec, 0% r 0% w last  194 s, 4992145 writes flush      64.82 MB,
    1981 read ahead, batch = 121.  Autocompact 3262926 in 2387654 out, 26% saved col ac: 288980 in 29% saved.
Gate:  238 2nd in reads, 0 gate write waits, 0 in while read 0 busy scrap.
Log = /usr/local/virtuoso-opensource/var/lib/virtuoso/db/virtuoso.trx, 4815043721 bytes
1860 pages have been changed since last backup (in checkpoint state)
Current backup timestamp: 0x0000-0x00-0x00
Last backup date: unknown
Clients: 286 connects, max 2 concurrent
RPC: 1148 calls, -198 pending, 1 max until now, 0 queued, 259 burst reads (22%), 0 second 2M large, 906M max
Checkpoint Remap 38 pages, 0 mapped back. 0 s atomic time.
    DB master 5453568 total 1574710 free 38 remap 1 mapped back
   temp  256 total 250 free

Lock Status: 0 deadlocks of which 0 2r1w, 0 waits,
   Currently 2 threads running 0 threads waiting 0 threads in vdb.
Pending:
  1512451: IEP INTERNAL
  1512452: IEP INTERNAL
  1512453: IEP INTERNAL
  1512454: IEP INTERNAL
  5236997: IER INTERNAL
      21: IER INTERNAL
      86: IER INTERNAL
      55: IER INTERNAL
  5408775: IER INTERNAL
      26: IER INTERNAL
  5077515: IER INTERNAL
      3: IER INTERNAL
  5078543: IER INTERNAL
      0: IER INTERNAL
  2883344: IER INTERNAL
      87: IER INTERNAL
  1219344: IER INTERNAL
      27: IER INTERNAL
  5124626: IER INTERNAL
      0: IER INTERNAL
      22: IER INTERNAL
  2303250: IER INTERNAL
      33: IER INTERNAL
  5199892: IER INTERNAL
      4: IER INTERNAL
  5120023: IER INTERNAL
      69: IER INTERNAL
  1602585: IER INTERNAL
      113: IER INTERNAL
  5200923: IER INTERNAL
      67: IER INTERNAL
  5077025: IER INTERNAL
      5: IER INTERNAL
  5118241: IER INTERNAL
      30: IER INTERNAL
  5117217: IER INTERNAL
      65: IER INTERNAL
      134: IER INTERNAL
  5066274: IER INTERNAL
      8: IER INTERNAL
  5127971: IER INTERNAL
      53: IER INTERNAL
  1767971: IER INTERNAL
      6: IER INTERNAL
  5243939: IER INTERNAL
      5: IER INTERNAL
  5263399: IER INTERNAL
      51: IER INTERNAL
  2752039: IER INTERNAL
      113: IER INTERNAL
  1920296: IER INTERNAL
      58: IER INTERNAL
  4762413: IER INTERNAL
      70: IER INTERNAL
  4180014: IER INTERNAL
      108: IER INTERNAL
  5452343: IER INTERNAL
      0: IER INTERNAL
  5148219: IER INTERNAL
      0: IER INTERNAL
  5077567: IER INTERNAL
      9: IER INTERNAL
  5145664: IER INTERNAL
      90: IER INTERNAL
  5232192: IER INTERNAL
      3: IER INTERNAL
  1954627: IER INTERNAL
      80: IER INTERNAL
  5187653: IER INTERNAL
      4: IER INTERNAL
  835141: IER INTERNAL
      44: IER INTERNAL
  1954632: IER INTERNAL
      69: IER INTERNAL
  4623692: IER INTERNAL
      34: IER INTERNAL
  4604494: IER INTERNAL
      31: IER INTERNAL
  1954639: IER INTERNAL
      52: IER INTERNAL
  2347858: IER INTERNAL
      2: IER INTERNAL
  5066580: IER INTERNAL
      3: IER INTERNAL
  3348312: IER INTERNAL
      6: IER INTERNAL
  1954661: IER INTERNAL
      37: IER INTERNAL
  1954662: IER INTERNAL
      22: IER INTERNAL
  5277032: IER INTERNAL
      72: IER INTERNAL
  2020458: IER INTERNAL
      7: IER INTERNAL
  1102961: IER INTERNAL
      50: IER INTERNAL
  2347889: IER INTERNAL
      0: IER INTERNAL
  1507445: IER INTERNAL
      7: IER INTERNAL
  1616504: IER INTERNAL
      0: IER INTERNAL
      62: IER INTERNAL
  5267065: IER INTERNAL
      16: IER INTERNAL
  1507452: IER INTERNAL
      54: IER INTERNAL
  5235333: IER INTERNAL
      65: IER INTERNAL
  5089926: IER INTERNAL
      12: IER INTERNAL
  2752136: IER INTERNAL
      31: IER INTERNAL
  1836424: IER INTERNAL
      58: IER INTERNAL
  5248651: IER INTERNAL
      82: IER INTERNAL
  2568587: IER INTERNAL
      186: IER INTERNAL
  5248655: IER INTERNAL
      11: IER INTERNAL
  4604565: IER INTERNAL
      29: IER INTERNAL
      30: IER INTERNAL
  4052126: IER INTERNAL
      51: IER INTERNAL
  5315493: IER INTERNAL
      6: IER INTERNAL
  1675177: IER INTERNAL
      28: IER INTERNAL
      27: IER INTERNAL
  1766321: IER INTERNAL
      106: IER INTERNAL
  1232563: IER INTERNAL
      27: IER INTERNAL
  3497651: IER INTERNAL
      21: IER INTERNAL
  946612: IER INTERNAL
      2: IER INTERNAL
  1919416: IER INTERNAL
      39: IER INTERNAL
  5318840: IER INTERNAL
      6: IER INTERNAL
      7: IER INTERNAL
  3216825: IER INTERNAL
      32: IER INTERNAL
  3319748: IER INTERNAL
      98: IER INTERNAL
  4446150: IER INTERNAL
      58: IER INTERNAL
  1919430: IER INTERNAL
      2: IER INTERNAL
  1602760: IER INTERNAL
      27: IER INTERNAL
  5126090: IER INTERNAL
      141: IER INTERNAL
  1837003: IER INTERNAL
      6: IER INTERNAL
  5128140: IER INTERNAL
      48: IER INTERNAL
  5148370: IER INTERNAL
      36: IER INTERNAL
  4495836: IER INTERNAL
      63: IER INTERNAL
  5079264: IER INTERNAL
      16: IER INTERNAL
  5095395: IER INTERNAL
      90: IER INTERNAL
  1048812: IER INTERNAL
      80: IER INTERNAL
  3319791: IER INTERNAL
      123: IER INTERNAL
  3022833: IER INTERNAL
      41: IER INTERNAL
  5081075: IER INTERNAL
      120: IER INTERNAL
  1579508: IER INTERNAL
      34: IER INTERNAL
  5067259: IER INTERNAL
      75: IER INTERNAL

Client 1111:286:  Account: dba, 484 bytes in, 2811 bytes out, 1 stmts.
PID: 3736, OS: unix, Application: unknown, IP#: 127.0.0.1
Transaction status: PENDING, 1 threads.
Locks:


Running Statements:
 Time (msec) Text
         309 status()


Hash indexes


217 Rows. -- 311 msec.

```

The third time is the charm.  I call `status()` and then Virtuoso hits 0% CPU and I can't get any answers out of it at all.

## The way out

I add a script to turn off indexing,  run it,  and then virtuoso loads the `small` set in about 3.5 hours on the r2.xlarge.  Great!  The CPU doesn't run afterwards,  and we wind up with a file that is 55 decimal GB.

At this point I switch fulltext indexing on and the CPU goes up.

A few hours later I see the CPU oscillating up and down and ominous messages in the log.  I saw the database growing to 70GB,  far beyond the usual size this database ends up at with the FT index 65GB.  It ran out of disk.  

```
16:09:26 Write load high relative to disk write throughput.  Flushing at        51 MB/s while application is making dirty pages at        23 MB/s. Doing a second flushing pass before checkpoint
16:11:17 Checkpoint started
16:11:48 Checkpoint finished, log reused
16:31:53 * Monitor: Locks are held for a long time
17:13:30 Write load high relative to disk write throughput.  Flushing at        53 MB/s while application is making dirty pages at        30 MB/s. Doing a second flushing pass before checkpoint
17:14:51 Write wait on column page 5211189.  Waits should be on the index leaf page, except when col page is held for read by background write
17:15:16 Checkpoint started
17:16:44 Checkpoint removed 4653 MB of remapped pages, leaving 15 MB. Duration     51.29 s.  To save this time, increase MaxCheckpointRemap and/or set Unremap quota to 0 in ini file.
17:16:49 Checkpoint finished, log reused
18:03:01 PL LOG: No more files to load. Loader has finished,
18:20:19 Checkpoint started
18:21:35 Checkpoint removed 6511 MB of remapped pages, leaving 15 MB. Duration     75.38 s.  To save this time, increase MaxCheckpointRemap and/or set Unremap quota to 0 in ini file.
18:21:40 Checkpoint finished, log reused
18:21:41 Checkpoint started
18:21:41 Checkpoint finished, log reused
22:02:55 Checkpoint started
22:04:44 Checkpoint removed 9112 MB of remapped pages, leaving 15 MB. Duration     106.4 s.  To save this time, increase MaxCheckpointRemap and/or set Unremap quota to 0 in ini file.
22:04:49 Checkpoint finished, log reused
23:30:50 Out of disk space for log
23:30:50 Out of disk space for log
23:30:50 Scheduler error 40004 : SR174: Log out of disk : Problem writing to the transaction log
23:31:35 Checkpoint started
23:31:38 Checkpoint finished, log reused
```

Here is the graphic of CPU usage

![cpu chart](https://github.com/paulhoule/images/raw/master/OutOfDisk.PNG)

The ft index build seemed to run for a while at a steady space and then it got unstable and ran out of disk.  At this point I think the fulltext index is definitely not part of the MVP and the problem gets kicked to upstream.

## Modelling success

Here we have a simple script for doing it manually,  which can be turned into an automated procedure:

1. [Start up instance from Base AMI in same AZ as the data drive]
2. sudo apt-get update
3. sudo apt-get upgrade -y     # what about a kernel upgrade?
4. In pre-packaging development I'd do cd RDFeasy; git pull
5. initialize_ssd
6. disable_fulltext # after some delay so Virtuoso can get back up (need wait on Virtuoso function)
7. [mount data drive on /dev/xvdp1]
8. sudo mkdir /mnt/data ; sudo mount /dev/xvdp1 /mnt/data
9. schedule_small_load
10. rdf_loader_run
11. wait_and_beep still_loading
12. [create EBS database volume]
13. [add EBS database volume /dev/xvdp1
14. copy_to_ebs
15. add fstab entry for new data volume
16. shred_evidence_and_halt

(If I was automating this I would have written that and...  poof it's in code!)  Note that this implies a synchronous computing style which is easy to reason about but isn't particularly reliable in the large.

## Details, Details

So I did all that and tried to run the `group ?s` query as a torture test against an EBS volume and was unable to get results even though I think the triple store was undamaged.  I'm still dealing with AMZN paperwork,  so I might as well get the script that copies to EBS into what get released.

I tried running the 'copy' script and it failed to shut down Virtuoso at the beginning.  When that was investigated the logs showed that Virtuoso was taking a Checkpoint:

```
17:33:00 Roll forward started
17:33:00 Roll forward complete
17:33:16 Checkpoint started
17:35:39 Checkpoint removed 14 MB of remapped pages, leaving 0 MB. Duration     141.9 s.  To save this time, increase MaxCheckpointRemap and/or set Unremap quota to 0 in ini file.
17:37:03 Checkpoint finished, log reused
17:37:03 HTTP/WebDAV server online at 8890
17:37:03 Server online at 1111 (pid 1097)
```

5 minutes of startup latency isn't the end of the world but to automate the process we need to wait until Virtuoso is in a good state.  Increasing the the `MaxCheckpointRemap` would be good and that we could `CHECKPOINT` Virtuoso before we image it.

I guess the state that we need to wait in is "virtuoso process running BUT NOT answering queries" although sometimes the server gets in that state and it will never get out of it because it is b0rked for good.

Ok,  I managed to switch over to SSD and run the ?s GROUP query in 1134 seconds which is pretty bad but costwise it is not bad compared to the Hadoop cluster for that kind of query.  It survived the ordeal so I'll say it is good.

## Final Battle

So the product looks good and the AMZN paperwork is even in order but reading the AWS Marketplace requirements I see that I am not allowed to package an AMI that has a default password on it,  so I need to make something that generates a password (easy) sets it in the database (may be tricky because the database can take 5 min to wake up...) and then puts the credentials somewhere the shutdown script and ISQL can find them.  Bonus point for having a least-privilege shutdown script.

I look at the documentation and the database contents and find I need to set the dav administrator and dba administrator passwords.  I set them both to the same thing.

By today and a number of virtual machines later I have the scripts almost working and now I'm thinking about how to deploy them reliably on the protype server.
