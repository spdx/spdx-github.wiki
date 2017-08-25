## Project Description:

This project for Google Summer of Code 2017 was to make SPDX-GitHub, which is an application that interfaces between SPDX and GitHub.

SPDX documents describe the licenses for an open source project.  Prior to this project, scanners existed that could be used from the command line to scan a directory and discover licenses, then format them into an SPDX document.  This project automates the creation of these documents.

A repository administrator can create a webhook which will notify SPDX-GitHub whenever the repository is updated.  Then SPDX-GitHub will download a zip file of the repository and scan it using one of the scan tools already available, outputting an SPDX document with the license information for the file.  Then, SPDX-GitHub will create a pull request back to the scanned repository asking for the new SPDX document to be merged in.  This allows the repository's SPDX license document to be kept up-to-date automatically, while also allowing the user to review changes to the license document before accepting them.

SPDX-GitHub also optionally allows for the user to store the scanning software on a separate machine than SPDX-GitHub itself through the use of a web API.  The API server will run on the machine with the scanning software, and SPDX-GitHub will make API requests in order to run the scan and then retrieve the newly created SPDX document.  SPDX-GitHub includes its own API server code, or the user can create their own.

The settings for SPDX-GitHub include allowing the user to choose whether or not they would like to use webhooks or run it from the command line, whether they would like to receive a pull request or retrieve the document from spdx-github's local machine, which scanner the user would like to run the scan from, and whether the user would like an email notification when the scan has been completed.

The primary scanner used by SPDX-GitHub is ScanCode.  Support has also been added for DoSOCSv2.  Further scanners can be added to SPDX-GitHub either through small changes to the source code and environment file, or by using the Web API to interface with SPDX-GitHub rather than changing SPDX-GitHub itself.  

## Known Issues: 

The addition of SPDX-document-specific merge software which will be part of the spdx-tools repository (rather than spdx-github repository) but which would be used by spdx-github to merge the old SPDX document with the new one.

The old and new documents can already be merged without this feature through git merge.  This merge is automatically suggested to the user through the pull request created by spdx-github.  However, it is possible that the automatically created SPDX document may have some sections in a different order than the old version of the document, in which case git merge may work less well.

## Project Links:

This is the repository for this Google Summer of Code Project: https://github.com/spdx/spdx-github/

This is the Readme with instructions on how to install and use SPDX-GitHub: https://github.com/spdx/spdx-github/blob/master/README.md

These are the commits I have made for this Google Summer of Code Project: https://github.com/spdx/spdx-github/commits/master?author=abuhman

This is the project architecture: https://github.com/spdx/spdx-github/wiki/Architecture

These are the project use cases: https://github.com/spdx/spdx-github/wiki/Use-Cases 