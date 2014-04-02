The other day I was looking at :BaseKB in the browser and trying to explain the situation about labels in :BaseKB,  which are derived from labels in Freebase.

To make a long story short,  Freebase has a lot of labels in the sense of labels in different languages,  multiple labels for the same thing,  and many identical labels.  For instance if I write

```
SELECT COUNT(DISTINCT ?s) {
   ?s rdfs:label ?l .
   FILTER(str(?l)="Honey")
}
```

I get `1334` from :BaseKB Gold.  You'll get similar results if you try other short words.  You might ask,  "What are all these things?" and the way to know that in detail is to write more queries.  I'm sure you'll find the apicultural product in there somewhere,  but out of 40 million objects there are many music tracks,  music albums,  books,  book editions,  films,  television shows,  television episodes and other sorts of things,  even the names of tens of thousands of boats.  So lots of things end up having the same name (here are the [Honeys of Wikipedia.](http://en.wikipedia.org/wiki/Honey_(disambiguation)))

This problem is not so bad when you work with DBpedia for two reasons.  One of them is that DBpedia has about 4 million entities in it,  which is one tenth that of :BaseKB,  the other one is that Dbpedia names are derived from Wikipedia's namespace,  in which names are also unique keys.  Names in Wikipedia are always disambiguated,  for instance we have

```
http://en.wikipedia.org/wiki/Colors
http://en.wikipedia.org/wiki/Colors_(TV_channel)
http://en.wikipedia.org/wiki/Colors_(Hikaru_Utada_song)
```

Because Wikipedia forces pages to have unique name,  labels in DBpedia are unique.  This is not a formal system of disambiguating them,  but rather a process of forced human choice,  however as you see people typically disambiguate things by (1) using a non-problematic name,  (2) adding a type "TV Channel" or (3) adding a type and a reference to a related object "Hikaru_Utada Song."

Fortunately,  Wikipedia labels are hidden inside the Freebase keys.  If we've loaded the `key` shard of :BaseKB we can look up the sweet syrup with

```
sparql

prefix ns: <http://rdf.basekb.com/ns/>

select ?s {
   ?s ns:type.object.key "/wikipedia/en_title/Honey" .
}
```

and get this for a result

```
<http://rdf.basekb.com/ns/m.03qmh>
```

which is the real thing,  let's take a look at the Freebase keys by running this query

```
prefix : <http://rdf.basekb.com/ns/>

select ?k {
   :m.03qmh :type.object.key ?k .
} ORDER BY ?k
```

and we get back a lot of stuff.

