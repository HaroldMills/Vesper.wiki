## Contents

1. [Introduction](#introduction)
2. [`vcl` Command Line Syntax](#vcl-command-line-syntax)
3. [`vcl` Command Line Examples](#vcl-command-line-examples)
4. [Getting Help](#getting-help)
5. [Specifying an Archive](#specifying-an-archive)

## Introduction

Vesper 0.1 includes a program called `vcl` that is invoked from a Windows command prompt or Unix terminal. In Vesper 0.2 and above the functionality of `vcl` is incorporated into the Vesper client.

You can use `vcl` to perform a variety of operations on Vesper archives. For example, you can use `vcl` to:

1. Create an archive.
2. Run one or more detectors on one or more recordings, archiving the resulting clips.
3. Automatically classify archived clips.
4. Export archived clips to .wav files.
5. Export clip metadata and measurements to a .csv file.

## `vcl` Command Line Syntax

`vcl` employs a simple, uniform command line syntax. The script is always invoked with a command line of the form:

    vcl <command> [<positional arguments>] [<keyword arguments>]

where:

1. `<command>` is a required command, for example `create`, `detect`, `classify`, or `export`.

2. `<positional arguments>` is a sequence of positional arguments. The number (possibly zero, as suggested by the square brackets) and types of the arguments are determined by the command. When a command has positional arguments, they are required and must be specified in a particular order.

3. `<keyword arguments>` is a sequence of keyword arguments. Keyword arguments differ from positional arguments in that each has two parts, a *name* and a *value* (or, in some cases, multiple values) instead of only a value, they may be optional (though some are required), and their order is more flexible (though in some cases the order may matter). The name and value type of an argument are determined by the command. The name of a keyword argument must be preceded by two dashes (`--`) in a command line, but the dashes are not considered part of the name.

## `vcl` Command Line Examples

An example of a relatively simple command line is:

    vcl create --archive-data archive_data.yaml

Here the command is `create`. The `create` command takes no positional arguments, but one optional argument is supplied whose name is `archive-data` and whose value is `archive_data.yaml`.

A more complicated command line is:

    vcl detect "Old Bird" --detectors Tseep Thrush --input-mode File --input-paths "C:\Sound Files\Station_20150501_200000.wav" --archive "C:\Vesper Archives\Spring 2015"

In this example, the command is `detect`. The `detect` command takes a single positional argument, whose value in this case is `"Old Bird"`. The command line specifies four keyword arguments, whose names are `detectors`, `input-mode`, `input-path`, and `archive`. Note the use of double quotes to surround argument values that include spaces (as in `"Old Bird"`), as well as the omission of quotes from argument values that do not include spaces (as in `Tseep`). One can include quotes where they are not needed (for example, one could specify `"Tseep"` instead of `Tseep`) if desired. Note also that a keyword argument may accept more than one value. For example, in the above command line the `--detectors` keyword argument is provided with two values, `Tseep` and `Thrush`.

## Getting Help

To get help for `vcl`, invoke it with no arguments:

    vcl

or with the `help` command:

    vcl help

You can get more detailed help for a specific command by including the command after `help`. For example:

    vcl help detect

or even:

    vcl help detect "Old Bird"

## Specifying an Archive

All commands that operate on a single archive support an optional `--archive` keyword argument that specifies the path of the archive directory. If the argument is not provided, it is assumed that the archive directory is the current working directory of the command prompt or shell in which the command was issued. So if you will perform a series of operations on an archive, it may be simplest to `cd` to the archive directory in your command prompt or terminal and then issue commands from there.