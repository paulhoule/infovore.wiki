## Summary

I spent some time this morning looking at the output of the prefilter and PS3 when applied to Freebase,  and thought I saw some evidence that the system was screwed up.  In the end it seemed to be working normally.

## Observations

Here are some things I've noticed.  First, when doing a pure map job,  there is not a 1-1 correspondence between the number of the input file and the number of the output file.  In fact,  when I look at s3://freebase-as-ntriples/freebase-rdf-2013-08-04-00-00 I notice that these are numerically ordered by size,  so that the 00000 file is the largest and so forth.  Every so often you find one that isn't out of order,  but it seems that Hadoop is attacking the largest input files first and leaving the smallest ones for last.

Note that the gzip input files are cut sequentially out of the freebase file and these are designed to have a roughly constant amount of text inside.  An output file will be unusually small if it is highly compressible,  like this file which consists of nothing but

``` nt
ns:music.release_track	ns:type.type.instance	ns:m.0l9177_.
ns:music.release_track	ns:type.type.instance	ns:m.0l__hw_.
ns:music.release_track	ns:type.type.instance	ns:m.0mv0dwc.
ns:music.release_track	ns:type.type.instance	ns:m.0m847mw.
ns:music.release_track	ns:type.type.instance	ns:m.0n2v1sn.
```

In some places the Freebase dump has long runs of facts like this (aren't there about 10 million tracks now?)

Note that our system is set to ignore ns:type.type.instance so of course the whole file will be ignored,  which results in 20 byte long "empty" gzip output files,  which,  funny enough,  are correct.
