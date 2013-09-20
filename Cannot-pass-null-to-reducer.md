# The problem

Something annoying I discovered when working on [ranSample](ranSample) is you can pass a null in a key or value that is going straight to an `OutputFormat` but you can't pass a null in a key or value going to a reducer.  This is unfortunate,  because `TextOutputFormat` omits null keys and values and passing it a null is a good way to avoid the output of an unwanted field. 

`ranSample` is an example where it is natural for the reduce stage to be optional.  If you're happy with a 1-1 correspondence between input and output splits,  this runs perfectly well as a map-only job without a reduce phase.

On the other hand,  if your output is much smaller than the input,  you might rather have fewer splits,  so `ranSample` has an `-r` option that lets you specify the number of output splits,  which is the same as the number of reducers that will run.

Consider the source code for [RanSampleMapper.java](https://github.com/paulhoule/infovore/blob/t20130920/bakemono/src/main/java/com/ontology2/bakemono/tools/ranSample/RanSampleMapper.java)

```
    @Override
    public void map(LongWritable arg0, Text line, Context c) throws IOException, InterruptedException {
        if(generator.nextDouble()<p) {
            c.write(line,constantValue);  // passing "null" means the TextOutputFormat will just print the line 
        }
    }
```

Back in the [RanSampleTool.java]() we decide what the value of `constantValue` is going to be:

```
    conf.set(RanSampleMapper.NULL_VALUE, Boolean.toString((reduceTasks==null || reduceTasks==0)));
```

Where `NULL_VALUE` is a constant

```
    final public static String NULL_VALUE="com.ontology2.bakemono.ranSample.nullValue";
```

and the value is actually set in the `setup` method of the mapper:

```
    @Override
    public void setup(Context context) {
        p=Double.parseDouble(context.getConfiguration().get(P));
        constantValue =
                Boolean.parseBoolean(context.getConfiguration().get(NULL_VALUE))
                ? null : ONE;     
    }
```

# An alternative solution

A solution that may be better is to create new `KeyOnlyTextOutputFormat` and `ValueOnlyTextOutputFormat` classes that would output only the parts we want.  In the case we could (1) not have to have a bunch of special purpose logic spread throughout these classes,  and (2) the PassthroughReducer can really pass things through rather than rejecting the value,  which is what it does now.

This work has been entered as [issue 31](https://github.com/paulhoule/infovore/issues/31)