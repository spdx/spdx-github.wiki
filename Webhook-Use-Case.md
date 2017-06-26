1. Title: A repository administrator sets up webhooks for automatic updates
2. Primary Actor: Repository administrator
3. Goal in Context: To have the SPDX document update automatically when there is a push or release
4. Stakeholders and interests:
	1. Committer:
		1. To have new licence changes added to the SPDX document right away without additional action.
	2. Repository administrator:
		1. To have an up-to-date SPDX document automatically
		2. Reduce time spent updating SPDX document as the scanner portion will be completed
	3. Consumers:
		1. To have the most up-to-date SPDX document available
5. Preconditions:
	1.  The administrator has set up a webhook for this repository
        2.  A user with commit rights has set up a configuration file for the repository
6. Main success scenario:
	1. The SPDX document is automatically updated when a commit or release occurs
7. Failed end conditions:
	1.  A commit or release occurs, but the SPDX document is not automatically updated
8. Trigger:
	1. A commit or release to the repository
9. Notes: