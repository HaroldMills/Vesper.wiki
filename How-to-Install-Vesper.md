Welcome to Vesper! If you've found your way here, you're probably interested in installing Vesper to try it out. We encourage this, and would greatly appreciate any feedback you can offer to help guide further Vesper development. That said, please keep in mind that Vesper is not yet very mature, so installation is not yet as simple as it will be eventually, and once you get Vesper running you'll probably notice that many features you might like to see are missing. Still, we think that Vesper is potentially useful as is, and we're eager for your feedback, so we encourage those willing to tolerate a possibly bumpy ride to give it a try.

The instructions below are in two parts. The first describes how to install Vesper, and the second describes how to install the Vesper example archive and open it in the Vesper viewer.

To install Vesper:

1. Install either the [Anaconda](https://www.continuum.io/downloads) or the [Miniconda](http://conda.pydata.org/miniconda.html) Python 3 distribution on your computer. Anaconda and Miniconda are both free, and are both offered by Continuum Analytics, a software company that specializes in scientific applications of the Python programming language. Anaconda includes many third-party Python packages, some of which Vesper uses but many of which it doesn't, while Miniconda includes only a minimal set of Python packages.

2. Open a Windows command prompt or a Unix shell and type the command:

        conda install -c astropy -c haroldmills vesper

    This will install the `vesper` package into your Anaconda or Miniconda Python and any packages it needs that you don't already have.

3. Create a *Vesper home directory*. This is a directory where Vesper stores preferences, presets, and log files. By default, Vesper expects its home directory to be a subdirectory of your user home directory called `Vesper`. For example, on my Windows computer my default Vesper home directory is `C:\Users\Harold\Vesper` and on my Mac OS X computer it is `/Users/Harold/Vesper`. You can specify a different Vesper home directory, however, by setting the `VESPER_HOME` environment variable. The only requirement for the directory is that you have write permission for it.

Your Vesper home directory should contain a preferences file called `Preferences.yaml` and a presets directory called `Presets`. A simple way to create these is to copy the contents of the [Vesper home directory template](zzz) into your Vesper home directory. You can then edit the supplied preferences and preset files if you wish to customize the behavior of Vesper.

To install the Vesper example archive and look at it with the Vesper viewer:

1. Download the Vesper example archive zip file using the *Download ZIP* button on the [main Vesper example archive page](https://github.com/HaroldMills/Vesper-Example-Archive). Note that the download may take awhile since the zip file size is about 70 MB.

2. The zip file contains a single directory called `Vesper-Example-Archive-master`. Feel free to move this directory wherever you want and/or rename it. For example, I rename it `Vesper Example Archive` and move it into an existing directory on my desktop called `NFC` that contains additional NFC-related material.

3. To open the example archive in the Vesper viewer, from a command prompt, batch file, or shell script issue a command of the form:

        vesper_viewer --archive <path to example archive>

    For example, on Windows I might run:

        vesper_viewer --archive "C:\Users\Harold\Desktop\NFC\Vesper Example Archive"

    and on Mac OS X I might run:

        vesper_viewer --archive "/Users/Harold/Desktop/NFC/Vesper Example Archive"

    You can see documentation for the Vesper viewer script by invoking it with just the `-h` option:

        vesper_viewer -h

Happy viewing!
