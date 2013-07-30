This page documents things you should know about Hadoop to work with this code.

## There two Hadoop Map/Reduce APIs

This is not considering YARN.  Two APIs with similar capabilities exist in Hadoop since version 0.20 or so.  The first API is under

org.apache.hadoop.mapred

and the newer API is at

org.apache.hadoop.mapreduce

ParallelSuperEyeball3 will be written to the new API because the new API lets us send outputs to multiple output files with different formatters,  and that's a capability we're going to need for what we're planning immediately after so it makes no sense getting to work with the old API if we can get it work with the new.  A practical account of the changes required is in the first talk here:

http://www.slideshare.net/sh1mmer/upgrading-to-the-new-map-reduce-api