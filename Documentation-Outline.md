# Documentation Outline

## Vesper

Vesper is software for acoustic monitoring. It has been used for...

What Vesper is, and what it isn't. It is a work in progress.

Two parts to this documentation: tutorial and somewhat more detailed documentation of Vesper's application architecture, data processing model, etc.

## Installation

## Tutorial

* Getting started
    * Install Vesper Tutorial Archive
    * Start server
    * Start client, visit archive
* Importing data
    * Import archive data
    * Import a recording
* Processing data
    * Run automatic detectors
    * Run an automatic classifier
    * Classify clips manually
* Exporting data
    * Export clip audio files
    * Export clip counts

## Application Architecture

Vesper is a web application comprising a *server* and a *client*. Figures of various usage scenarios.

## Data Processing

Vesper supports four basic types of operations on archive data: import, view, process, export. Commands, jobs, job logs.

![](https://docs.google.com/drawings/d/e/2PACX-1vRVcQRUohyKHy4fEdHJegCVCVQDQzV-TwVJaGoAR9CVRVtFwswtreTrRqFV5cIxi-UZszPirw5AV9hb/pub?w=861&h=597)

## Vesper Archives

Vesper stores data in an *archive*, and allows you to view and process the data. An archive includes audio data and metadata, a history of how those data were processed, and application configuration settings.

### Audio Data and Metadata

Recordings, clips, annotations, classifications, annotation constraints

### Data Processing

* Users and Processors
* Commands, Jobs, and Logs
* Clip creation data, annotation edit histories

### Application Configuration Settings

Archive Settings, Preferences, Presets.

### The Archive Directory
