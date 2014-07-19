## Archive Clip Counts

Many interesting questions can be answered from clip counts binned
by station, time, and class. How much space would this require?
Suppose our temporal bin size is T minutes, that an archive contains
data for 120 days, and that we maintain counts through 12 hours
of each day. Further suppose that each count requires B bytes to
store, and that we have C clip classes. Then the size of the counts
we have in an archive for each station is:

    N = 120 * (12 * 60 / T) * C * B

Some possibilities are:

      T        B        C        N         M

      1        1        40       3.5e6     350
      5        2        40       1.4e6     140
     10        2        40       6.9e5      69
     15        2        40       4.6e5      46
     30        2        40       2.3e5      23
     60        2        40       1.1e5      11

where the M column records how many megabytes of storage would
be required for counts for 100 stations over 10 years (with only
120 days in an archive for a given year).

What bin size would suffice for NFC research? It is possible that
we could store data for more than one bin size to support different
types of queries.
