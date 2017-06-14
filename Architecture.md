One or more scanners are installed locally on the same machine as SPDX GitHub.  It is planned that SPDX GitHub will be able to use multiple scanners (choice is made in the configuration file), but right now the scanner choice is hardcoded.
 
SPDX GitHub uses a ZIP url to download a repository from GitHub.  Then it unzips the zip file and runs its scan, outputting a local SPDX document.  In the future it will attempt to push the SPDX document to the GitHub repository.
 
On GitHub, an administrator can set up a webhook that will be triggered when a push is made.  If SPDX GitHub is running on a server that is exposed to the internet, it can receive the webhook notification and run a new scan.  Right now the new scan replaces the old SPDX document, but it is planned that the documents will be merged.
 
There is a configuration file stored on the repository to be scanned.  This file has options such as the name of the output SPDX file.  It is obtained when SPDX GitHub downloads the repo and unzips it.
