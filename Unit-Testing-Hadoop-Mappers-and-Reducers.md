# Why test?

The purpose of testing is to speed up development.

It might cost about $10 a week to do basic cleanup of Freebase in AWS EMR,  and seen that way,  AWS EMR is very cheap.  If accidents and mistakes cause you,  however,  to run that job 10 times for debugging,  that is a huge waste of time and money.

With unit testing of the mappers and reducers,  this cycle can be greatly sped up.  You can make small changes to the code,  have your IDE compile incremental changes,  and run tests in the debugger to create an interactive environment where you can test the effects of changes in seconds rather than minutes.

# How?

There is an MRUnit library for this,  but so far I've been using Mockito with great success.  In particular,  it works in the case where MultipleOutput(s) used.  This documentation describes the state of the code at [tag t20130731](https://github.com/paulhoule/infovore/releases/tag/20130731).

## Making Mockable

The interfaces presented by Hadoop to write to the primary output stream and named output streams are somewhat irregular,  as I have to write

``` java
someContext.write(key,value)
```

to write to the main stream and write

```java
thatMultipleOutpurs.write(name,key,value)
```

to write to a named output stream.  To abstract the general idea of "something that accepts K-V pairs",  I created an adapter class.

``` java
public interface KeyValueAcceptor<K,V> {
	public void write(K k,V v) throws IOException,InterruptedException;
	public void close() throws IOException, InterruptedException;
}
```
 
At the moment we do a very primitive kind of dependency injection.  When Hadoop runs a Mapper like PSE3Mapper.java,  it calls the setup() method to initialize the class:

```
	@Override
	protected void setup(Context context) throws IOException,
			InterruptedException {
		super.setup(context);
		mos=new MultipleOutputs(context);
		accepted=new PrimaryKeyValueAcceptor(context);
		rejected=new NamedKeyValueAcceptor(mos,"rejected");
	}
```

note that the fields set above are all declared with default access (no private, public or protected)

```java
   MultipleOutputs mos;	
   KeyValueAcceptor<Node,NodePair> accepted;
   KeyValueAcceptor<Text,Text> rejected;
```

this allows other classes in the same package as the PSE3Mapper to access these fields.  Some people would prefer that these be private or protected,  and to accommodate this we could use Spring.  As it is,  it is dead simple to replace these with mock objects by writing

```java
	@Before
	public void setup() {
		pse3mapper=new PSE3Mapper();
		pse3mapper.mos=mock(MultipleOutputs.class);
		pse3mapper.accepted=mock(KeyValueAcceptor.class);
		pse3mapper.rejected=mock(KeyValueAcceptor.class);
	}
```java