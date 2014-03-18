Here is a simple test example where I'm running ``smushObject`` on just one tiny slice of the data:

```
haruhi run job \
   -clusterId tinyAwsCluster \
   -jarId bakemonoJar smushObject \
   -input s3n://o2dbpedia/3.9/en/page_links_en/page_links_en00.gz \
   -sameAs s3n://basekb-sandbox/dbpediaMap/ \
   -output s3n://basekb-sandbox/smushObjectTinyTest \ 
   -R 1
```

The following smushes the object of the the whole data set

```
haruhi run job \
   -clusterId smallAwsCluster \
   -jarId bakemonoJar smushObject \
   -input s3n://o2dbpedia/3.9/en/page_links_en/ \
   -sameAs s3n://basekb-sandbox/dbpediaMap/ \
   -output s3n://basekb-sandbox/smushObjectAll \
   -R 4
```

Now we need to smush the subject

```
haruhi run job \
  -clusterId smallAwsCluster \
  -jarId bakemonoJar smushSubject \
  -input s3n://basekb-sandbox/smushObjectAll \
  -sameAs s3n://basekb-sandbox/dbpediaMap/ \
  -output s3n://basekb-sandbox/smushBothAll \
  -R 4
```