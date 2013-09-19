# Getting data easily out of Hadoop

It is common that you'll have a small set of data in Hadoop and want to take a look at it with your usual tools.

I loaded the "a" relationships from the 9/15/2013 dump with the following shell command on my dev cluster.

```
$ time hadoop fs -cat /freebase/20130915/a/*.gz | zcat - | wc
158,279,633 474,838,899 21,085,558,799

real    5m44.330s
user    3m33.264s
sys     4m58.432s

```

(Commas added for clarity)  The first number is the number lines (triples) and the third number is the uncompressed size of the data set in gigabytes.

Note that here CPU consumption for a single threaded is the rate limiting step because wc is consuming a whole CPU,  gzip is consuming about 50% and Java is down near the bottom.

![atop screen shot](https://f.cloud.github.com/assets/2703649/1175803/86a56374-215f-11e3-9389-7ed383e87b3e.PNG)

The code above rolls off the fingers easily,  but it is clear you could write an M/R job that would run more quickly.