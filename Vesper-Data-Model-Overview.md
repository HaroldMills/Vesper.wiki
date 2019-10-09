# Vesper Data Model Overview

## Introduction
Vesper stores the data of monitoring project in a *Vesper archive*. An archive includes both audio data and metadata pertaining to them. This page provides an overview the kinds of data stored in a Vesper archive and how they relate to each other. The separate [Vesper Archive Directory Structure](https://github.com/HaroldMills/Vesper/wiki/Vesper-Archive-Directory-Structure) page describes how archives are stored in filesystem directories.

## Recordings and Clips

There are two types of audio data that can be stored in a Vesper archives: recordings and clips. A *recording* is a continuous audio recording comprising one or more *channels*. For example, a monaural recording has a single channel and a stereo recording has two channels. The channels of a recording have exactly the same number of audio samples covering exactly the same time period. A *clip* is a continuous portion of one recording channel.

For night migration monitoring, recordings typically have durations of hours while clips typically have durations of hundreds of milliseconds. The basic idea is for each clip to contain a single acoustic event, such as a nocturnal flight call.

metadata in db, audio data on disk.

The audio data of recordings are stored in *recording files* on disk. At this time the only supported recording file format is WAV. 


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
