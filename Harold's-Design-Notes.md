This is an evolving collection of notes on the design of the NFC software.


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


## Partitioning Clips Within an Archive

For scalability, I expect to need to partition clips at some
level and, at the lowest implementation level at least, not permit
queries across partitions. The clips could be partitioned by
location, night, and class, and I suspect that given both how
data are collected and how they are used the two most natural
partitions would be first by station and then by night.


## Archive Queries

We would like to support very general queries on archives concerning
clip counts and clips, and there will be archive methods like
`get_clip_counts` and `get_clips` to support such queries.
However, I expect that we will frequently restrict queries to a
particular station, so it might be good to provide parallel query
methods on the `Station` class.


## Station Class Design

### Attributes

    name
    long_name
    location
    latitude
    longitude
    time_zone

### Methods

    get_night(time)

    get_local_time(time)

    get_utc_time(time)

    set_monitoring_intervals(night, intervals)

    get_monitoring_intervals(start_night=None, end_night=None)

    get_clip_counts(
        start_night=None, end_night=None,
        start_time=None, end_time=None,
        clip_classes=None, bin_size=1)

    add_clip(clip)

    get_clips(
        start_night=None, end_night=None,
        start_time=None, end_time=None,
        clip_classes=None)


## Design of Archive Classes

### Basic archive item attributes

    archive (may be `None`)
    id (archive-unique integer for item type, -1 iff archive is `None`)
    name
    
### Basic clip attributes (in addition to archive item attributes)

    station
    detector
    time
    sound (may be `None`)
    
    # Maybe this should not be considered a basic attribute.
    # We hope to support classification histories for multiple
    # classifiers (both human and automatic) in the future,
    # in which case I suspect we will want to make
    # classifications archive items in their own right.
    # But perhaps each clip will have a single authoritative
    # classification that is stored and retrieved with the
    # clip (e.g. in the clip table in a relational database
    # implementation) as well as a more extensive classification
    # history that can be retrieved separately? Need to consider
    # measurements and annotations as well.
    clip class (read/write, may be `None`)
    
### Derived clip attributes

    # This is more specific to NFC monitoring than I would like.
    # Could we either get rid of this or use something more generic
    # that would still allow us to query efficiently for clips
    # according to a date that is not necessarily the date of the
    # `time` attribute? Maybe we could just have a `date` attribute
    # that can be assigned independently of the `time` attribute.
    night
    
    duration
    
### Additional attributes for initial archive implementation

    file_path
    spectrogram (not sure this is really a good idea)


## Thoughts on the NFC Wrangler

The following is a note in progress.

Two wrangler functions:

- integrity checking
- archiving

The wrangler puts existing NFC data into an archive so it can be accessed by the viewer and whatever other NFC Tools we create. That's not a sexy job, but it is a very important one. The wrangler must check the integrity of the data to be archived and display informative messages when problems are found. And, of course, it must maintain the integrity of the data that it archives.

The existing wrangler is a single script that is somewhat specific to Old Bird data. I'm wondering if it might be a good idea to break it into a set of smaller programs, and perhaps eventually a set of plugins to a GUI wrangler, in order to better separate concerns, including ones specific to Old Bird.

The basic wrangler function is to walk a directory hierarchy and process clip files. For each clip file that it finds, it must try to identify the station, detector, time, and class of the clip. The station, detector, and time are required for the archive, while the clip class is optional.


## Archive Design Ideas

The `Archive.get_clips` and `Archive.get_clip_counts` methods might accept regular expressions for their `station_name`, `detector_name`, and `clip_class_name` arguments.

In cloud archive implementations, for scalability I suspect that we will want to be able to divide data between different servers according to station, detector, and time period. Unfortunately I believe this will constrain queries accordingly, at least at some level. Perhaps, though, we can build less constrained archives on top of more constrained ones so that the end user is minimally inconvenienced by the constraints.

The way we deal with clip counts needs further thought. Although these counts are implicit in the set of clips in an archive, I suspect it would be desirable to maintain them explicitly (and hence redundantly) to improve the performance of certain common queries. But then questions arise about updates to these redundant counts, e.g. how often should they be updated, and if they are not always kept up to date, are the resulting inconsistencies acceptable? Many archives will not change frequently or much after they are initially constructed, so I suspect that if it is duly accounted for inconsistency will not be a problem.
