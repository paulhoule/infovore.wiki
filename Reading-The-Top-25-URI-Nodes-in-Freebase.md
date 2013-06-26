I inspected the EA-1 release of :BaseKB Lime and counted the prevalence of URI Nodes in any of the subject,  predicate or object fields.  This information is already out of the date,  because the Freebase data dump has hence been enlarged.

The top nodes are good to know if you are interested in managing the physical bulk of Freebase data,  writing queries,  or trying to understand the structure of Freebase

```
<http://www.w3.org/1999/02/22-rdf-syntax-ns#type> 133 million
<http://rdf.freebase.com/ns/type.object.key>,74 million
<http://rdf.freebase.com/ns/type.object.name>,49 million
<http://www.w3.org/2000/01/rdf-schema#label>,49 million
```

Generic databases like Freebase devote a great amount of physical mass to the "a" predicate,  as well as for foreign keys and labels.

Let's look at a few statements:

```
<http://rdf.freebase.com/ns/m.0110_j5> <http://rdf.freebase.com/ns/type.object.key> "/authority/musicbrainz/37a42454-9a7c-475f-9229-9c3188282327" .
<http://rdf.freebase.com/ns/m.0110_j5> <http://rdf.freebase.com/ns/type.object.name> "I Will Do It"@en .
<http://rdf.freebase.com/ns/m.0110_j5> <http://www.w3.org/2000/01/rdf-schema#label> "I Will Do It"@en .
```

The ns:type.object.key predicate represents keys in the Freebase key system as bare strings.  This makes for easy name lookup using SPARQL,  however,  it is duplicative of other key data that is stored with predicates such as

```
<http://rdf.freebase.com/key/authority.musicbrainz>,11 million
<http://rdf.freebase.com/key/wikipedia.en>,9 million)
<http://rdf.freebase.com/key/en>,6 million)
```

which are used like

```
ns:m.028gzc key:wikipedia.en_id "437568" .
ns:m.028gzc key:wikipedia.en "Open_Source_Funding" .
```

The subject is the specified object,  the key:* predicate represents a namespace,  and the object is a bare string representing the key.  It is comfortable to write SPARQL to access objects by key using this data as well.

Resuming to prevalence order,  we see ns:common.topic and one of its predicates:

```
<http://rdf.freebase.com/ns/common.topic.topic_equivalent_webpage> 38 million
<http://rdf.freebase.com/ns/common.topic> 37 million
```

Here's a place to point out something missing in this analysis.  There are a large number of nodes in Freebase that represent CVT and mediator types.  They are probably about as many of these as there are topics,  but counting this "dark matter" is a little tricky because these types do not have an overtype.

After that we find a large number of types and properties affiliated with music:

```
<http://rdf.freebase.com/ns/music.release_track>, 11 million
<http://rdf.freebase.com/ns/music.release_track.track_number>,11 million)
<http://rdf.freebase.com/ns/music.recording.tracks>,11 million)
<http://rdf.freebase.com/ns/music.release_track.recording>,11 million)
<http://rdf.freebase.com/ns/music.release.track_list>,11 million)
<http://rdf.freebase.com/ns/music.release_track.release>,11 million)
<http://rdf.freebase.com/ns/music.recording.releases>,11 million)
<http://rdf.freebase.com/ns/music.release.track>, 10 million)
<http://rdf.freebase.com/ns/music.recording.artist>,9 million)
<http://rdf.freebase.com/ns/music.artist.track>,9 million)
<http://rdf.freebase.com/ns/music.recording>,8 million)
<http://rdf.freebase.com/ns/music.recording.length>,8 million)
<http://rdf.freebase.com/ns/music.single> 6 million
```

The schema for music is a great example to look at.  Looking at the last 3 topic reveals that Freebase contains a strong bibliographic database:

```
<http://rdf.freebase.com/ns/common.document> 5 million
<http://rdf.freebase.com/key/soft.isbn> 5 million
<http://rdf.freebase.com/ns/m.0775xvm>,5 million)
```

that last one,  the first one to come back with a mid,  is an authorization control object for the books domain.