###vcl

Vesper includes a command line script called `vcl.py` that can be invoked from a Windows command prompt or Unix shell. Also included is a Windows batch file called `vcl.bat` and a bash shell script called `vcl` that make invoking `vcl.py` particularly simple on Windows and Unix, respectively. We will refer to these files collectively as `vcl`.

`vcl` provides a straightforward way to perform a variety of operations on Vesper archives. At present, these operations include archive initialization, data import, and NFC detection and archival. The supported operations will grow in the future to include archive initialization and editing, data import and export, NFC detection and classification, and others. Inspired by the popular `SoX` program for sound processing, which bills itself as the Swiss Army knife of sound processing programs, `vcl` aims to be the Swiss Army knife of Vesper archive management.

`vcl` employs a simple, uniform command syntax. The script is always invoked with a command line of the form

    <vcl> <command> [<positional arguments>] [<keyword arguments>]

where:

1. `<vcl>` is either `vcl.bat` or `vcl` depending on whether you are on Windows or Unix, respectively. In the following, when we indicate a command line we will write `vcl.bat`, but it should be understood that on Unix this would be `vcl`.

2. `<command>` is a required command, for example `init`, `import`, or `detect`.

3. `<positional arguments>` is a sequence of positional arguments. The number (possibly zero, as suggested by the square brackets) and types of the arguments are determined by the command. When a command has positional arguments, they are required and must be specified in a particular order.

4. `<keyword arguments>` is a sequence of keyword arguments. Keyword arguments differ from positional arguments in that each as a `name`, they may be optional (though some are required), and their order is more flexible (though in some cases the order may matter). The name and type of an argument is determined by the command.

An example of a relatively simple command line is:

    vcl.bat init archive_data.yaml

Here the command is `init`, which takes a single positional argument, in this case `archive_data.yaml`

A more complicated command line is:

    vcl.bat detect "Old Bird" --detectors Tseep Thrush --input-mode File --input-paths "C:\Sound Files\Station_20150501_200000.wav" --archive "C:\Vesper Archives\Spring 2015"

In this example, the command is `detect`, which takes a single positional argument, whose value in this case is `"Old Bird"`. The command line specifies four keyword arguments, whose names are `--detectors`, `--input-mode`, `--input-path`, and `--archive`. Note the use of double quotes to surround argument values that include spaces (as in `"Old Bird"`), as well as the omission of quotes from argument values that do not include spaces (as in `Tseep`). One can include quotes where they are not needed (for example, one could specify `"Tseep"` instead of `Tseep`) if desired. Note also that a keyword argument may accept more than one value. For example, in the above command line the `--detectors` keyword argument is provided with two values, `Tseep` and `Thrush`.

To see help for the Vesper command line script, invoke it with no arguments:

    vcl.bat

or with the `help` command:

    vcl.bat help

###Some practical matters

In order to run `vcl` by typing commands like the above, the appropriate batch file (`vcl.bat` on Windows) or shell script (`vcl` on Unix) must be on your executable path. On both Windows and Unix, this means that the directory containing the batch file or shell script must be included in the value of your `PATH` environment variable.

On Windows, you can edit the values of environment variables by opening the *User Accounts* control panel and selecting the *Change my environment variables* link. On Unix (assuming you are using the bash shell), you can edit environment variables in the file `.bash_profile` in your user home directory.

Once the appropriate directory is on your path, on Windows you should be able to run the Command Prompt program and type, say:

    vcl.bat

to have `vcl` print help for you. On Unix you should be able to open a terminal program and type:

    vcl

to do the same. We assume here that the shell script's permissions have been set to make it executable.

All `vcl` commands that operate on a single archive support an optional `--archive` keyword argument that specifies the path of the archive directory. If the argument is not provided, it is assumed that the archive directory is the current working directory of the command prompt or shell in which the command was issued. So if you will perform a series of operations on an archive, it may be simplest to `cd` to the archive directory in your command prompt or shell and then issue commands from there.