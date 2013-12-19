Here is a problem with Hadoop that can absolutely drive you up the wall if it happens to you.

# The problem

Suppose you write a reduce function like

```java

static LongWritable ONE = new LongWritable(1);
static LongWritable TWO = new LongWritable(2);

void reduce(LongWritable key,Iterable<LongWritable> value,Context c) {
   Set<LongWritable> s=new HashSet<>();
   for(LongWritable v:value)
      s.put(v);

   return s.contains(ONE) && s.contains(TWO);
}
```

This might not be the most efficient or scalable implementation of this logic,  but it is something you might try.  It's clear,  simple to understand,  will work in a unit test when you supply a `ArrayList` for the `Iterable`,  but will end in tears.

In general you don't want to put keys and values that you get from Hadoop into collections,  because Hadoop reuses Writable objects.  That is,  Hadoop does something like

```
   Writable w=new Writable();
   while(... data available ...) {
       w.readFiles(stream);
       yourFunction(w);
   }
```

Because Hadoop is changing the values of said Writable,  it breaks the assumptions about how collections commonly work.  For instance,  if you iterate over the `Iterable` and put all of the elements in a `List`,  you'll get a list that consists of the same element over and over again and this element has the last value that was stored into it.  Worse things happen if you put the element into a hash set because the same element could be hashed into different places.  You've broken the contact of the `HashSet`,  so you'll get strange results -- for instance,  the `contains()` function may only return true for one item,  but `count()` will claim that the set has more than one member.

# Solutions

Don't put Writable values passed in by or returned by Hadoop into Collections.

In general you should be careful about using Collections in Hadoop,  because you can run out of memory if you get a large number of data items.  In addition to this scalability problem,  it can also hurt performance to copy and store large amounts of data -- this is the reason why Hadoop reuses Writables.  (Of course,  it seems the first thing most people do with `Text(s)` is to turn them into `String(s)`).

However,  if you do need to use a Collection or if it is a practical solutions for your problem,  you need to make a copy of the Writable value.

In the case above,  you could make a `Set<Long>` and write

```
s.put(v.get())
```

since `LongWritable` encapsulates a `Long`,  this makes a lot of sense.  In case it's a `Text`,  however,  you might want to make the collection a `Set<Text>` and write

```
s.put(new Text(v))
```

rather than convert the text to a `String`.  There's a tradeoff here of course:  it's safer to keep `String(s)` around because strings are immutable.  You can never have strange things like the above happen if you use `String(s)`.  However,  a `Text` uses UTF-8 encoding instead of the 16-bit encoding character encoding used by `String`,  so if you have a lot of text,  using `Text` could cut your memory consumption a lot,  at the expense of your being careful not to mutate the objects.

# Being Proactive: Tougher Unit Testing

So far I've been passing in the arguments for reducers as `List(s)` but that has the problem that code that doesn't run inside Hadoop will pass your Unit Tests.  It makes sense to add an implementation of `Iterable<? extends Writable> that wraps another `Iterable` (such as a List) and reuses the Writable -- Writables in general can be copied by writing them to a memory stream and reading them.  This isn't fast enough to use in real code,  but should be fine for tests with limited data.