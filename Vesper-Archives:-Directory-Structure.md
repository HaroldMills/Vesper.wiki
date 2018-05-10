# Vesper Archives: Directory Structure

## Introduction
A Vesper archive is stored in an *archive directory*. The archive directory has a particular structure, with particular files and subdirectories. This page describes the contents and layout of an archive directory.

## Archive Settings File
The optional `Archive Settings.yaml` file of an archive directory contains settings describing the format of an archive. All of the settings are optional, and revert to default values if not specified in the file or if the file is absent.

## Archive Database
The core of a Vesper archive is the *archive database*. The archive database is a relational database containing several tables describing the recordings, clips, stations, devices, etc. of the archive. The archive database is stored in the file `Archive Database.sqlite` of the archive directory.

## Recordings Directory
Vesper optionally stores the audio data of a recording in one or more *recording files*. Some Vesper archives include the audio data of their recordings, while others include only the recordings' metadata. Examples of the latter include older archives for which there never were recording files, only clip files extracted from a real-time audio stream, and cloud archives from which recording files are excluded to reduce storage costs.



## Clips Directory
## Preferences File
## Presets Directory
