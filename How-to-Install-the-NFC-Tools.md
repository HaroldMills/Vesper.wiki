To install the NFC Tools:

1. Install the free [Anaconda](https://store.continuum.io/cshop/anaconda/) Python distribution from Continuum Analytics on your computer.

2. Download the NFC Tools zip archive using the *Download ZIP* button on the [main repository page](https://github.com/HaroldMills/NFC).

3. The zip archive contains a single directory called `NFC-master`. Copy this directory from the archive to the location of your choice. Feel free to rename the directory after you move it. For example, I make the directory a subdirectory of an `NFC` directory that includes other NFC-related material, and call the subdirectory `Tools`.

4. Set your `PYTHONPATH` environment variable to include the `src` subdirectory of your NFC Tools directory. For example, on my Windows computer my `PYTHONPATH` is `C:\Users\Harold\Desktop\NFC\Tools\src`, and on my Mac OS X computer it is `/Users/Harold/Desktop/NFC/Tools/src`.

5. Create an NFC Tools preferences directory. By default, the NFC Tools expect your preferences to be in a subdirectory of your home directory called `NFC`. You can specify a different preferences directory, however, by setting the `NFC_PREFS` environment variable. Copy the contents of the `preferences` subdirectory of the NFC Tools directory you installed in step 3 to your preferences directory. The contents include a file called `Preferences.json` that includes various NFC Tools preference settings. You'll probably want (and need, in the case of the `archives` preference) to edit this file at some point to customize the behavior of the NFC Tools.

6. To run an NFC Tools script, from a command prompt, batch file, or shell script you can issue a command of the form:

        python <full path of script> <script arguments>

    for example:

        python C:\Users\Harold\Desktop\NFC\Tools\scripts\nfc_viewer.py -h

    on Windows.

    At this point the two most useful NFC Tools scripts are `nfc_archiver.py` and `nfc_viewer.py`. You can see help for either of these scripts by invoking it with the `-h` option.
