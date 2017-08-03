To add a new scanner to spdx-github, there are 2 steps (assuming the scanner is already installed):

1.  Add two entries to the environment file:

    a.  The first is the name of the scanner (i.e. 'scancode'), and is set to the location where the scanner is installed (either 'local' if the scanner is on the same machine or the url of a remote API with that scanner).

    b.  The second is the name of the scanner appended to _download (i.e. 'scancode_download'), and is only needed for the case when the scanner is remote.  This is the url from which a remotely-created spdx document can be downloaded that was created through the API call.


2.  Add the call to the scanner in repo_scan.py in the 'scan' method.

    a.  Add an elif statement to the portion that is testing which scanner is being used.  Make sure you match the name of the scanner you are testing against to the name you used in the environment file.  For example, if you called your scanner 'scancode' in the environment file, the test should read elif(scanner == 'scancode') and not elif(scanner == 'scan_code').

    b.  Add another subprocess call using the syntax for making a scan from the command line for your scanner.  It is assumed that the output is already in spdx format.  After the subprocess call, return True.


Now the new scanner has been added to spdx-github.

In order to use your newly added scanner with spdx-github, change the scanner setting in the configuration file (this file is stored with the repository that will be scanned).  Make sure this scanner name also matches the scanner name you put in the environment file as well as repo_scan.py (i.e. 'scancode' and not 'scan_code' if we are matching the example above).
