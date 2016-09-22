## Contents
* [Background](#background)
* [Installing Vesper 0.1.3](#installing-vesper-013)
* [Installing Vesper 0.2](#installing-vesper-02)
* [Updating Vesper 0.2](#updating-vesper-02)

## Background

The instructions on this page assume that you will use Vesper in conjunction with either the [Anaconda](https://docs.continuum.io/anaconda) or the [Miniconda](http://conda.pydata.org/miniconda.html) Python 3 distribution. Note that Vesper requires Python 3: it cannot run on Python 2 interpreters. We recommend Anaconda and Miniconda mainly due to their superior package management functionality, which makes it relatively easy to install and maintain both Vesper and its dependencies. Anaconda and Miniconda also offer excellent environment management functionality, about which you can read more in the [Note for Advanced Users](#note-for-advanced-users) below.

Anaconda and Miniconda are both free and open source, and are offered by [Continuum Analytics](https://www.continuum.io), a software company that specializes in scientific applications of the Python programming language. Anaconda includes many third-party Python packages, some of which Vesper uses but many of which it doesn't. Miniconda is much smaller than Anaconda, including only a minimal set of Python packages.

Anaconda and Miniconda both include a command line program called [Conda](http://conda.pydata.org/docs/index.html). You can use Conda to install, update, and remove Vesper and other Python packages from your Anaconda or Miniconda installation.

#### Note for Advanced Users
You can also use Conda to manage multiple Python *environments* within an Anaconda or Miniconda installation, where each environment contains its own Python interpreter and set of Python packages. Different environments can contain different interpreter versions and/or different sets of Python packages. Environments are useful for many purposes, including running Python packages that require different interpreter versions and isolating a set of packages used for one purpose (monitoring nocturnal bird migration, say) from another set of packages used for a different purpose (doing some unrelated GIS work, say). The instructions provided on this page assume that Vesper is installed in the so-called *root* Anaconda or Miniconda environment. If you would prefer to install Vesper into its own, non-root environment, see the [conda documentation](http://conda.pydata.org/docs/index.html), especially the [Managing environments](http://conda.pydata.org/docs/using/envs.html) section, and modify the instructions below accordingly.

## Installing Vesper 0.1.3

To install Vesper 0.1.3:

1. Download and install either the [Anaconda](https://www.continuum.io/downloads) or the [Miniconda](http://conda.pydata.org/miniconda.html) Python 3 distribution.

2. Open a command prompt (on Windows) or terminal (on Unix) and type the command:

        conda install -c haroldmills pyqt=4 vesper=0.1.3

    Conda will display a list of packages that it proposes to install into your Anaconda or Miniconda distribution, including the `vesper` package and any third-party packages that Vesper needs but you don't already have. Press the `Return` key to accept.

3. [Download](https://raw.github.com/HaroldMills/Vesper/master/home/Vesper.zip), unzip, and install the example *Vesper home directory*. The Vesper home directory is where Vesper preference, preset, and log files are stored.

    By default, the Vesper home directory is a subdirectory of your user home directory called `Vesper`. For example, if your user name is `Mia`, your default Vesper home directory is `C:\Users\Mia\Vesper` (on Windows) or `/Users/Mia/Vesper` (on Unix). You can tell Vesper to use a different home directory, however, by setting the `VESPER_HOME` environment variable to the path of that directory. The only requirement for the directory is that you have write permission for it.

    Unzipping the downloaded example home directory creates a single directory called `Vesper`. To install this directory, just move it to wherever you have decided you want your Vesper home directory to be.

    Your Vesper home directory must contain a preferences file called `Preferences.yaml` and a presets directory called `Presets`. The example home directory includes examples of both of these that suffice for viewing the [Vesper example archive](https://github.com/HaroldMills/Vesper/wiki/Installing-and-Viewing-the-Vesper-Example-Archive). You can edit the examples to customize the behavior of Vesper.

## Installing Vesper 0.2

To install Vesper 0.2, open a command prompt (on Windows) or terminal (on Unix) and type the command:

    conda create -n vesper-0.2 -c haroldmills vesper=0.2

This command creates a new Conda environment called `vesper-0.2` that contains the most recent version (0.2.x, where x is an integer) of Vesper 0.2. After you issue the command, Conda will display a list of packages that it proposes to install in the `vesper-0.2` environment, including the `vesper` package and others on which Vesper depends. Press the `Return` key to accept.

## Updating Vesper 0.2

To update Vesper 0.2 to the most recent version, first make sure you are in the appropriate Conda environment. For example, if you installed Vesper 0.2 in an environment called `vesper-0.2`, you can change to that environment if needed by issuing the command:

    activate vesper-0.2

at a Windows command prompt, or the command:

    source activate vesper-0.2

at a Unix terminal.

Once you are in the appropriate Conda environment, you can update Vesper with the command:

    conda update -c haroldmills vesper=0.2

Conda will display a list of packages that it proposes to update and/or install in your Anaconda or Miniconda distribution, including the `vesper` package and perhaps others on which Vesper depends. Press the `Return` key to accept.
