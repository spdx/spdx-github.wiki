This is a design for the completed software.  The current implementation may not have all features or may be implemented differently in some areas.  Detailed useage information is described in the [Readme](https://github.com/spdx/spdx-github/blob/master/README.md).

# End User Configuration

## Webhooks
An administrator for a repository can set up webhooks for the repository.  Webhooks are supported for push and release notifications.
A web server will receive the JSON payload from the webhook and download and scan the repository in response.

## Configuration File
The user will have a YAML configuration file in the repository they want to scan.  This configuration file will have options:
Output SPDX File Name
Which scanner to use
Merge or replace SPDX files when webhook is triggered
Output in tag-value or rdf format

## Environment File
The user will have a YAML environment file in their local instance of SPDX-GitHub.  This includes options related to pull requests, email notifications, the web API, and location for local storage of SPDX documents.

# Scanner Integration
   SPDX GitHub calls a scanner using a subprocess.  The scanner must also be installed locally.  It can be configured to use the scanner of the user's preference.

# Internal Architecture
   SPDX GitHub uses a ZIP url to download a repository from GitHub.  Then it unzips the zip file and runs its scan, outputting a local temporary SPDX document.  Then it checks the repository for already existing SPDX documents, as well as any local storage it might have for the repository.  If an SPDX document already exists for the repository and if the configuration file option asks for a merge, it will examine both output files section by section.  If a section does not match, it uses the section from the old version because it assumes that the changes were made by a developer.  It then creates the completed SPDX document.
    After that it attempts to use the GitHub API to push the SPDX document to the repository.  If that fails, it stores the document locally.

# REST API
## Transaction Flow
1. SPDX-GitHub receives a webhook notification.
2. SPDX-GitHub has a configuration setting telling it which scanner and where scans ought to be run.  The scanner may be on a different machine, so SPDX-GitHub makes an API call based on its settings for a scan.
3.  The remote machine responds with JSON, which includes the unique id to use for constructing future requests about this particular scan.
4.  The remote machine downloads the zip file.  The file is unzipped if necessary and scanned based on API options. An SPDX file is created.
5.  The scan may take a long time if the repo to scan is quite large.
6.  SPDX-GitHub downloads the new SPDX file.  The remote machine takes care of the pull request.

## How it works

SPDX-GitHub includes a web API server and a web API client.  When SPDX-GitHub receives a request for a scan, for example due to a web hook update, it will look in the configuration file to determine which scanner is desired.  After that it will look for that scanner in the environment file, which will either specify that the scanner is available 'local' on the same machine or else give a remote URL for the web API for a machine with that scanner.

If it is remote, the SPDX-GitHub will call the web API client, which will make a post request to the web API server on a different machine, providing the url of a zip file for the repository to scan.  The remote machine will then download and scan the specified repository.  If there is a pull request to be made, the remote machine will make it.  The remote machine will also make the new SPDX file available for download.

The web API client will send a get request for an update every 5 minutes.  Once it receives the notification from the API server that the scan was completed, it will download the new SPDX file and save it locally.

## Example requests and responses

Format for a successful scan:
A post is made to /StartScan with the URL for the zip file:

    {
    "url": "www.github.com/example/example.zip",
    }

This is the response:

    {
    "status": "starting-scan"
    "id": "1234"
    }

After some time, SPDX-GitHub will check up on the scan's progress, sending a get request to /TaskStatus/id where id is what it was given back from the previous response.

There is a response similar to this:

    {
    "status": "in-progress"
    }

This means that the scan is still not complete.  The client must wait and try again.  This time the scan has been completed.  SPDX-GitHub sends the same get request for an update.

The response is:

    {
    "status": "complete"
    }

Now that the scan is complete, the file may be downloaded.  The download url is also provided through the environment file since there could be multiple instances.  The download is initiated with a get request to the url appended with /id.spdx, and will download the document (id is again the same id that was given in an earlier json response)

Here is an example failed request (the scan was not able to be completed):
A post is made to /StartScan with the URL for the zip file:

    {
    "url": "www.github.com/example/example.zip",
    }

The status is:

    {
    "status": "scan-failed"
    }

An example of how failure could occur: the user specified in the configuration file to use a scanner that is not yet implemented.

The configuration file specifies which scanner will be used.  The environment file specifies the location for each individual scanner, whether it be 'local' or a remote url.  SPDX-GitHub first checks the configuration file to see which scanner is desired, then the environment file to find out if the scanner is stored on the same machine or a remote one.  Then it either makes an API call or runs the scan on its own machine, as appropriate.