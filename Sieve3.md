# Summary

Sieve3 is a system for separating triples into a number of exclusive sets.  A series of Boolean-valued functions are applied to the triples, and once one function returns `true`,  the triple is diverted to the file associated with that function and will not longer be tested against other functions.  Triples that match no rules are sent to the main Hadoop output.

# Example of use

```
haruhi run job sieve3 /input /output
```

# Configuration

At this point in time,  a specific rule set is embedded in `sieve3` that implements the [horizontal decomposition of Freebase](https://github.com/paulhoule/infovore/wiki/Horizontal-Divisions-of-Freebase).  These rules are encoded in the `generateConfiguration()` of the `Sieve3Tool` class.

The plan is to make the rule set configurable by giving the user a choice of a named `Sieve3Configuration` that is defined using Spring.  One trick here is,  as with other Hadoop configuration,  this configuration material must be available on both the `Tool` class that initiates the job as well as the tasks that do the actual work.  If the only `applicationContext.xml` file is the one packed in the Bakemono jar,  this file will be automatically distribution,  but if we want,  in the future,  to let people supply their own configuration file we'll need some mechanism to copy that user-supplied file everywhere.  A mechanism for this is available in Hadoop and it should be straightforward.