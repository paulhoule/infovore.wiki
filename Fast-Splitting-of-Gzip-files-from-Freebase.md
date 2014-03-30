I've been told that the Freebase gzip dump actually contains segments that were compressed individually,  so it ought to be possible to split the file without doing decompression+recompression,  which would be good.

As for the byte pattern to look for see,  I did a hexdump on the beginning of the 2014-03-30 dump,  and it looks like

```
00000000  1f 8b 08 00 00 00 00 00  00 00 cc bd 5d af 20 37  |............]. 7|
00000010  92 1d f8 3c fe 15 0d cf  f3 48 c9 6f 72 61 0c 16  |...<.....H.ora..|
00000020  b0 d7 c0 3e ec ae 1f fc  4e 14 c9 4a b2 32 93 54  |...>....N..J.2.T|
00000030  32 33 45 26 f9 eb f7 56  4f f7 8c c7 b0 47 a5 91  |23E&...VO....G..|
```

There is a specification of the file format here:

http://www.gzip.org/zlib/rfc-gzip.html

The first two bytes the correct ID1 and ID2 characters,  the 08 indicates the compression method and then we have 7 bytes full of zeros because no flags have been set,  no modification time set,  etc.

This is pretty comfortable because the trigger sequence is 10 bytes,  so the probability of it being matched by a random byte sequence is low,  and really I don't know if deflate ever emits that many zeros in a row.  (If we do a really primitive analysis,  the odds of any 10 byte sequence matching this is 2^-80,  and even if we had something like 2^35 independent chances to emit that byte sequence,  the odds of one matching are 2^-45;  I think the odds just go down if we consider that the aren't independent because they overlap)

A fast scan that separates blocks based on this and puts them into different files ought to work and not even require compression/decompression.