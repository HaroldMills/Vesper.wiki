To install Vesper:

1. Install the free [Anaconda](https://store.continuum.io/cshop/anaconda/) Python 2.7 distribution from Continuum Analytics on your computer.

2. Download the Vesper zip archive using the *Download ZIP* button on the [main repository page](https://github.com/HaroldMills/Vesper).

3. The zip file contains a single directory called `Vesper-master`. Feel free to move this directory wherever you want and/or rename it. For example, I move it into another, existing directory called `NFC` that contains various NFC-related material, and rename it `Vesper`.

4. Set your `PYTHONPATH` environment variable to include the `src` subdirectory of your Vesper directory. For example, on my Windows computer my `PYTHONPATH` is `C:\Users\Harold\Desktop\NFC\Vesper\src`, and on my Mac OS X computer it is `/Users/Harold/Desktop/NFC/Vesper/src`.

5. Create a Vesper preferences directory. By default, Vesper expects your preferences to be in a subdirectory of your home directory called `Vesper`. You can specify a different preferences directory, however, by setting the `VESPER_PREFS` environment variable. Copy the contents of the `preferences` subdirectory of the Vesper directory that you installed in step 3 to your preferences directory. The contents include a file called `Preferences.json` that includes various Vesper preference settings. You'll probably want (and need, in the case of the `archives` preference) to edit this file at some point to customize the behavior of Vesper.

6. To run a Vesper script, from a command prompt, batch file, or shell script you can issue a command of the form:

        python <full path of script> <script arguments>

    for example:

        python C:\Users\Harold\Desktop\NFC\Vesper\scripts\vesper_viewer.py -h

    on Windows.

    At this point the two most useful Vesper scripts are `vesper_archiver.py` and `vesper_viewer.py`. You can see help for either of these scripts by invoking it with the `-h` option. For test driving the vesper viewer we provide an [example Vesper archive](https://github.com/HaroldMills/Vesper-Example-Archive) in a separate GitHub repository.