```
 /authority/us/gov/hhs/fda/srs-unii/Y9H1V576FH 
 /authority/usda/food/19296 
 /base/medicaldrugs/fda_load/drug_formulation_ingredient_Y9H1V576FH 
 /base/ranker/rankerurlname/honey$002F1176189 
 /en/honey 
 /source/videosurf/15353 
 /user/avh/ellerdale/0080-19ec 
 /wikipedia/ar/$0627$0644$0639$0633$0644 
 /wikipedia/ar/$0639$0633$0644_$0627$0644$0646$062D$0644 
 /wikipedia/ar/$0639$0633$0644 
 /wikipedia/ar/$0641$0648$0627$0626$062F_$0639$0633$0644_$0627$0644$0646$062D$0644 
 /wikipedia/ar_id/9605 
 /wikipedia/ar_title/$0639$0633$0644_$0627$0644$0646$062D$0644 
 /wikipedia/bg/$041F$0447$0435$043B$0435$043D_$043C$0435$0434 
 /wikipedia/bg_id/54811 
 /wikipedia/bg_title/$041F$0447$0435$043B$0435$043D_$043C$0435$0434 
 /wikipedia/ca/Mel 
 /wikipedia/ca_id/12007 
 /wikipedia/ca_title/Mel 
 /wikipedia/cs/Dom$00E1c$00ED_med 
 /wikipedia/cs/Med 
 /wikipedia/cs/Strd$00ED 
 /wikipedia/cs_id/17868 
 /wikipedia/cs_title/Med 
 /wikipedia/da/Honning 
 /wikipedia/da/Kunsthonning 
 /wikipedia/da_id/28756 
 /wikipedia/da_title/Honning 
 /wikipedia/de/Akazienhonig 
 /wikipedia/de/Arzneihonig 
 /wikipedia/de/Bienenhonig 
 /wikipedia/de/Bl$00FCtenhonig 
 /wikipedia/de/Blatthonig 
 /wikipedia/de/Buchweizenhonig 
 /wikipedia/de/Edelkastanienhonig 
 /wikipedia/de/Heidehonig 
 /wikipedia/de/Honig 
 /wikipedia/de/Honig_in_der_Wundversorgung 
 /wikipedia/de/Kleehonig 
 /wikipedia/de/L$00F6wenzahnhonig 
 /wikipedia/de/Lindenhonig 
 /wikipedia/de/Medihoney 
 /wikipedia/de/Medizinischer_Honig 
 /wikipedia/de/Medizinalhonig 
 /wikipedia/de/Phaceliahonig 
 /wikipedia/de/Rapshonig 
 /wikipedia/de/Robinienhonig 
 /wikipedia/de/Scheibenhonig 
 /wikipedia/de/Sonnenblumenhonig 
 /wikipedia/de/Tannenhonig 
 /wikipedia/de/Waldhonig 
 /wikipedia/de_id/15373 
 /wikipedia/de_title/Honig 
 /wikipedia/el/$039C$03AD$03BB$03B9 
 /wikipedia/el_id/22021 
 /wikipedia/el_title/$039C$03AD$03BB$03B9 
 /wikipedia/en/$D83C$DF6F 
 /wikipedia/en/Antibacterial_effects_of_honey 
 /wikipedia/en/Bastard_honey 
 /wikipedia/en/Bee_vomit 
 /wikipedia/en/Clover_Honey 
 /wikipedia/en/Clover_honey 
 /wikipedia/en/Finland_Honey 
 /wikipedia/en/Finland_honey 
 /wikipedia/en/HONEY 
 /wikipedia/en/Heather_honey 
 /wikipedia/en/Himalayan_honey 
 /wikipedia/en/Honey 
 /wikipedia/en/Honey_collector 
 /wikipedia/en/Honey_usage_in_recovering_the_wounds 
 /wikipedia/en/Honey_collection 
 /wikipedia/en/Honey_dipper 
 /wikipedia/en/Honeydipper 
 /wikipedia/en/Honeyed 
 /wikipedia/en/Honeyed_water 
 /wikipedia/en/Honeying 
 /wikipedia/en/Honeys 
 /wikipedia/en/Honied 
 /wikipedia/en/Oxymellin 
 /wikipedia/en/Philippines_Honey 
 /wikipedia/en/Philippines_honey 
 /wikipedia/en/Raw_honey 
 /wikipedia/en/Wild_honeys 
 /wikipedia/en_id/14361 
 /wikipedia/en_title/Honey 
 /wikipedia/es/Miel 
 /wikipedia/es_id/42594 
 /wikipedia/es_title/Miel 
 /wikipedia/et/Mesi 
 /wikipedia/et_id/73832 
 /wikipedia/et_title/Mesi 
 /wikipedia/fa/$0639$0633$0644 
 /wikipedia/fa_id/88164 
 /wikipedia/fa_title/$0639$0633$0644 
 /wikipedia/fi/Hunaja 
 /wikipedia/fi/Tekohunaja 
 /wikipedia/fi_id/27433 
 /wikipedia/fi_title/Hunaja 
 /wikipedia/fr/Cristallisation_$0028apiculture$0029 
 /wikipedia/fr/Cristallisation_du_miel 
```

note there are keys pointing to all of the language Wikipedias.  The `/?lang/` ones can be interpreted as labels in that they are the names of other pages in Wikipedia that redirect to this page.  Most are good but some are superbad.  There are also the `/?lang_title/` keys that are the canonical title from Wikipedia,  which is almost always a good title to display.  Note the `/?lang_id/` fields point to the document id that is the real primary key of Wikipedia.

You can use these keys to link back to Wikipedia or DBpedia or you can undo the character escaping of the keys and use them as labels.  I'm sure you can think of many other ways to express it that would be better,  but this data satisfies the most critical requirements of the job and is well-populated.

## Label Lookup in SPARQL

As a relational database programmer I got in the habit of writing code like

```
SELECT id,title,price,shipping,taxes,inventory_count FROM product WHERE product_type='z'
```

if I was trying to draw a list of things.  It's tempting to try this in SPARQL but you have to be careful.  Since :BaseKB contains multiple `rdfs:label(s)` for a given subject,  you get an explosion in the size of the result set you get back,


```
```




