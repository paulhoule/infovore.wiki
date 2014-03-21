The Birthday Machine is based on a simple idea,  really on one predicate,  which is

```
?s basekb:people.person.date_of_birth ?when .
```

It may or may not be meaningful,  but I'm amused that pro baseball player [Chipper Jones](http://sportsillustrated.cnn.com/multimedia/photo_gallery/1204/mlb-active-players-over-40/content.2.html) was born on the exact same day as me.  I think a web site where people can easily find people they share this relationship could be a lot of fun,  that people might share these with their friends on social media,  and it might get good traffic.

At the moment I have all of :BaseKB loaded on Virtuoso 7.1,  and I can run queries like

```
prefix ns: <http://rdf.basekb.com/ns/>

select count(?s) as ?cnt {
  ?s ns:people.person.date_of_birth ?o .
}
```

to find out that I have birthdates for about 1.2 million people.