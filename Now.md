Weekly releases of Basekb Now are stored in the following location

```
s3://basekb-now/{year}-{month}-{day}-{x}-{y}
```

where `{x}` and `{y}` are usually `00`.  The most recent :BaseKB Now edition,  as I write this,  is

```
s3://basekb-now/2013-10-13-00-00/
```

:BaseKB Now is broken into a number of files to allow parallel processing and selective download of the facts that you need.  The tree structure looks like

```
rejected/
  sieved/
    a/
    description/
    key/
    keyNs/
    label/
    links/
    name/
    notability/
    notableForPredicate/
    other/
    text/
    webpages/
```




```