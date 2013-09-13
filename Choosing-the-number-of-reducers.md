# How many reducers should I use?

The following statement is found in the Hadoop documentation:

[http://wiki.apache.org/hadoop/HowManyMapsAndReduce](http://wiki.apache.org/hadoop/HowManyMapsAndReduce)

> The right number of reduces seems to be 0.95 or 1.75 * (nodes * mapred.tasktracker.tasks.maximum). At 0.95 all of the reduces can launch immediately and start transfering map outputs as the maps finish. At 1.75 the faster nodes will finish their first round of reduces and launch a second round of reduces doing a much better job of load balancing.

That advice is (usually) correct for the optimization of a single Hadoop stage,  but there are other issues that impact that decision.

## Maximizing reduce performance for a specific cluster

Let's say the system is capable of running 20 reduce tasks in parallel,  let's say there are 10 machines and each one has two reduce slots available.

If we're splitting the output 19 ways,  each and every reduce happens in parallel.  As each map step runs,  it is immediately able to send a share of its data to every reducer.  Once the maps are done,  all the reducers can start,  without the need for any further shuffling.

If we were splitting the output 200 ways,  each mapper would have to save its output for all the forthcoming reducers.  The first 20 reducers could gather 10% of the data during the map phase,  and only when they are done,  can the next 20 reducers get started.  This causes CPU and I/O activity to be alternated instead of interleaved,  reducing performance.

The '0.95' option above is an attempt to run all the reducers simultaneously,  leaving a little bit of slack in case something goes wrong and a reducer must be re-run.  By default,  AMZN EMR allocates 6 CPU to map and 2 CPU to reduce,  which is right for this scenario.

The '1.75' number is looking for a sweet spot between I/O interleaving and load balancing.  If we run all our reducers at the same time,  the time it takes for the longest running reducer determines the length of our job.  If reduction is done in more than one round,  these variations can balance out,  which can be helpful sometimes.

### How big of an effect is this?

To say something specific,  I found that PSE3,  running on a 12 x c1.xlarge cluster,  took 2.5 hours when set with 500 reducers. With 23 reducers,  the task completed in 1.75 hours.

Excluding other kinds of overhead,  I think the difference you get from the mechanism above is unlikely to be more than a factor of two.  The argument is as such:

> If it takes `C` minutes of CPU times and `I` minutes of I/O time,  the best we can do when we interleave I/O is `max(C,I)`.  If we don't interleave at at all,  it takes `C+I`.  `(C+I)/max(C,I) <= 2`