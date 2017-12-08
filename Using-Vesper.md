## Contents
* [Introduction](#introduction)
* [Creating a New Archive](#creating-a-new-archive)
* [Running the Vesper Server](#running-the-vesper-server)
* [Running the Vesper Client](#running-the-vesper-client)
* [Stopping the Vesper Server](#stopping-the-vesper-server)

## Introduction

Vesper is a web application, so it comprises two parts, a *server* and a *client*. The server stores and processes audio data and metadata while the client runs in a web browser to provide the user interface. The server and client can run on the same computer for personal or small group use, or the server can run on a separate computer and serve multiple clients for larger deployments.

The instructions on this page are for small test deployments where the server and client run on the same computer. They assume that if you have installed Vesper in its own Conda environment, you have activated that environment. If you are unfamiliar with Conda environments or need a refresher, see the [Conda Environments](https://github.com/HaroldMills/Vesper/wiki/Installing-and-Updating-Vesper#conda-environments) section of the Vesper installation instructions.

## Creating a New Archive

To create a new, empty Vesper archive:

1. Create a new directory to hold the archive.

2. Populate the new archive directory with a presets directory and a preferences file. A good way to initialize the presets directory and preferences file of a new archive is to copy them from an existing archive. For example, suppose you have installed the [Vesper Example Archive](https://github.com/HaroldMills/Vesper/wiki/Installing-and-Viewing-the-Vesper-Example-Archive) in the directory `Vesper Example Archive`. You could then copy the `Presets` subdirectory and the `Preferences.yaml` file of that directory to your new archive directory to initialize the presets and preferences of the new archive.

    Once you have initialized the presets and preferences, you may want to edit them for the new archive. Preset and preference files use the [YAML](http://www.yaml.org/start.html) format, which can be edited with any text editor.

3. Change the current directory of a Windows `Anaconda Prompt` or Unix terminal to the new archive directory. For example, you can run a command like:

        cd "C:\Users\Mia\My New Vesper Archive"

    on Windows or:

        cd "/Users/Mia/My New Vesper Archive"

    on Unix.

4. If you're using multiple Conda environments, make sure the one containing the version of Vesper you want to use is activated. For example, if the environment is named `vesper` you can activate it with:

        activate vesper

    on Windows or:

        source activate vesper

    on Unix.

    You can read more about Conda environments [here](https://github.com/HaroldMills/Vesper/wiki/Installing-and-Updating-Vesper#background). If you are not using multiple Conda environments, you can skip this step.

5. Create the archive database by running the command:

        vesper_admin migrate

    This should create the file `Archive Database.sqlite` in the archive directory.

6. Add a superuser to the archive by running the command:

        vesper_admin createsuperuser

    The command will prompt you for the superuser's name, email address, and password (twice).

    Note that at present you should *not* choose a password that you use elsewhere to protect anything of value. The Vesper server cannot yet communicate using the secure HTTPS protocol, so when you log in to Vesper on the client your password is transmitted to the server as unencrypted plain text that anybody who might be monitoring your connection can see.

## Running the Vesper Server

To run the Vesper server:

1. Change the current directory of a Windows `Anaconda Prompt` or Unix terminal to the new archive directory.

2. If you're using multiple Conda environments, make sure the one containing the version of Vesper you want to use is activated. For example, if the environment is named "vesper" you can activate it with:

        activate vesper

    on Windows or:

        source activate vesper

    on Unix.

    You can read more about Conda environments [here](https://github.com/HaroldMills/Vesper/wiki/Installing-and-Updating-Vesper#background). If you are not using multiple Conda environments, you can skip this step.

3. Start the server with the command:

        vesper_admin runserver

    The server should print several messages and then pause, at which point it is ready to serve a client.

    The above command runs the Vesper server at port 8000 for access only by clients running on the same computer. To run the server at, say, port 80 instead, use the command:

        vesper_admin runserver 80

    To run the server at port 80 and allow access from clients running on different computers, use the command:

        vesper_admin runserver 0.0.0.0:80

    Note that you may need to configure your firewall to allow incoming traffic on whatever port you select.

    The above commands run the Vesper server using the Django test server, which the Django documentation stresses is not intended for production use. An upcoming version of Vesper will be packaged as a Docker image that runs the Vesper server on an industrial-strength web server.

## Running the Vesper Client

Assuming that you have started a Vesper server for an archive, you can run the Vesper client in the Google Chrome web browser to view the archive, import data into it, and process the data. Assuming that the server is at port 8000 (see the [previous section](https://github.com/HaroldMills/Vesper/wiki/Using-Vesper#running-the-vesper-server)), to run the Vesper client, open the Google Chrome web browser and point it to the URL:

    http://localhost:8000/

This should display a calendar view of the archive being served by the Vesper server.

In the special case that the server is at port 80 (the default for web servers), you can use the simpler URL:

    http://localhost/

At this point Vesper has been tested only with the Google Chrome browser. Support for other browsers will be added later.

## Stopping the Vesper Server

To stop the Vesper server, type `Ctrl+C` in the Windows `Anaconda Prompt` or Unix terminal from which you started it. This should interrupt the server and return you to the command prompt.
