A scanner can interface with spdx-github through the web API without having spdx-github installed on the server.  The following will allow it to interface with spdx-github:

1.  The scanner is on a web server that follows the JSON request and response format described [here](https://github.com/spdx/spdx-github/wiki/Architecture#example-requests-and-responses)

2.  After creating the spdx file, the server serves it as file entitled id.spdx (where id is a variable identifier that is provided to the client by the server as described in the Web API above)

3.  The spdx-github instance will have added to its environment.yml file two parameters:

    a. A scanner name with its value set to the url for the web API

    b. The same scanner name with _download appended set to the url for the spdx file to be downloaded (minus the id.spdx portion)

The scanner is now available for use by spdx-github.  In order to run a scan using this scanner, the repository to be scanned will need to have the chosen scanner specified in its configuration.yml file.