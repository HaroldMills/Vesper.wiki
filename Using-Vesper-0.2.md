## Contents
* [Conda Environments](#conda-environments)
* [Initializing a New Archive](#initializing-a-new-archive)
* [Running the Vesper 0.2 Server](#running-the-vesper-0.2-server)
* [Running the Vesper 0.2 Client](#running-the-vesper-0.2-client)

## Conda Environments

Vesper 0.2 is typically installed in its own Conda *environment*, a self-contained installation of Python, Vesper, and various other Python packages on which Vesper depends. The environment is named `vesper-0.2`. In order to use Vesper 0.2, for example to start the Vesper 0.2 server, you must first *activate* the `vesper-0.2` environment. To do this, you can issue the command:

    activate vesper-0.2

at a Windows command prompt, or:

    source activate vesper-0.2

in a Unix terminal.

If later you wish to *deactivate* the `vesper-0.2` environment to return to the *root* Conda environment, you can issue the command:

    deactivate vesper-0.2

at a Windows command prompt, or:

    source deactivate vesper-0.2

in a Unix terminal.

## Initializing a New Archive

1. Create database.

        vesper_admin migrate

2. Add superuser to archive.

        vesper_admin createsuperuser

## Running the Vesper 0.2 Server

The above instructions install Vesper 0.2 in its own Anaconda or Miniconda *environment*, a self-contained installation of Python, Vesper, and various other Python packages on which Vesper depends. Once you've installed Vesper 0.2, in order to run the Vesper server you should:

1. Activate the `vesper-0.2` environment as described [above](#conda-environments).

2. Change the current directory of your Windows command prompt or Unix terminal to that of a Vesper archive. For example, on Windows you would run a command like:

        cd "C:\Users\Mia\Vesper Archive"

    or on Unix:

        cd "/Users/Mia/Vesper Archive"

3. Run the Vesper server with the command:

        vesper_admin runserver


## Running the Vesper 0.2 Client

To run the Vesper client, start a web browser (as of this writing, Google Chrome is the only browser with which the Vesper client has been tested) and point it to the URL:

            http://localhost:8000/vesper

This should display a calendar view of the archive being served by the Vesper server.

The Vesper server uses the Django web application framework. Django provides an administrative interface to a Vesper archive that is useful for some tasks. The administrative interface is at the URL:

            http://localhost:8000/admin
