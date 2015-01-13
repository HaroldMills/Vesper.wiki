Archive operations

For scalability, at least some types of archive operations will be limited
in scope, including queries that get clips or clip counts and queries that
delete clips. I'm inclined to start with the rule that such queries should
be limited to a single station and detector, and that archives should be
limited in temporal extent, for example to a single season (spring or fall)
or a single year.

Note that certain queries, for example one that deletes all data for a
particular station, cannot be so limited. Such queries, however, can be
implemented in terms of the limited ones.

Specific archive operations:

* Get stations
* Get detectors
* Get clip classes
* Get clip counts
* Get clips

* Add station
* Add detector
* Add clip class
* Add clip

* Modify station
* Modify detector
* Modify clip class
* Modify clip

* Delete station
* Delete detector
* Delete clip class
* Delete clips

The implementation of some operations may result in multiple operations,
e.g. database queries, behind the scenes.


We will eventually need *agent*, *classification*, and *comment* entities.
An agent is either a person or an algorithm. A classification assigns a clip
to a clip class, and has an associated agent and time. A comment refers to
one or more entities (including other comments, though not itself) and has
an agent and a version history.

There are two basic types of metadata, *measurements* and *annotations*.
The difference between the two is that measurmenets are (in principle,
at least) reproducible while annotations may not be. So a number produced
by a particular version of an algorithm is a measurement, while a
classification produced by a person is not. Annotations can have change
histories, while measurements cannot. There may, however, be measurements
made by different versions of the same algorithm.

Is there some term that encompasses both measurements and annotations?

We should record version histories for annotations.

Are comments just annotations?

An algorithmic agent has a name as well as an algorithm name, version number,
and parameters.

A human agent has a name and perhaps other information, like an email address
and password.

What about continuous recordings, and clips that refer to them?

What about multi-channel or multi-microphone recordings, and clips from
different channels or microphones that record the same vocalization?

What about separate collections of metadata derived from the same data,
for example "Joe's Classifications, Second Pass"?

What is the difference between *data* and *metadata*? For example, what
would one call clips that refer to segments of continuous recordings, as
opposed to clips that have been extracted from continuous recordings?
Is this distinction really important? It may help to think in terms of
directed graphs of entities.

The term "provenance" may be useful.
