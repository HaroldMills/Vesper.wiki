This is an evolving collection of notes on the design of the NFC software.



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
