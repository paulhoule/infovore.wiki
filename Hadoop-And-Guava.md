I ran into some problems where Java couldn't find certain methods on Java libraries

https://github.com/paulhoule/telepath/issues/4

This is a straightforward case of "dependency hell".  I was building against Guava 16.0.0,  but Hadoop deploys against an earlier version of Guava,  in the case of the trunk,  this is encoded at the following URL

http://svn.apache.org/viewvc/hadoop/common/trunk/hadoop-project/pom.xml?revision=1560831&view=markup

at line 314 we see it has version 11.0.2.  We're actually using an AMZN patched version of an old Hadoop,  around 1.0.3,  which has a different build system which I think is configured with

http://svn.apache.org/viewvc/hadoop/common/tags/release-1.0.3/ivy.xml?revision=1339303&view=markup

I don't see a guava dependency there,  but it could be coming in from some other direction or file.  I'd like to know the exact version we are linking against,  but odds are it is 11.0.2 or something close.

Here is some discussion of the issue on the Hadoop list

https://issues.apache.org/jira/browse/HADOOP-10101

