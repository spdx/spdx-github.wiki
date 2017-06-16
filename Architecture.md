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
