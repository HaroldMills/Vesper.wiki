_Note: This page is a work in progress!_

* Create a directory for your archive and populate it with a starter `Preferences.yaml` file and a `Presets` directory.

* Create your archive database by activating your Vesper Conda environment from the command line and executing the following command from within your archive directory:

        vesper_admin migrate

* Add a superuser to your archive with the following command, again executed from within your archive directory:

        vesper_admin createsuperuser

* Start a Vesper server to serve your new archive by running the following command from within your archive directory:

        vesper_admin runserver

* Start Chrome, Firefox, or Edge and point it to the following URL:

        127.0.0.1:8000

    You should see an error page (sorry, I will make this friendlier soon).

* Create an archive data YAML file describing your stations, devices, etc.

* Visit `127.0.0.1:8000/import-archive-data` in your browser, drag and drop your archive data YAML file to the text area on that page, and press the `Import` button.

* Visit `127.0.0.1:8000` in your browser. Vesper should now know about your stations, though it won't know about any recordings for them.

* Put your recordings in a directory called `Recordings` within the archive directory.

* Select `Import->Recordings` from the Vesper navbar and press the `Import` button.

* Visit `127.0.0.1:8000` in your browser. Vesper should now know about your recordings, and show them on a calendar on this page.

* Run one or more detectors on your recordings from the `Process->Detect` navbar item.

* Visit `127.0.0.1:8000` in your browser. If the detectors created clips from your recordings, they should be indicated by yellow bubbles on the relevant nights in the calendar. Click on any of the bubbles to see the clips for that night in a clip album.
