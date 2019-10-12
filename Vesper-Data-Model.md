# Vesper Data Model

## Introduction
Vesper stores the data of an acoustic monitoring project in a *Vesper archive*. An archive includes both audio data and metadata pertaining to them. This page provides an overview the kinds of data stored in a Vesper archive and how they relate to each other. The separate [Vesper Archive Directory Structure](https://github.com/HaroldMills/Vesper/wiki/Vesper-Archive-Directory-Structure) page describes how archives are stored in filesystem directories.

## Recordings, Clips, and Annotations

There are two types of audio data that can be stored in a Vesper archive: recordings and clips. A *recording* comprises audio data from one continuous time interval in one or more *channels*. For example, a *mono* recording has a single channel and a *stereo* recording has two channels. All of the channels of a recording have exactly the same number of audio *samples* covering exactly the same time interval. Each sample of a recording channel is a single number that indicates the sound pressure measured by a microphone at a particular time. A *clip* is a continuous portion of one recording channel.

[TODO: Add figure showing recording and clips.]

In most monitoring scenarios, recordings tend to be much longer than clips. For example, for night migration monitoring a recording often lasts for an entire night and a clip usually has a duration of less than a second. The basic idea is for each clip to contain a single acoustic event from a single recording channel, for example a bird call.

Vesper supports several different options for storing recording and clip metadata and audio data in an archive. Under all of the options, the archive stores *metadata* for both recordings and clips. These metadata include, for example, the location, start time, and duration of a recording, and the recording channel, start time, and duration of a clip. The options vary, however, according to whether or not the archive stores the audio data of recordings (with each recording stored in one or more WAV files), instead of just the metadata, and whether or not they store the audio data of clips separately (in one WAV file per clip) from any recording audio data that might be present.

For example, at present the most common scenario is for an archive to include recording audio files but not separate clip audio files. In this scenario, the audio data of clips are *not* stored separately from those of recordings, but rather are extracted from the recording audio data on the fly, as needed. This usually reduces the number of audio files stored in an archive drastically, since the number of clips in an archive is typically orders of magnitude larger than the number of recordings. The reduced number of files makes various file system operations, such as backing up an archive or determining its size on disk, much more efficient.

Another scenario is to omit recording audio data from an archive but include clip audio data. This almost always saves on disk space, since most recordings contain a lot of audio data that are not included in clips, but usually involves storing a much larger number of audio files, since there are usually many more clips than recordings in an archive. This scenario is used to save on storage costs when making an archive available in the cloud, or for older monitoring efforts that retained clip audio data but not recording audio data.

In the rest of this documentation, we will assume the first of the above scenarios, in which the archive includes recording audio data from which clip audio data are extracted on the fly. We recommend this scenario for most monitoring efforts.

An *annotation* is a bit of information associated with a clip. Each annotation has a *name* and a *value*. For example, clips are classified by setting their `Classification` annotation value to a string value like "Call" or "Noise". In principle, a clip can have any number of annotations associated with it, but at present Vesper uses only two annotation names, `Classification` and `Detector Score`.

## Stations and Devices

## Processors

## Recording
### Recording
### Recording Channel
### Recording File
## Clip
## Annotation
### Annotation Info
### String Annotation
### String Annotation Edit
## Tag
### Tag Info
### Tag
### Tag Edit
## Station
## Device Model
### Device Model
### Device Model Input
### Device Model Output
## Device
### Device
### Device Input
### Device Output
## Station Devices
## Device Connections
## Processor
## Job
