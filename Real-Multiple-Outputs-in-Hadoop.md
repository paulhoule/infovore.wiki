# Why?

I think many people find MultiplesOutputs in Hadoop to be unsatisfying.  For one thing,  the implementation is completely different.

In the v2 API,  at least,  there is the problem that multiple outputs go into files like

```
/project/part-m-00000.gz
/project/alpha-m-00000.gz
/project/beta-m-00000.gz
```

instead of being able to send them to separate directories.

```
/mainOutput/
/alpha/
/beta/
```

Cascading and Pig can split up data and send it out into different paths,  so it's got to be possible.  This became Issue #25.

#



