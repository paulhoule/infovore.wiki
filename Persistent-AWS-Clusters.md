This is a new feature as of `t20140116`.

## Creating a persistent cluster

You can create a persistent cluster like so

```
haruhi run newPersistentCluster -clusterId tinyAwsCluster
```

the cluster ID gets written to stdout.

## Running a job against a persistent cluster

Simply specify the `-runningCluster` argument with the AWS cluster Id.

```
haruhi run job -runningCluster j-AUYR956PFLVQ -jarId telepath inBloomFilter -input s3n://wikimedia-pagecounts/2008/2008-01/pagecounts-20080101-000000.gz -bloomFilter s3n://wikimedia-summary/test/firstBloom/part-r-00000 -k 7 -output s3n://wikimedia-summary/test/thirdBloomOut
```

You can also save typing and mistakes by setting the `RUNNING_CLUSTER` environment variable

```
export RUNNING_CLUSTER=j-AUYR956PFLVQ
haruhi run job -jarId telepath inBloomFilter -input s3n://wikimedia-pagecounts/2008/2008-01/pagecounts-20080101-000000.gz -bloomFilter s3n://wikimedia-summary/test/firstBloom/part-r-00000 -k 7 -output s3n://wikimedia-summary/test/thirdBloomOut
```

Note that flows (multiple job steps) are not currently supported by persistent clusters.

## Terminating a cluster

When you are done with your cluster,  write

```
haruhi run killPersistentCluster -runningCluster j-AUYR956PFLVQ
```