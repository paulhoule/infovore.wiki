Right now I am writing the exact sequence of steps I use to create :BaseKB.  Soon these will be implemented as a "one click" system but I'm using this now to integration test in series.

1) Start Infovore B server

2) chown -R ubuntu /freebase (note that we are mounting the local drive on /freebase in the fstab)

3) mkdir /freebase/downloader

4) Run the (not open source) downloader script by going to /infovore/new/data-movin/freebaseDownloader and running 

```
nohup mvn exec:java \
  -Dexec.mainClass=com.ontology2.freebaseDownloader.Main \
  -Dexec.args="run download" &
```

This script will run for several hours as it downloads the Freebase dump,  splits it into segments,  and uploads the segments to Amazon S3.  Note that the file from upstream will have a name like

```
freebase-rdf-yyyy-mm-dd-aa-bb.gz
```

where `yyyy-mm-dd-aa-bb` is a datestamp or something like a datestamp that identifies a Freebase dump.  Almost always `aa` and `bb` are 00.  This value is captured so we can feed it into downstream steps

5) source /infovore/infovore/haruhi/target/path.sh (Bake into configuration)

6) haruhi run flow -clusterId largeAwsCluster basekbNowFlow s3n://freebase-dumps/ yyyy-mm-dd-aa-bb s3n://basekb-now/

7) sometool yyyy-mm-dd-aa-bb   -- to be written script that will update the release database and create the release notes on the Github wiki

8) Shutdown Infovore B server.
