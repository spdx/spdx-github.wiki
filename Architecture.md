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
3.  The remote machine responds with JSON, which includes the url to download the SPDX file.
4.  The remote machine downloads the zip file.  The file is unzipped if necessary and scanned based on API options. An SPDX file is created.
5.  The scan may take a long time if the repo to scan is quite large.
6.  SPDX-GitHub downloads the new SPDX file and creates the pull request.

One aspect I am not sure of is how long for SPDX-GitHub to wait before trying to download the file, since the end time is not known at the time it receives the JSON response.  Should SPDX-GitHub send occasional requests to the server (say, every 5 minutes) and get back status updates, then download once the status is completed?

Potential/Example format for a successful scan:
There would be a post request with data similar to this:

    {
    "url": "www.github.com/example/example.zip",
    "scanner": "ScanCode",
    "filename": "file.spdx",
    "output_format": "tag_value",
    "request_type": "new_scan_request"
    }

There would be a response similar to this, including a unique ID for the scan:

    {
    "status": "in-progress"
    "id": "1234"
    }

After some time, SPDX-GitHub will check up on the scan's progress, posting to a check-in url rather than the new-scan one:

    {
    "id": "1234",
    "request_type": "status_update"
    }

There would be a response similar to this:

    {
    "id": "1234"
    "status": "in-progress"
    }

Then the scan is completed.  SPDX-GitHub sends the same request for an update:

    {
    "id": "1234",
    "request_type": "status_update"
    }

The response is:

    {
    "id": "1234"
    "status": "completed",
    "download-url": "www.example.com/file_location"
    }

I'm not sure if that would work and I haven't tried implementing it yet.  Other than repeated requests, another option might be for the machine with the scanner to post back to SPDX-GitHub once the scan is complete, or for the user to start the download process manually after receiving a scan completed email.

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