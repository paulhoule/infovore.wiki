# Plan 

The plan is to (1) write down my picture of what Freebase looks like,  and (2) develop a specific plan to prove/disprove/quantify this.

# The big picture

Note that this horizontal organization is thinking at the triple level and not at the node level or some more complex level.  For instance,  no attempt is made here to distinguish the CVT concepts in Freebase (i.e. "dark matter") from `/common/topic`(s) that at the very least have names because that is a property of the node,  not of the triple.

1. a-statements (just so many of them!)
2. key: namespace keys
3. materialized path keys
4. labels
5. descriptions
6. notability information
7. management material
8. general literal facts
9. general link facts of which are forward and reverse.

Note that Freebase-namespace keys are expressed in largely complete form in (2) and (3).  Most users will want to use one or the other to eliminate bulk.  If you are really interested in looking up Freebase-namespace keys at high speed you probably want to build a specialized system like the 'Turtle0' database that existed in the old code.

A cross cutting concern across (2), (3), (4), (5) and even (8) is language.  Most labels are expressed in some language or another,  and I know that most users are interested in a small set of those languages,  which means less bulk.  Keys get involved because there are links to foreign language Wikipedias and also because Wikipedia tends to conflate labels and keys.

(While we are at it,  people might also want to remove other large key sets such as MusicBrainz if they are indifferent to them.)

As for (6),  the work of the prefilter is probably still undone here,  because I think there's a predicate that points from notable types to things that are notable for being of that type.  This isn't as violent as a reversed 'a' predicate is,  but it will make trouble someday.

Freebase contains information about users,  authorizations,  batch jobs,  and other things that most end users won't be concerned about and that is section (7).

In Borges-ian fashion,  8 and 9 are really a catch bucket for anything that doesn't get caught by the filters above.  (9) has the interesting subdivision that Freebase usually materializes both forward and reverse predicates and the thrifty might not want both of them.

## Schema: the first vertical?

Another segment which would be desirable to split out would be the 'schema material' section.  Practically this is a 'horizontal' section that is physically like a 'vertical' in that we're interested in a particular kind of node,  a 'schema object',  which is a property,  a type,  or a namespace.  We'd reject any facts that link a type to a particular instance,  but keep any other facts where a schema object is in the ?s or the ?o.

# What are requirements?

There are two artifacts produced for this project.

One of them is a system,  packaged in `bakemono` that performs the subdivision into a group of artifacts that looks something like the list above.

The other is a report generator, that describes the result of this partition,  which will be used to make a report that goes into my talk.

