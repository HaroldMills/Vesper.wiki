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
