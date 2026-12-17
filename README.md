<!--
FILE NAME: README.md
PURPOSE: What this repository is for.
-->
# gamehubjs-uptime

An outside check for [GameHubJS](https://www.gamehubjs.com). Every 15 minutes a GitHub Actions run checks that the site answers (`/health`).

If the check fails after its retries, the run fails and GitHub emails the account owner. The repository is public so the check uses no paid Actions minutes. It is read-only: no secrets, no token permissions, only `curl`. GitHub may pause the schedule after 60 days without activity; it emails first, and one click (Actions -> Enable workflow) turns it back on. The site runs normally whether or not this check runs.

<!--
END OF FILE
FILE NAME: README.md
Signed: PandaDev LLC
-->
