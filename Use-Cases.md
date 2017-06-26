1.  A repository administrator can use spdx-github with webhooks to automatically create or update an SPDX document on a push or a release.  The configuration file will handle options and there could be a push or pull request that would update the document in the repository itself.

2.  A non-repository administrator who has commit rights to the repository can use spdx-github to create or update an SPDX document, but in that case it must be triggered by something other than a webhook.  The configuration file will handle options and there could be a push or pull request that would update the document in the repository itself.

3.  A user without commit rights can use spdx-github to create or update an SPDX document, but it must be triggered by something other than a webhook.  This user cannot use the configuration file, so options will either be defaults or be chosen through some other interface.  There could be a pull request to update the document in the repository itself, or the user may wish to use the document for their own purposes (such as determining repository health).

[A repository administrator sets up webhooks to automatically update](https://github.com/spdx/spdx-github/wiki/Webhook-Use-Case)

[A committer made a commit and wants to update the SPDX document, but webhooks are not set up](https://github.com/spdx/spdx-github/wiki/Committer-Updating-SPDX-Document-Use-Case)

[A non-committer would like to generate health metrics based on licensing, but this repository has no SPDX document](https://github.com/OSSHealth/ghdata/wiki/Open-Source-Health-Metrics-Use-Case)