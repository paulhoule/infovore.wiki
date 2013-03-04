:BaseKB Lite is a subset of the facts in :BaseKB Pro that includes only facts about topics that are (1) schema objects or (2) exist in Wikipedia; the use of :BaseKB Lite is [documented here](http://basekb.com/docs/using.php).

:BaseKB Lite is considerably smaller than :BaseKB Pro and is easier to handle,  both in terms of bulk and in terms of correspondence to "common sense."  That is,  the notability requirement of Wikipedia controls the tendency for Freebase and :BaseKB Pro to make distinctions that are finer than most people make.

Once you've built the software and configured environment variables as described in [Converting the quad dump](Converting-the-quad-dump) and created a copy of :BaseKB Pro,  creating :BaseKB Lite is as simple as

```
$ createLite.sh
```

This process takes several hours to complete and will deliver the files into the "baseKBLite" subdirectory of the "output" directory.


