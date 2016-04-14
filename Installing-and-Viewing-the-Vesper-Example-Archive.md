## Installing the Vesper example archive:

To install the Vesper example archive:

1. [Download the Vesper example archive zip file](https://github.com/HaroldMills/Vesper-Example-Archive/archive/master.zip). Note that the download may take awhile since the zip file size is about 70 MB.

2. Unzip the zip file. This will create a single directory called `Vesper-Example-Archive-master`. Feel free to move this directory wherever you want and/or rename it. For example, you might rename it to `Vesper Example Archive`.

## Viewing the Vesper example archive

To open the example archive in the Vesper viewer, from a command prompt, batch file, or shell script issue a command of the form:

    vesper_viewer --archive <path to example archive>

For example, on Windows one might run something like:

    vesper_viewer --archive "C:\Users\Harold\Desktop\NFC\Vesper Example Archive"

or on Unix:

    vesper_viewer --archive "/Users/Harold/Desktop/NFC/Vesper Example Archive"

You can see documentation for the Vesper viewer by invoking it with just the `-h` option:

    vesper_viewer -h
