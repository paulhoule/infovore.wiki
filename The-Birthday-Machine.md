# The concept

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

to find out that I have birthdates for about 1.2 million people.  That's more than 3,200 for each day of the year and about 30 for every day in the last century.  That's a lot of content.  If you have 30 people then you can show people everything and let them sort out what they want,  but to browse people born on "April 24" you'll definitely need ways to sort and filter,  for instance by profession or nationality.

The [Subjective Importance](https://github.com/paulhoule/telepath/wiki/SubjectiveEye3D) technology that we've been working on is helpful,  perhaps essential for this,  because it lets put things near the top that people are more likely to recognize this.  Note,  however,  that :SubjectiveEye3D and the complimentary [ath PageRank](http://people.aifb.kit.edu/ath/) scores cover only DBpedia concept and we'll need some way to fill in the importance of people who are in Freebase but not :DBpedia.

# Non-technical plan

## Minimal Viable Product

The aim here is for a minimum viable product that will actually connect with people.

Create a set of pages that answer the question "Who was born on X?" where X is a specific date (year, month,  and day.)  All results will appear on one page (we'll truncate if the result is way too long.)  Results will be sorted with high subjective importance at the top.  There will be some general navigation interface to select a date,  also navigate forward and back one day,  one week,  etc.

The "cards" for the people will be simple.  At a minimal basis,  these will include some kind of very short blurb like

```
African-American Inventor
```

something I don't want to do is take large amounts of text from the Wikipedia or Freebase descriptions although if I can extract little blurbs like that it would be good.  Short and sweet is important because I want people to tweet something like

```
http://example.com/example <- African-American Inventor X was born the same day as me!
```

Phase one may thumbnail images in cases where these are easy (in Ookaboo or Freebase) but will definitely have nowhere near 100% coverage,  in fact,  will probably have less than 50% coverage with images.  The fundamental problem is that there just aren't free pictures of available of all of the interesting people of the 20th century.  I have access to a few good icon sets,  however,  and I may be able to put some notes next to a musician or a ball next to an athlete,  but whatever it is is going to be simple.

The may be a "pre-MVP" phase where this is a demo to show to semweb diehards,  but the MVP will definitely have some kind of sharing integration with social sites and also have some mechanisms to make the site "sticky",  which could involve registratiohs,  Facebook connect,  Comments, RSS Feeds,  "Look who just turned 40" and things like that.

This site will almost certainly be funded with advertising,  both of the "advertising network" type and
hopefully also of the affiliate type.  Right now I have a somewhat functioning database of [books about topic X](http://blog.databaseanimals.com/true-semantic-advertising) but it could be improved and if a person was somebody who created books or music or movies or other creative perhaps somebody wants to buy something to learn more about the person they are connected with.  

Because of issues with advertising networks there maybe some censorship so people don't see "Jenna Jameson" in a list or if they do that it not be a nasty picture or that the ads get turned off for that page.

Marketing efforts are included in the scope of this MVP,  my expectation is that the site will get at least 10k unique visitors a month,  but I think it could be much bigger than this if it connects well with people.

Although many systems like the Facebook Open Graph seem to be hung up on "one concept per page" I would like to avoid the model of having landing pages for each and every person because in the short term the content we can offer won't be that rich.

## Later phases

An obvious idea is "Who was born on ?month-?day" but that is a more complex question because the query gets so many more answers so it has to be filtered,  sorted,  clustered and otherwise managed.  This could still be a lot of fun and be interesting to people but let's get the MVP first.  Another fun area is to find "near misses",  for instance I was amused to see that cricket star [Sachin Tendulkar](http://en.wikipedia.org/wiki/Sachin_Tendulkar) is exactly one year younger than me and that CNBC Anchor [Rebecca Quick](http://en.wikipedia.org/wiki/Rebecca_Quick) is just a few months younger than me.

Obviously something similar could be be done for any other predicate (ex.  "who died on April 24, 1972" or "who was born in Deland, FL",  etc.) and for topics other than people.  Work on the cards ought to be reusable across a topic like people.

A similar concept is for a site that answers "What happened on month-day-year?" but that involves many more predicates and deeper kinds of information extraction.

Note that a partnership with people who would be good at marketing and monetizing sites of this sort could be worth developing and I think also sites of this sort could be sold to people who could create more value out of them than I could.

# Technical Plan

This will be written in Java using Spring MVC (good enough) and deployed on one of the Jetty servers in what we call the "Ookaboo VPC".

For initial prototyping on my dev machine I expect to have a complete copy of :BaseKB and related data in Virtuoso 7.1.  I probably won't deploy on this architecture because a machine close to my dev machine costs 
about $650 a month in the cloud.  At an advertising rate of $1 per 1000 page views (not unusual) it would take something like 650,000 page a month views a month to pay for the server.  That many page views may be possible,  particularly if the server serves multiple sites,  but I'd rather spend the money on myself.

So the plan is to develop some API between parts of the app so that the back end storage can be swapped out.  There will probably be one API associated with answering questions like "What Asian Accountants were born between date X and date Y" and and another API intended for card generation.

I'm thinking of using some Lucene 4 derivative as the production querying system.  One possibility is to build something cheap and cheerful with [Elasticsearch](http://www.elasticsearch.org/) and another one is to use [SIREn](http://rdelbru.github.io/SIREn/) from the Sindice people.  The idea is to load in a limited number of predicates,  have a really small database,  and be able to host this together with some low-traffic services on a $65 a month server.

Data for card generation could go into Lucene,  but another way to do it is to provide an rdf dereferencing interface at `rdf.basekb.com`,  since you could get a lot of what you'd want to put in a card out of that.  Something like mongodb could also be good for storing data for cards.
