# Purpose

:BaseKB Lite is a restricted subset of :BaseKB Pro that only contains facts about objects that exist in Wikipedia.  This smaller product is easier to load into a triple store,  but still contains most concepts that people think about.

The procedure that creates :BaseKB Lite could be modified to create specialized knowledge bases on any subset of topics that can be defined with SPARQL queries.

# The creation of :BaseKB Lite

The stages involved the creation of :BaseKB Lite are enumerated in [createLite.sh](https://github.com/paulhoule/infovore/blob/master/hydroxide-apps/bin/createLite.sh)

## extractLinksAndLabels

In this phase,  groups of triples sharing a common subject are processed with SPARQL queries to assign "white" and "black" labels.  Objects that are part of the schema or that have Wikipedia keys get a "white" label,  while objects of type ```basekb:common.topic``` that are not "white" are labeled "black".

This step labels roughly 50% of the objects in Freebase;  the remaining objects are Compound Value Type and mediator objects that represent complex relationships between topics.

This step also produces a compact list of statements that ":A is linked to :B" with the predicate erased.

## expandBlacklist

This step loads the compact representations generated in the last step into RAM and iteratively propagates the blacklist label to any connected notes that are unlabeled.  This removes any CVT nodes that connect blacklisted objects to other objects and leaves behind CVT nodes that connected whitelisted objects.  The output of this is a list of blacklisted objects.

## removeBlacklisted

This step loads the blacklist into RAM and,  in a streaming mode,  removes triples that refer to blacklisted objects in either the subject or object position.  The product is a complete set of facts concerning the whitelisted objects. 