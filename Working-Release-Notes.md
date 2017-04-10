Breaking Changes
================
- N/A

Deprecated
==========
- The following v4 REST API calls are now deprecated:
  1. The /v4/sources/{id}/ API has been replaced by a v5 version. The new v5 version removes the "ingests" and "products" fields, which were expensive to include. To get the same information, users should now use /v4/sources/{id}/ingests/, /v4/sources/{id}/jobs/, and /v4/sources/{id}/products/. The new /v5/sources/{id}/ API also removes the ability to use the file name in the URL.
- The v3 version of the REST API is now deprecated. We recommend that you migrate all use of the Scale REST API to use the new v4 REST API. There are only a few changes between the v3 and v4 versions:
  1. The old log API /job-executions/{id}/logs/ is NOT available in v4 (returns 404).
  2. For the job details API, v4 does not include the deprecated "input_files" and "products" fields while v3 still does.
  3. For the recipe details API, v4 does not include the deprecated "input_files" field while v3 still does.

Known Issues
============
- Scale's logging does not work correctly with any Docker newer than 1.10. This is due to a breaking change made to Docker's command line arguments. We recommend that you use Docker 1.10 for this version of Scale.

New Features
============
- New capability for a batch to create recipes from source files using an existing recipe trigger rule or a custom rule ([Issue 585](https://github.com/ngageoint/scale/issues/585))
- New REST API to retrieve the jobs associated with a source file ([Issue 740](https://github.com/ngageoint/scale/issues/740))
- New capability to scan a workspace to ingest existing files ([Issue 589](https://github.com/ngageoint/scale/issues/589), [Issue 742](https://github.com/ngageoint/scale/issues/742))
- New page for creating and managing batches ([Issue 739](https://github.com/ngageoint/scale/issues/739), [Issue 769](https://github.com/ngageoint/scale/issues/769), [Issue 791](https://github.com/ngageoint/scale/issues/791))
- New capability to define settings as being 'secret', which causes Scale to retrieve them from a secured Vault instance and does not store them insecurely ([Issue 622](https://github.com/ngageoint/scale/issues/622), [Issue 777](https://github.com/ngageoint/scale/issues/777))
- New v5 REST API for viewing the details for a source file (better performance) ([Issue 797](https://github.com/ngageoint/scale/issues/797))
- New capability to set a job type's requirement for shared memory. The shared memory requirement will be passed to the job container as a Docker parameter, removing the previous need for algorithms using larger shared memory amounts to run in privileged mode. ([Issue 579](https://github.com/ngageoint/scale/issues/579))
- New capability that allows a job type interface to define mounts that the jobs require in their containers. This can be used to mount needed reference data. ([Issue 762](https://github.com/ngageoint/scale/issues/762))

Enhancements/Updates
====================
- Improved performance of the various product REST APIs ([Issue 754](https://github.com/ngageoint/scale/issues/754))
- Scale web UI now allows access to navigation links while a page is loading ([Issue 746](https://github.com/ngageoint/scale/issues/746))
- Updated Scale documentation ([Issue 223](https://github.com/ngageoint/scale/issues/223), [Issue 338](https://github.com/ngageoint/scale/issues/338), [Issue 620](https://github.com/ngageoint/scale/issues/620))
- Added pan and zoom capabilities to ingest details UI page ([Issue 763](https://github.com/ngageoint/scale/issues/763))
- Scheduler now uses LIFO (last-in, first-out) instead of FIFO (first-in, first-out) as a secondary field for ordering; the priority field is still the primary field ([Issue 758](https://github.com/ngageoint/scale/issues/758))
- Improved the scheduler's handling of nodes ([Issue 775](https://github.com/ngageoint/scale/issues/775))
- Improved file name search on ingest UI page ([Issue 767](https://github.com/ngageoint/scale/issues/767))
- Added capability to switch the scheduler between LIFO and FIFO scheduling modes using a database field ([Issue 794](https://github.com/ngageoint/scale/issues/794))
- Improved scheduler's ability to handle scheduling job executions with configuration errors ([Issue 774](https://github.com/ngageoint/scale/issues/774))

Bug Fixes
=========
- Fixed issue where the logstash and low disk space health check failures would cause a node to permanently remain in a degraded state ([Issue 749](https://github.com/ngageoint/scale/issues/749))
- Fixed rare issue that would cause a scheduler crash ([Issue 748](https://github.com/ngageoint/scale/issues/748))
- Fixed incorrect workspace URL on an ingest page ([Issue 730](https://github.com/ngageoint/scale/issues/730))
- Fixed bug where total on metrics UI page was being cut off ([Issue 757](https://github.com/ngageoint/scale/issues/757))
- Fixed issue where the API for creating a Strike would return a 500 error if the description field was not provided ([Issue 765](https://github.com/ngageoint/scale/issues/765))
- Fixed bug where daily metrics were broken by scan ingests ([Issue 793](https://github.com/ngageoint/scale/issues/793))

JSON Schema Changes
===================
- For the new 'secret' settings feature, the job type interface schema has been updated to version 1.3 where a new field allows the user to define a setting as requiring protection as a secret.
- For the new mount feature, the job type interface schema has been updated to version 1.4 where a new field allows the user to define mounts used by the job type.
- For the new mount feature, the job configuration schema (renamed from the job type configuration schema) has been updated to version to allow configuring how Scale should provide the needed mounts to the job containers.

Database Migrations
===================
- For the new scan capability, a new table called scan is created. Also a new nullable field called scan has been added to the ingest table, as well as making the ingest.strike field nullable.
- The description field in the strike table has been changed to a nullable text field.
- The scheduler table has a new field called queue_mode which allows control of whether the scheduler uses LIFO or FIFO.
- The job type table has a new field called shared_mem_required, indicating the shared memory needed to run the job type.