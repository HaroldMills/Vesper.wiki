## Contents
* [Background](#background)
* [Installing Vesper](#installing-vesper)
* [Updating Vesper](#updating-vesper)
* [Installing Vesper 0.1 (deprecated)](#installing-vesper-01-deprecated)

## Background

The instructions on this page assume that you will use Vesper in conjunction with either the [Anaconda](https://docs.continuum.io/anaconda) or the [Miniconda](http://conda.pydata.org/miniconda.html) Python 3 distribution. Note that Vesper requires Python 3: it cannot run on Python 2 interpreters. We recommend Anaconda and Miniconda mainly due to their superior package management functionality, which makes it relatively easy to install and maintain both Vesper and its dependencies. Anaconda and Miniconda also offer excellent environment management functionality, about which you can read more in the [Conda Environments](#conda-environments) section below.

Anaconda and Miniconda are both free and open source, and are offered by [Continuum Analytics](https://www.continuum.io), a software company that specializes in scientific applications of the Python programming language. Anaconda includes many third-party Python packages, some of which Vesper uses but many of which it doesn't. Miniconda is much smaller than Anaconda, including only a minimal set of Python packages.

Anaconda and Miniconda both include a command line program called [Conda](http://conda.pydata.org/docs/index.html). You can use Conda to install, update, and remove Vesper and other Python packages from your Anaconda or Miniconda installation.

#### Conda Environments
You can also use Conda to manage multiple Python *environments* within an Anaconda or Miniconda installation, where each environment contains its own Python interpreter and set of Python packages. For Vesper installations, this can be useful if you would like to run multiple versions of Vesper alongside each other or if you would like to keep Vesper and its dependent Python packages separate from other sets of Python packages that you need to install.

If you only want to run a single version of Vesper and you don't need to isolate it and its dependencies from other sets of Python packages, you do not need Conda environments. Or, more precisely, you can use just the single, default *root* Conda environment that is created with any Anaconda or Miniconda installation, and ignore both the rest of this section and any references to Conda environments in the rest of the Vesper documentation.

Conda environments are fully documented in the [Managing environments](http://conda.pydata.org/docs/using/envs.html) section of the [Conda documentation](http://conda.pydata.org/docs/index.html). We will describe only a few of the more common commands for managing Conda environments here.

Conda environments are managed mainly using the `conda` command line program, which you can run from either the Windows `Anaconda Prompt` or a Unix terminal. The Windows `Anaconda Prompt` program comes with Anaconda and Miniconda, and is similar to the regular `Command Prompt` program, except that it is customized for use with Anaconda and Miniconda (for example, it uses a different value for the PATH environment variable to make sure that the `conda` program can be found). The `conda` commands you type are the same on both platforms. There are two additional commands you type to activate and deactivate environments. These differ by platform as noted below.

To create a new, minimal Python 3 Conda environment, issue the command:

    conda create -n <env> python=3

where `<env>` is the name of the new environment, for example `vesper-0.2`. Conda will present you with a list of the Python packages it proposes to install and ask for confirmation before proceeding.

To remove an environment named `<env>`:

    conda remove -n <env> --all

To see a list of your environments:

    conda env list

To activate the environment named `<env>` in the current Windows `Anaconda Prompt` or Unix terminal, issue the command:

    activate <env>

on Windows or:

    source activate <env>

on Unix. The name of the environment will subsequently appear at the beginning of each command prompt in the window.

If a non-root environment has been activated in the current Windows `Anaconda Prompt` or Unix terminal, you can deactivate it with the command:

    deactivate

on Windows or:

    source deactivate

on Unix. This will make the root environment the active environment.

## Installing Vesper

To install Vesper:

1. If you don't have it already, download and install either the [Anaconda](https://www.continuum.io/downloads) or the [Miniconda](http://conda.pydata.org/miniconda.html) Python 3 distribution.

2. Open a Windows `Anaconda Prompt` or Unix terminal.

3. If you want to put Vesper in its own Conda environment, create the environment and activate it as described in the [Conda environments](#conda-environments) section above. Otherwise skip this step.

4. Issue the command:

        conda install -c defaults -c conda-forge -c haroldmills sqlite=3.25 tensorflow=1.12 vesper

    Conda will display a list of packages that it proposes to install, including the `vesper` package and other packages on which Vesper depends. Press the `Return` key to accept.

## Updating Vesper

To update an existing Vesper installation:

1. Open a Windows `Anaconda Prompt` or Unix terminal.

2. If you're using multiple Conda environments, make sure the one containing the Vesper installation you want to update is active (see the [Conda environments](#conda-environments) section above for details). Otherwise skip this step.

3. Issue the command:

        conda update -c defaults -c conda-forge -c haroldmills vesper

    Conda will display a list of packages that it proposes to update and/or install in your Anaconda or Miniconda distribution, including the `vesper` package and perhaps other packages on which Vesper depends. Press the `Return` key to accept.

## Installing Vesper 0.1 (deprecated)

Vesper 0.1 was a desktop application that has been superseded by the Vesper web application, and the web application is recommended for all new projects. This section is included for those Vesper 0.1 users who have not yet migrated to the web application.

To install Vesper 0.1:

1. If you don't have it already, download and install either the [Anaconda](https://www.continuum.io/downloads) or the [Miniconda](http://conda.pydata.org/miniconda.html) Python 3 distribution.

2. Open a Windows `Anaconda Prompt` or Unix terminal.

3. If you want to put Vesper 0.1 in its own Conda environment, create the environment and activate it as described in the [Conda environments](#conda-environments) section above. Otherwise skip this step.

4. Issue the command:

        conda install -c haroldmills pyqt=4 vesper=0.1

    Conda will display a list of packages that it proposes to install into your Anaconda or Miniconda distribution, including the `vesper` package and other packages on which Vesper depends. Press the `Return` key to accept.

5. [Download](https://raw.github.com/HaroldMills/Vesper/master/home/Vesper.zip), unzip, and install the example *Vesper home directory*. The Vesper home directory is where Vesper preference, preset, and log files are stored.

    By default, the Vesper home directory is a subdirectory of your user home directory called `Vesper`. For example, if your user name is `Mia`, your default Vesper home directory is `C:\Users\Mia\Vesper` (on Windows) or `/Users/Mia/Vesper` (on Unix). You can tell Vesper to use a different home directory, however, by setting the `VESPER_HOME` environment variable to the path of that directory. The only requirement for the directory is that you have write permission for it.

    Unzipping the downloaded example home directory creates a single directory called `Vesper`. To install this directory, just move it to wherever you have decided you want your Vesper home directory to be.

    Your Vesper home directory must contain a preferences file called `Preferences.yaml` and a presets directory called `Presets`. The example home directory includes examples of both of these that suffice for viewing the [Vesper example archive](https://github.com/HaroldMills/Vesper/wiki/Installing-and-Viewing-the-Vesper-Example-Archive). You can edit the examples to customize the behavior of Vesper.
