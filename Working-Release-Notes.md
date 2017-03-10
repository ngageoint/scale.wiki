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
- N/A

New Features
============
- New capability for a batch to create recipes from source files using an existing recipe trigger rule or a custom rule ([Issue 585](https://github.com/ngageoint/scale/issues/585))
- New REST API to retrieve the jobs associated with a source file ([Issue 740](https://github.com/ngageoint/scale/issues/740))
- New capability to scan a workspace to ingest existing files ([Issue 589](https://github.com/ngageoint/scale/issues/589))
- New page for creating and managing batches ([Issue 739](https://github.com/ngageoint/scale/issues/739))

Enhancements/Updates
====================
- Improved performance of the various product REST APIs ([Issue 754](https://github.com/ngageoint/scale/issues/754))
- Scale web UI now allows access to navigation links while a page is loading ([Issue 746](https://github.com/ngageoint/scale/issues/746))

Bug Fixes
=========
- Fixed issue where the logstash and low disk space health check failures would cause a node to permanently remain in a degraded state ([Issue 749](https://github.com/ngageoint/scale/issues/749))
- Fixed rare issue that would cause a scheduler crash ([Issue 748](https://github.com/ngageoint/scale/issues/748))
- Fixed incorrect workspace URL on an ingest page ([Issue 730](https://github.com/ngageoint/scale/issues/730))

JSON Schema Changes
===================
- N/A

Database Migrations
===================
- For the new scan capability, a new table called scan is created. Also a new nullable field called scan has been added to the ingest table, as well as making the ingest.strike field nullable as well.