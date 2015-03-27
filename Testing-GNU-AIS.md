## With a raw AIS data file

```
wget "https://github.com/freerange/ais-on-sdr/wiki/example-data/helsinki-210-messages.raw"

gnuais -l helsinki-210-messages.raw
```

If everything's working as expected then you should see lots of output similar to:

```
ch A type 4 mmsi 002300047: date 2008-10-30 time 06:03:51 lat 60.204025 lon 25.625364 (!AIVDM,1,1,,A,402<HSiuRg63k1mCKVRLg<Q00L1=,0*26)
```
