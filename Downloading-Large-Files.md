# Downloading Large Files

A recurrent problem that :BaseKB and Infovore users have is difficulty in downloading large files.

My experience is that once a file gets bigger than 2^32 bytes (4GB),  I have a lot more problems downloading.  Problems include having to repeat downloads,  getting incomplete downloads,  and experiencing data corruption.

This all adds up to a big waste of time,  which can be avoided if you use the right tools

# Mitigation on the server side

There are things we can do to minimize this on the server size.  In particular,  if we minimize the total amount of information (compression,  junk elimination) and if we split the files up into pieces,  we can split the downloads into more manageable sizes.  If the end user only needs to download a subset of the files,  so much the better.  The tradeoff is now that you need to download multiple files so,  hopefully,  you have tools that deal with this

Presumably some servers do better than others for large downloads,  but I don't have advice on this at this time.

# Client side tools

## Axel

If you use Linux,  Unix,  MacOS or Cygwin,  drop everything and install [Axel](http://axel.alioth.debian.org/).  Axel is a drop-in replacement for `wget` and `curl`,  but unlike those utilities it increase throughputs by using multiple threads,  and starts new threads when threads fail.  The result is fast downloads with little fussing and protection against data corruption.

## s3cmd

Many :BaseKB products are hash partitioned into multiple files and stored in requester paid buckets,  which means you need a real S3 client to download them.  If you like command line applications,  [s3cmd](http://s3tools.org/s3cmd) to the rescue.  If you like using command line tools,  you can download :BaseKB products by:

1. Installing S3cmd
2. Registering for Amazon Web Services if you haven't already to get an AWS access key pair
3. Installing your access key pair in your `~/.s3cfg` file
4. Downloading the file with `s3cmd`

s3cmd can recursively download the contents of a directory,  so something like

```
s3cmd get --add-header="x-amz-request-payer:requester" -r s3://basekb-lime/freebase-rdf-2013-09-15-00-00/ .
```

will reliably download all of the files associated with this release.

Requester paid downloads cost 12 cents per GB unless you qualify for a bulk discount or if your usage is covered by the free usage tier.  Downloading a 20GB file (about the size of a current Freebase dump) costs $2.40.

Note that older versions of s3cmd are shipping with recent Linux distributions;  these older versions do not support "Requester Pays" downloads.  If your distribution has an old s3cmd,  upgrade to the latest version (currently 1.5.0-rc1) and let go.

## s3browser

Some people run Windows and like GUI programs,  such as [http://s3browser.com/](http://s3browser.com/).  Using s3browser,  the experience is a lot like `s3cmd`,  except that you have a nice GUI.

(If you're aware of similar tools for other OSes,  please add them here!)

## distcp

The Hadoop command `distcp` can be used to efficiently transfer files from Amazon S3 to your local HDFS

```
hadoop distcp s3n://basekb-lime/freebase-rdf-2013-09-15-00-00/notability /notability/
```