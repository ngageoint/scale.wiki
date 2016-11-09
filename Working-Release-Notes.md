Breaking Changes
================
- N/A

Deprecated
==========
- The v3 version of the REST API is now deprecated. We recommend that you migrate all use of the Scale REST API to use the new v4 REST API. There are only a few changes between the v3 and v4 versions:
  1. The old log API /job-executions/{id}/logs/ is NOT available in v4 (returns 404).
  2. For the job details API, v4 does not include the deprecated "input_files" and "products" fields while v3 still does.
  3. For the recipe details API, v4 does not include the deprecated "input_files" field while v3 still does.

Known Issues
============
- Over time Docker volumes created by Scale will accumulate on the nodes. These volumes will need to be deleted on a regular basis (recommended at least hourly). A script can be set up to run under cron or as a DC/OS task that periodically deletes any dangling Docker volumes.

New Features
============
- N/A

Enhancements/Updates
====================
- Batches can now be run on recipes based on input file data time ([Issue 580](https://github.com/ngageoint/scale/issues/580))
- Overview page can now filter out R&D algorithms ([Issue 539](https://github.com/ngageoint/scale/issues/539))

Bug Fixes
=========
- Fixed DC/OS health check for the Scale webserver ([Issue 568](https://github.com/ngageoint/scale/issues/568))

JSON Schema Changes
===================
- N/A

Database Migrations
===================
- A new table called recipe_file is created to support [Issue 580](https://github.com/ngageoint/scale/issues/580). It will be populated with the input files for each existing recipe, possibly taking a while to complete based upon how large your recipe table is.