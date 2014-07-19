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
