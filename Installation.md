To install the NFC Tools:

1. Install the free [Anaconda](https://store.continuum.io/cshop/anaconda/) Python distribution from Continuum Analytics on your computer.

2. Download the NFC Tools zip archive using the *Download ZIP* button on the [main repository page](https://github.com/HaroldMills/NFC).

3. The zip archive contains a single directory called `NFC-master`. Copy this directory from the archive to the location of your choice. Feel free to rename the directory after you move it. For example, I make the directory a subdirectory of an `NFC` directory that includes other NFC-related material, and call the subdirectory `Tools`.

4. Set your `PYTHONPATH` environment variable to include the `src` subdirectory of your NFC Tools directory. For example, on my Windows computer my `PYTHONPATH` is `C:\Users\Harold\Desktop\NFC\Tools\src`, and on my Mac OS X computer it is `/Users/Harold/Desktop/NFC/Tools/src`.

5. To run an NFC Tools script, from a command prompt, batch file, or shell script you can issue a command of the form:

        python <full path of script> <script arguments>

    for example something like:

        python C:\Users\Harold\Desktop\NFC\Tools\scripts\old_bird_nfc_wrangler.py -h

    on Windows.
