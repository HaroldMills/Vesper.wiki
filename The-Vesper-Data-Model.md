# Wiki Contents

## Vesper Overview

Vesper is a web application comprising a *server* and a *client*.

Vesper stores data in an *archive*, and allows you to view and process the data. The data include audio data and metadata, a complete history of how archive data were processed, and application configuration settings.

## Audio Data and Metadata

Recordings, clips, annotations, classifications, annotation constraints.

## Data Processing

Vesper supports four basic types of operations on archive data: import, view, process, export. Commands, jobs, job logs.

## Application Configuration

Archive Settings, Preferences, Presets.

## The Archive Directory

# The Vesper Data Model

Vesper is based on a specific model of acoustic data and how those data are processed. This page provides an overview of that model, describing the entities of the model and how they relate to one another. It does not describe the practical matter of how Vesper stores data. That topic is covered in a [separate page](https://github.com/HaroldMills/Vesper/wiki/The-Archive-Directory). We recommend reading that page after this one, since it assumes an understanding of the material described in this page.

![](https://docs.google.com/drawings/d/e/2PACX-1vRVcQRUohyKHy4fEdHJegCVCVQDQzV-TwVJaGoAR9CVRVtFwswtreTrRqFV5cIxi-UZszPirw5AV9hb/pub?w=861&h=597)

## Vesper Archives

Vesper stores the data of an acoustic monitoring project in an *archive*. An archive is a collection of audio data, related metadata, and software configuration settings.

[[[

The audio data are stored in WAV audio files and the metadata are stored in a relational database. Various kinds of configuration data, mostly for customizing Vesper's user interface, are stored in YAML text files.

By default, Vesper stores all of the data of an archive in a single file system directory, called an *archive directory*, on the server. Each archive is stored in its own directory, completely separate from other archives. Vesper can optionally store the audio data of an archive in one or more directories outside of the archive directory, and those directories can even be stored on one or more separate disks. Archive directories are described in more detail in a [separate page](https://github.com/HaroldMills/Vesper/wiki/The-Archive-Directory).

]]]

## The Vesper Server and Client

Vesper is a *client/server* web application, which means that it comprises two parts, a *server* and a *client*. The server runs on one computer to provide access to a Vesper archive stored on that computer to one or more clients. Each client runs in a web browser like Google Chrome, Mozilla Firefox, or Microsoft Edge and provides the user interface that allows users to interact with the archive on the server. A client can run on the same computer as the server, or on a different one.

The client/server application architecture supports a wide variety of usage scenarios. For example, in one scenario a single person might use Vesper by running both the server and the client on their laptop computer to analyze a set of audio recordings. In another scenario, a group of researchers who share a lab might run the server on a workstation in that lab. Any number of the researchers could then run the client on their own computers within the lab, connecting to the server via the lab's local area network. In a third scenario, the server might run in the cloud on a computer provided by by Amazon Web Services or Google Cloud, and a geographically distributed group of citizen scientists and researchers might access it over the internet by running the client on their home and/or work computers.

## Recordings, Clips, and Annotations

There are two types of audio data that can be stored in a Vesper archive: recordings and clips. A *recording* comprises audio data from one continuous time interval in one or more *channels*. For example, a *mono* recording has a single channel and a *stereo* recording has two channels. All of the channels of a recording have exactly the same number of audio *samples* covering exactly the same time interval. Each sample of a recording channel is a single number that represents the sound pressure measured by a microphone at a particular time. A *clip* is a continuous portion of one recording channel.

[TODO: Add figure showing recording and clips.]

In most monitoring scenarios, recordings are much longer than clips. For example, for night migration monitoring a recording often lasts for an entire night while a clip usually has a duration of less than a second. The basic idea is for each clip to contain a single acoustic event from a single recording channel, for example a bird call.

Vesper supports several different options for storing recording and clip metadata and audio data in an archive. Under all of the options, the archive stores *metadata* for both recordings and clips. These metadata include, for example, the location, start time, and duration of a recording, and the recording channel, start time, and duration of a clip. The options vary, however, according to whether or not the archive stores the audio data of recordings (with each recording stored in one or more WAV files), instead of just the metadata, and whether or not they store the audio data of clips separately (in one WAV file per clip) from any recording audio data that might be present.

For example, at present the most common scenario is for an archive to include recording audio files but not separate clip audio files. In this scenario, the audio data of clips are *not* stored separately from those of recordings, but rather are extracted from the recording audio data as needed, or "on the fly". This usually reduces the number of audio files stored in an archive drastically, since the number of clips in an archive is typically orders of magnitude larger than the number of recordings. The reduced number of files makes various file system operations, such as backing up an archive or determining its size on disk, much more efficient.

Another scenario is to omit recording audio data from an archive but include clip audio data. This almost always saves on disk space, since most recordings contain a lot of audio data that are not included in clips, but usually involves storing a much larger number of audio files, as described above. This scenario is used to save on storage costs when making an archive available in the cloud, or for older monitoring efforts that retained clip audio data but not recording audio data.

In the rest of this documentation, we will assume the first of the above scenarios, in which the archive includes recording audio data from which clip audio data are extracted on the fly. We recommend this scenario for most monitoring efforts.

An *annotation* records some information associated with a clip. Each annotation has a *name* and a *value*. For example, clips are classified by setting their `Classification` annotation value to a string value like "Call" or "Noise". In principle, a clip can have any number of annotations associated with it, but at present Vesper uses only two annotation names, `Classification` and `Detector Score`.

## Stations and Devices

A Vesper *station* is a place where recordings are made. A station has a location (latitude and longitude) and associated recording devices. The devices associated with a station can change over time, for example if a defective microphone is replace with another. A station's location cannot change.

A Vesper recording *device* is a piece of recording equipment. At present, Vesper supports *recorder* and *microphone* devices. A recorder is an audio recording device such as an autonomous recording unit (ARU) or a personal computer with an audio input. A microphone is, well, a microphone. Each recording device has a *device model* and a serial number.

A device model has a model name and manufacturer. Examples of ARU device models that might appear in a Vesper archive include the [Swift](https://www.birds.cornell.edu/brp/swift/), produced by the [Center for Conservation Bioacoustics](https://www.birds.cornell.edu/brp/) at the [Cornell Lab of Ornithology](https://www.birds.cornell.edu/home/), and the [Song Meter](https://www.wildlifeacoustics.com/products/song-meter-sm4), produced by [Wildlife Acoustics](https://www.wildlifeacoustics.com/). An example of a microphone device model is the [21c](http://oldbird.org/21c.htm) produced by [Old Bird](http://oldbird.org/).

A Vesper archive keeps track of a set of stations and a set of devices, and it keeps track of which devices were in use at each station over time, and how the devices were connected to each other (in particular, which microphones were connected to which recorder inputs). This allows Vesper to keep track of the location at which each recording was made, and which microphone was used to record each recording channel. Vesper uses this information to process and display data, for example to run a detector on the portion of a recording extending from sunset to sunrise, or to display clips recorded with a particular microphone at a particular station.

## Processors

A Vesper *processor* is software that performs some operation on either a recording or a clip. Vesper currently supports two types of processors. A *detector* scans through a recording for certain kinds of acoustic events, and creates a clip for each event it finds. For example, Vesper offers several detectors that attempt to find nocturnal flight calls in recordings. An *annotator* inspects a clip and optionally edits its annotations, creating new ones and/or modifying existing ones. For example, a *classifier* is an annotator that attempts to classify a clip, for example to indicate whether or not it contains a nocturnal flight call, or, assuming it contains such a call, to indicate the bird species that produced the call.

## Commands, Jobs, and Logs

Vesper processes data by executing *commands*...
The execution of a particular command, with values specified for all of its settings, is called a *job*...
Text output from each job is collected in a *job log*, or just *log* for short.
