Here is a simple test example where I'm running just one tiny slice of the data.

```
haruhi run job -clusterId tinyAwsCluster -jarId bakemonoJar smushObject -input s3n://o2dbpedia/3.9/en/page_links_en/page_links_en00.gz -sameAs s3n://basekb-sandbox/dbpediaMap/ -output s3n://basekb-sandbox/smushObjectTinyTest -R 1
```