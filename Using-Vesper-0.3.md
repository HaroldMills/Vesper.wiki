
Open a command prompt or terminal and activate your Vesper 0.3 environment if needed.

To create a new archive:

1. Create the directory that will hold the archive.

2. Populate the directory with an initial set of presets and a preferences file.

3. Create the archive database by issuing the command:

        vesper_admin migrate

    from within the archive directory. This should create the file `Archive Database.sqlite` in the archive directory.

4. Create a superuser for the archive by issuing the command:

        vesper_admin createsuperuser

    from within the archive directory. You will be prompted for a username, an email address, and a password. Note that at present you should most definitely *not* choose a password that you use elsewhere to protect anything that you value. The Vesper server cannot yet communicate using the secure HTTPS protocol, so your password is transmitted from client to server as unencrypted plain text that anybody who might be monitoring your connection can see.

5. Run the Vesper server on the Django test server by issuing the command:

        vesper_admin runserver

    from within the archive directory.

    The above command runs the Vesper server at port 8000 for local access only. To run the server at, say, port 80 for local use:

        vesper_admin runserver 80

    or for use from other machines on the local network:

        vesper_admin runserver 0.0.0.0:80

    Note that you may need to configure your firewall to allow incoming traffic on whatever port you select.

6. Open a web browser on the same computer that you ran the server on and point it to:

        localhost:8000

    You should see a response from the server showing an empty calendar view of your new archive.

