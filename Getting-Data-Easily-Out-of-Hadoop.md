# Getting data easily out of Hadoop

It is common that you'll have a small set of data in Hadoop and want to take a look at it with your usual tools.

I loaded the "a" relationships from the 9/15/2013 dump with the following shell command on my dev cluster.

```
$ time hadoop fs -cat /freebase/20130915/a/*.gz | zcat - | wc
158279633 474838899 21085558799

real    5m44.330s
user    3m33.264s
sys     4m58.432s

```

Note that 

![atop screen shot](https://f.cloud.github.com/assets/2703649/1175803/86a56374-215f-11e3-9389-7ed383e87b3e.PNG)