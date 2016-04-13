## Welcome to Vesper!

If you've found your way here, you're probably interested in installing Vesper to try it out. We encourage this, and would greatly appreciate any feedback you can offer to help guide further Vesper development. That said, please keep in mind that Vesper is not yet very mature, so installation is not yet as simple as we hope to make it eventually, and once you get Vesper running you'll probably notice that various features you might like to see are missing. Still, we think that Vesper is potentially useful as is, and we're eager for your feedback, so we encourage those willing to tolerate a possibly bumpy ride to give it a try.

## Contents
* [Background](#background)
* [To Install Vesper](#to-install-vesper)
* [To Update Vesper](#to-update-vesper)
* [To Install the Vesper Example Archive](#to-install-the-vesper-example-archive)

## Background

The instructions on this page assume that you will use Vesper in conjunction with either the [Anaconda](https://docs.continuum.io/anaconda) or the [Miniconda](http://conda.pydata.org/miniconda.html) Python 3 distribution. Note that Vesper requires Python 3: it cannot run on Python 2 interpreters.

Anaconda and Miniconda are both free and open source, and are offered by [Continuum Analytics](https://www.continuum.io), a software company that specializes in scientific applications of the Python programming language. Anaconda includes many third-party Python packages, some of which Vesper uses but many of which it doesn't. Miniconda includes only a minimal set of Python packages.

Anaconda and Miniconda both include a command line program called [Conda](http://conda.pydata.org/docs/index.html). You can use Conda to install, update, and remove Vesper and other Python packages from your Anaconda or Miniconda installation.

**Note for more advanced users:** You can also use Conda to manage multiple Python *environments* within an Anaconda or Miniconda installation, where each environment contains its own Python interpreter and set of Python packages. Different environments can contain different interpreter versions and/or different sets of Python packages. Environments are useful for many purposes, including running Python packages that require different interpreter versions or isolating a set of packages used for one purpose (monitoring nocturnal bird migration, say) from another set of packages used for a different purpose (doing some unrelated GIS work, say). The instructions provided on this page assume that Vesper is installed in the so-called *root* Anaconda or Miniconda environment. If you would prefer to install Vesper into its own, non-root environment, see the [conda documentation](http://conda.pydata.org/docs/index.html), especially the [Managing environments](http://conda.pydata.org/docs/using/envs.html) section, and modify the instructions below accordingly.

## To Install Vesper

1. Download either the [Anaconda](https://www.continuum.io/downloads) or the [Miniconda](http://conda.pydata.org/miniconda.html) Python 3 distribution and install it on your computer.

2. Open a Windows command prompt or a Unix shell and type the command:

        conda install -c astropy -c haroldmills vesper

    Conda will display a list of packages that it proposes to install into your Anaconda or Miniconda distribution, including the `vesper` package and any third-party packages that Vesper needs but you don't already have. Press the `Return` key to accept.

3. Create a *Vesper home directory*. This is a directory where Vesper stores preferences, presets, and log files. By default, Vesper expects its home directory to be a subdirectory of your user home directory called `Vesper`. For example, on my Windows computer my default Vesper home directory is `C:\Users\Harold\Vesper` and on my Mac OS X computer it is `/Users/Harold/Vesper`. You can tell Vesper to use a different home directory, however, by setting the `VESPER_HOME` environment variable to the path of that directory. The only requirement for the directory is that you have write permission for it.

    Your Vesper home directory should contain a preferences file called `Preferences.yaml` and a presets directory called `Presets`. A simple way to create these is to copy the contents of the [Vesper home directory template](zzz) into your Vesper home directory. You can then edit the template preferences and preset files if you wish to customize the behavior of Vesper. Note that the template and preset files are all [YAML](https://en.wikipedia.org/wiki/YAML) files, so their contents must conform to certain syntactic rules. The template should suffice as is for viewing the Vesper Example Archive.

## To Update Vesper

Open a Windows command prompt or a Unix shell and type the command:

    conda update vesper

Conda will display a list of packages that it proposes to update and/or install in your Anaconda or Miniconda distribution, including the `vesper` package and perhaps others on which Vesper depends. Press the `Return` key to accept.

## To Install the Vesper Example Archive

1. Download the Vesper example archive zip file using the *Download ZIP* button on the [main Vesper example archive page](https://github.com/HaroldMills/Vesper-Example-Archive). Note that the download may take awhile since the zip file size is about 70 MB.

2. The zip file contains a single directory called `Vesper-Example-Archive-master`. Feel free to move this directory wherever you want and/or rename it. For example, I rename it `Vesper Example Archive` and move it into an existing directory on my desktop called `NFC` that contains additional NFC-related material.

3. To open the example archive in the Vesper viewer, from a command prompt, batch file, or shell script issue a command of the form:

        vesper_viewer --archive <path to example archive>

    For example, on Windows I might run:

        vesper_viewer --archive "C:\Users\Harold\Desktop\NFC\Vesper Example Archive"

    or on Mac OS X I might run:

        vesper_viewer --archive "/Users/Harold/Desktop/NFC/Vesper Example Archive"

    You can see documentation for the Vesper viewer by invoking it with just the `-h` option:

        vesper_viewer -h

    Happy viewing!