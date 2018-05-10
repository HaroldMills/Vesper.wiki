# Vesper Archives: Directory Structure

## Introduction
A Vesper archive is stored in an *archive directory*. The archive directory has a particular structure, with particular files and subdirectories. This page describes the contents and layout of an archive directory.

## Archive Settings File
The optional `Archive Settings.yaml` file of an archive directory contains settings describing the format of an archive. All of the settings are optional, and revert to default values if not specified in the file or if the file is absent.

## Archive Database
The core of a Vesper archive is the *archive database*. The archive database is a relational database containing several tables describing the recordings, clips, stations, devices, etc. of the archive. The archive database is stored in the file `Archive Database.sqlite` of the archive directory.

## Recordings Directory
Some Vesper archives include the audio data of their recordings in *recording files*, while others include only the recordings' metadata. Examples of the latter include older archives for which there never were recording files, only clip files extracted from ephemeral audio streams, and cloud archives from which recording files are excluded to reduce storage costs.

When a Vesper archive includes recording files they are stored in one or more *recording directories*. By default, there is a single recording directory, the `Recordings` subdirectory of the archive directory. When recordings are stored elsewhere, however, the paths of their directories can be specified with the `recording_directories` setting of the archive settings file. For example, if an archive includes a large number of recordings stored on one or more disks separate from the disk that holds the archive directory, the paths of those disks can be specified with the `recording_directories` setting.

## Clips Directory
The `Clips` subdirectory of the archive directory contains the audio data of the clips of the archive. This directory should be modified only indirectly via the Vesper user interface (for example, by running a detector on a recording) and not directly (for example, via a Windows Command Prompt or Windows Explorer window, or via a macOS terminal or Finder window).

## Preferences File
The `Preferences.yaml` file of the archive directory contains settings pertaining to the Vesper user interface, for example default preset names and default form field values.

## Presets Directory
A `preset` is a collection of related settings. Vesper supports a number of different types of presets. For example, a `clip album settings` preset contains settings that configure the appearance of a clip album, while a `clip album commands` preset contains key bindings that map key sequences to clip album commands, say for navigating through the pages of a clip album or classifying its clips.

The `Presets` subdirectory of the archive directory contains subdirectories for various preset types, with each of those subdirectories containing presets of its type. For example, the `Clip Album Settings` subdirectory contains `clip album settings` presets, while the `Clip Album Commands` subdirectory contains `clip album commands` presets. Each preset is stored in a YAML file in the appropriate directory.

