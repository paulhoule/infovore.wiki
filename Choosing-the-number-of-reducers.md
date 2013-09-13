# How many reducers should I use?

The following statement is found in the Hadoop documentation:

[http://wiki.apache.org/hadoop/HowManyMapsAndReduce](http://wiki.apache.org/hadoop/HowManyMapsAndReduce)

> The right number of reduces seems to be 0.95 or 1.75 * (nodes * mapred.tasktracker.tasks.maximum). At 0.95 all of the reduces can launch immediately and start transfering map outputs as the maps finish. At 1.75 the faster nodes will finish their first round of reduces and launch a second round of reduces doing a much better job of load balancing. 