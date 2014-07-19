## Archive Queries

We would like to support very general queries on archives concerning
clip counts and clips, and there will be archive methods like
`get_clip_counts` and `get_clips` to support such queries.
However, I expect that we will frequently restrict queries to a
particular station, so it might be good to provide parallel query
methods on the `Station` class.
