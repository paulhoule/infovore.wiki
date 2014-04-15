People are asking for a distribution of :BaseKB that is pre-loaded into a triple store,  similar to the [Freebase distribution published by SindiceTech](http://www.sindicetech.com/freebase-distribution.html).

Here is some analysis of what is involved,  what costs are involved in creating it,  running it,  etc.

A year or two ago I had a hard time loading large RDF databases into Virtuoso 6 on Amazon instances that were using EBS.  Today Virtuoso 7 is a strong product,  but Amazon is also offering instance types with SSD storage.