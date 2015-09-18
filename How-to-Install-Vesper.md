Welcome to Vesper! If you've found your way here, you're probably interested in installing Vesper to try it out. We encourage this, and would greatly appreciate any feedback you can offer to help guide further Vesper development. That said, please keep in mind that Vesper is not yet very mature, so installation is not yet as simple as it will be eventually, and once you get Vesper running you'll probably notice that many features you might like to see are missing. Still, we think that Vesper is potentially useful as is, and we're eager for your feedback, so we encourage those willing to tolerate a possibly bumpy ride to give it a try.

The instructions below are in two parts. The first describes how to install Vesper, and the second describes how to install the Vesper example archive and open it in the Vesper viewer.

To install Vesper:

1. Install the free [Anaconda](https://store.continuum.io/cshop/anaconda/) Python 2.7 distribution from Continuum Analytics on your computer.

2. Download the Vesper zip file using the *Download ZIP* button on the [main Vesper repository page](https://github.com/HaroldMills/Vesper).

3. The zip file contains a single directory called `Vesper-master`. In the remainder of these instructions this directory will be referred to as the *Vesper directory*. Feel free to move this directory wherever you want and/or rename it. For example, I rename it `Vesper` and place it on my desktop.

4. Set your `PYTHONPATH` environment variable to include the `src` and `scripts` subdirectories of your Vesper directory. For example, on my Windows computer my `PYTHONPATH` is `C:\Users\Harold\Desktop\Vesper\src;C:\Users\Harold\Desktop\Vesper\scripts`, and on my Mac OS X computer it is `/Users/Harold/Desktop/Vesper/src:/Users/Harold/Desktop/Vesper/scripts`.

5. Create a *Vesper home directory*. This is the directory where Vesper preferences, presets, and log files will be located, and it is distinct from the Vesper directory described of step 3. It should be a directory for which you have write permission. By default, Vesper expects its home directory to be a subdirectory of your user home directory called `Vesper`. For example, on my Windows computer my default Vesper home directory is `C:\Users\Harold\Vesper` and on my Mac OS X computer it is `/Users/Harold/Vesper`. You can specify a different Vesper home directory, however, by setting the `VESPER_HOME` environment variable. Copy the contents of the `preferences` subdirectory of the Vesper directory that you installed in step 3 to your Vesper home directory. The contents include a file called `Preferences.json` that includes various Vesper preference settings. You'll probably want (and need, in the case of the `archives` preference) to edit this file at some point to customize the behavior of Vesper.

To install the Vesper example archive and look at it with the Vesper viewer:

1. Download the Vesper example archive zip file using the *Download ZIP* button on the [main Vesper example archive page](https://github.com/HaroldMills/Vesper-Example-Archive). Note that the download may take awhile since the zip file size is about 70 MB.

2. The zip file contains a single directory called `Vesper-Example-Archive-master`. Feel free to move this directory wherever you want and/or rename it. For example, I rename it `Vesper Example Archive` and move it into an existing directory on my desktop called `NFC` that contains additional NFC-related material.

3. Edit the file `Preferences.json` in your Vesper home directory (the one you created in step 5 of the Vesper installation) and set the value for the `Vesper Example Archive` key in the `archives` preference to the path of the example archive you installed in step 2. For example, for my preferences file in Windows my `archives` preference looks like:

        "archives": {
            "Vesper Example Archive":
                "C:\\Users\\Harold\\Desktop\\NFC\\Vesper Example Archive"
        },

    In my Mac OS X preferences file it looks like:

        "archives": {
            "Vesper Example Archive":
                "/Users/Harold/Desktop/NFC/Vesper Example Archive"
        },

4. To open the example archive in the Vesper viewer, from a command prompt, batch file, or shell script you can issue a command of the form:

        python <full path of viewer script> <script arguments>

    For example, on Windows I run (all on one line):

        python C:\Users\Harold\Desktop\NFC\Vesper\scripts\vesper_viewer.py
            --archive "Vesper Example Archive"

    and on Mac OS X (again, all on one line):

        python /Users/Harold/Desktop/NFC/Vesper/scripts/vesper_viewer.py
            --archive "Vesper Example Archive"

    You can see documentation for the Vesper viewer script by invoking it with just the `-h` option.

Happy viewing!
