This is a design for the completed software.  The current implementation may not have all features or may be implemented differently in some areas.

# End User Configuration

## Webhooks
An administrator for a repository can set up webhooks for the repository.  Supported webhooks will be:
Push
Release
A web server will receive the JSON payload from the webhook and download and scan the repository in response.

## Configuration File
The user will have a YAML configuration file in the repository they want to scan.  This configuration file will have options:
Output SPDX File Name
Which scanner to use
Merge or replace SPDX files when webhook is triggered
Output in tag-value or rdf format

# Scanner Integration
   SPDX GitHub calls a scanner using a subprocess.  The scanner must also be installed locally.  It can be configured to use the scanner of the user's preference.

# Internal Architecture
   SPDX GitHub uses a ZIP url to download a repository from GitHub.  Then it unzips the zip file and runs its scan, outputting a local temporary SPDX document.  Then it checks the repository for already existing SPDX documents, as well as any local storage it might have for the repository.  If an SPDX document already exists for the repository and if the configuration file option asks for a merge, it will examine both output files section by section.  If a section does not match, it uses the section from the old version because it assumes that the changes were made by a developer.  It then creates the completed SPDX document.
    After that it attempts to use the GitHub API to push the SPDX document to the repository.  If that fails, it stores the document locally.

# REST API
## Transaction FLow
1. SPDX-GitHub receives a webhook notification.
2.  SPDX-GitHub has a configuration setting telling it which scanner and where scans ought to be run.  The scanner may be on a different machine, so SPDX-GitHub makes an API call based on its settings for a scan.
3.  The remote machine responds with JSON, which includes the unique id to use for constructing future requests about this particular scan.
4.  The remote machine downloads the zip file.  The file is unzipped if necessary and scanned based on API options. An SPDX file is created.
5.  The scan may take a long time if the repo to scan is quite large.
6.  SPDX-GitHub downloads the new SPDX file.  The remote machine takes care of the pull request.

The url location of the API is stored in the environment file, since there may be multiple instances of the API.  Thus the following only specifies what is appended to the end of the url, like this: /End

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
    "status": "complete",
    }

Now that the scan is complete, the file may be downloaded.  The download url is also provided through the environment file since there could be multiple instances.  The download is initiated with a get request to the url appended with /id.spdx, and will download the document (id is again the same id that was given in an earlier json response)


UNDER CONSTRUCTION (failed requests)
Here is an example failed request (user provided a bad url):
The request is:

    {
    "url": "bad_url",
    "scanner": "ScanCode",
    "filename": "file.spdx",
    "output_format": "tag_value",
    "request_type": "new_scan_request"
    }

The status is:

    {
    "status": "bad_url"
    }

Another failed request (User asked for a scanner that does not exist on the remote machine):
The request is:

    {
    "url": "www.github.com/example/example.zip",
    "scanner": "Bad_Scanner",
    "filename": "file.spdx",
    "output_format": "tag_value",
    "request_type": "new_scan_request"
    }

The status is:

    {
    "status": "scanner_not_available"
    }

There will be a similar error response for each field if it is not valid in some way.
url and request_type are required.  Scanner, filename, and output_format have default values.

Possible speed improvement from Uday:
Preserve the file that will be downloaded and scanned on the remote machine.
Hash the file, save the hash SHA1, scan the results and delete the file. This would produce results faster based on the hash.