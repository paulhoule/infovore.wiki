Right now I am writing the exact sequence of steps I use to create :BaseKB.  Soon these will be implemented as a "one click" system

1) Start Infovore B server

2) chown -R ubuntu /freebase (note that we are mounting the local drive on /freebase in the fstab)

3) mkdir /freebase/downloader

4) Run the (not open source) downloader script by going to /infovore/new/data-movin/freebaseDownloader and running 

```
nohup mvn exec:java -Dexec.mainClass=com.ontology2.freebaseDownloader.Main -Dexec.args="run download" &
```

This script will run for several hours as it downloads the Freebase dump,  splits it into segments,  and uploads the segments to Amazon S3.

5) Alive
