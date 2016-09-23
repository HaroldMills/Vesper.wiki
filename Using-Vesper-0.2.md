## Contents
* [Introduction](#introduction)
* [Creating a New Archive](#creating-a-new-archive)
* [Running the Vesper Server](#running-the-vesper-server)
* [Running the Vesper Client](#running-the-vesper-client)
* [Stopping the Vesper Server](#stopping-the-vesper-server)

## Introduction

Vesper 0.2 is a web application, so it comprises two parts, the *server* and the *client*. The server stores and processes audio data and metadata while the client runs in a web browser to provide the user interface. The server and client can run on the same computer for personal or small group use, or the server can run on a separate computer and serve multiple clients for larger deployments.

The instructions on this page are for small test deployments where the server and client run on the same computer. They assume that if you have installed Vesper 0.2 in its own Conda environment, you have activated that environment. If you are unfamiliar with Conda environments or need a refresher, see the [Conda Environments](https://github.com/HaroldMills/Vesper/wiki/Installing-and-Updating-Vesper#conda-environments) section of the Vesper installation instructions.

## Creating a New Archive

To create a new, empty Vesper archive:

1. Create a new directory to hold the archive.

2. Change the current directory of a Windows command prompt or Unix terminal to the new archive directory. For example, you can run a command like:

        cd "C:\Users\Mia\My New Vesper Archive"

    on Windows or:

        cd "/Users/Mia/My New Vesper Archive"

    on Unix.

3. Create the archive database by running the command:

        vesper_admin migrate

4. Add a superuser to the archive by running the command:

        vesper_admin createsuperuser

    The command will prompt you for the superuser's name, email address, and password (twice). The superuser's name should be `Harold` (sorry, that requirement will change soon), and you can leave the email address empty.

## Running the Vesper Server

To run the Vesper server:

1. Change the current directory of a Windows command prompt or Unix terminal to the new archive directory.

2. Start the server with the command:

        vesper_admin runserver

    The server should print several messages and then pause, at which point it is ready to serve a client.

## Running the Vesper Client

To run the Vesper client, open the Google Chrome web browser and point it to the URL:

    http://localhost:8000/vesper

This should display a calendar view of the archive being served by the Vesper server.

The Vesper server uses the Django web application framework. Django provides an administrative interface to the database of a Vesper archive that is useful for some tasks. The administrative interface is at the URL:

    http://localhost:8000/admin

At this point Vesper has been tested only with the Google Chrome browser. Support for other browsers will be added later.

## Stopping the Vesper Server

To stop the Vesper server, type `Ctrl+C` in the Windows command prompt or Unix terminal from which you started it.
