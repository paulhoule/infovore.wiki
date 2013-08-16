You run freebaseRDFPrefilter like this

```
hadoop jar bakemono-*-job.jar run freebaseRDFPrefilter \inputFile \outputFile
```

the input file is an RDF file in the [https://developers.google.com/freebase/data](format published by Freebase), and the output format is industry standard N-Triples with some light processing that significantly reduces the mass of the Freebase data set as well as improving the compatibility of time and date information with RDF standard tools.

The output of the prefilter still contains invalid triples that can be removed with the [pse3](pse3) tool to produce :BaseKB Lime,  a product concise enough to consider loading into a triple store.