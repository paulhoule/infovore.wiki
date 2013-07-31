# Why test?

The purpose of testing is to speed up development.

It might cost about $10 a week to do basic cleanup of Freebase in AWS EMR,  and seen that way,  AWS EMR is very cheap.  If accidents and mistakes cause you,  however,  to run that job 10 times for debugging,  that is a huge waste of time and money.

With unit testing of the mappers and reducers,  this cycle can be greatly sped up.  You can make small changes to the code,  have your IDE compile incremental changes,  and run tests in the debugger to create an interactive environment where you can test the effects of changes in seconds rather than minutes.

# How?

There is an MRUnit library for this,  but so far I've been using Mockito with great success.  In particular,  it works in the case where MultipleOutput(s) used.  This documentation describes the state of the code at [tag t20130731](https://github.com/paulhoule/infovore/releases/tag/20130731).

## Making Mockable

The interfaces presented by Hadoop to write to the primary output stream and named output streams are somewhat irregular,  so define something that can receive key-value pairs,  I created the interface

``` java
public interface KeyValueAcceptor<K,V> {
	public void write(K k,V v) throws IOException,InterruptedException;

	public void close() throws IOException, InterruptedException;
}
``` 
