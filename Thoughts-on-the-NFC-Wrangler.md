The following is a note in progress.

Two wrangler functions:

- integrity checking
- archiving

The wrangler puts existing NFC data into an archive so it can be accessed by the viewer and whatever other NFC Tools we create. That's not a sexy job, but it is a very important one. The wrangler must check the integrity of the data to be archived and display informative messages when problems are found. And, of course, it must maintain the integrity of the data that it archives.

The existing wrangler is a single script that is somewhat specific to Old Bird data. I'm wondering if it might be a good idea to break it into a set of smaller programs, and perhaps eventually a set of plugins to a GUI wrangler, in order to better separate concerns, including ones specific to Old Bird.

The basic wrangler function is to walk a directory hierarchy and process clip files. For each clip file that it finds, it must try to identify the station, detector, time, and class of the clip. The station, detector, and time are required for the archive, while the clip class is optional.
