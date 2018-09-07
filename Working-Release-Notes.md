NOTE!!!!!!!
============
The next release needs to tell users to transition to use input file meta-data (replacing parse system) and using ingest recipes (replacing trigger system) when these replacement features are added. Also the next release should comment on message changes so admins should pause Scale and flush jobs through before upgrading Scale.
When releasing Scale v6.0.0, we need to include prominently in the release notes that legacy jobs (legacy interface in their job type revision) will not be able to be queued (they will be ignored).[Seed](https://github.com/ngageoint/seed)

Seed Job Support
===========
Starting with this release, Scale now has support for Seed-compliant jobs. [Seed](https://github.com/ngageoint/seed) is a standard designed to encapsulate batch jobs within Docker containers. Seed allows for a Dockerized job to specify its inputs, outputs, resource requirements, etc. and enables easy and fast deployment with a Seed-compatible job framework (such as Scale). Legacy job types are now considered deprecated. After upgrading to Scale v5.6.0, users should transition all of their jobs to be Seed-compliant. In Scale v6.0.0, all support for legacy job types will be removed.

Dependencies
============
- DC/OS 1.9+
- Docker 1.11+
- ElasticSearch 2.4
- PostgreSQL 9.4+, PostGIS 2.0+
- Message Broker (RabbitMQ 3.6 or Amazon Web Services SQS)
- Vault 0.6.2+ (only if not using DC/OS Enterprise for secrets storage)

Breaking Changes
================
- N/A

Future Deprecated (Do NOT include in release notes)
===================================================
The v5 REST API has been deprecated and replaced by the v6 REST API. See the REST API documentation for all of the details on the v6 REST API. The following list details some of the major changes from v5 to v6:

- The /v5/jobs/executions/, /v5/job-executions/ and /v5/job-executions/{id}/ APIs are deprecated and have been replaced by /v6/jobs/{job-id}/executions/ and /v6/jobs/{job-id}/executions/{exe-num}/.
- The /v5/recipes/{id}/ API has been replaced by a v6 version. The new v6 version has a different response: the "inputs" section is removed, the "data" section is renamed to "input", and the "recipe_type" section will only contain "id", "name", "version", "title", and "description". The /v5/queue/new-recipe/ and /v5/recipes/{id}/reprocess/ APIs are also replaced with new v6 versions with the same changes in the response.
- The /v5/jobs/, /v5/jobs/{id}/, /v5/queue/new-job/, and /v5/queue/requeue-jobs/ APIs have been replaced with new v6 versions.
- The v5 sources, products, and import/export REST APIs have been deprecated. There are no v6 versions of these APIs.

Deprecated
==========
- Legacy job types are now deprecated. Please transition all of your job types to be [Seed-compliant](https://github.com/ngageoint/seed).
- The v4 version of the REST API is now deprecated. We recommend that you migrate all use of the Scale REST API to use the new v5 REST API. The changes between the v4 and v5 versions are:
  1. The /v4/sources/{id}/ API has been replaced by a v5 version. The new v5 version removes the "ingests" and "products" fields, which were expensive to include. To get the same information, users should now use /v5/sources/{id}/ingests/, /v5/sources/{id}/jobs/, and /v5/sources/{id}/products/. The new /v5/sources/{id}/ API also removes the ability to use the file name in the URL.
  2. The /v4/status/ API has been replaced by a v5 version. The new v5 version is designed to be a near-real time look at the scheduler status and updates approximately every 5 seconds.
  3. The /v4/nodes/ API has been replaced with a v5 version. The new v5 version removes the *port*, *slave_id*, *is_paused_errors*, and *last_offer* fields in the response.
  4. The /v4/nodes/{id}/ API has been replaced with a v5 version. The new v5 version removes the *port*, *slave_id*, *is_paused_errors*, *last_offer*, *resources*, *disconnected*, and *job_exes_running* fields in the response.
  5. The /v4/nodes/status/ API has been deprecated in favor of the new /v5/status/ API.

Known Issues
============
- N/A

New Features
============
- Created a new v6 job detail REST API ([Issue 1116](https://github.com/ngageoint/scale/issues/1116))
- Created a new v6 jobs list REST API ([Issue 1113](https://github.com/ngageoint/scale/issues/1113))
- Added a new background message that can purge jobs from the database ([Issue 1207](https://github.com/ngageoint/scale/issues/1207))
- Created new v6 job execution REST APIs ([Issue 1221](https://github.com/ngageoint/scale/issues/1221))
- Enabled Scale to operate with Mesos GPU resources ([Issue 1051](https://github.com/ngageoint/scale/issues/1051))

Enhancements/Updates
====================
- The jobs UI page now allows separate filtering on job type name and version ([Issue 1187](https://github.com/ngageoint/scale/issues/1187), [Issue 1300](https://github.com/ngageoint/scale/issues/1300))
- Implemented the parsing and handling of Seed meta-data files for job output products ([Issue 1160](https://github.com/ngageoint/scale/issues/1160))
- Added source meta-data filtering to v6 files REST API ([Issue 1274](https://github.com/ngageoint/scale/issues/1274))
- Updated Scale UI overview page to use v5 status REST API ([Issue 905](https://github.com/ngageoint/scale/issues/905), [Issue 1283](https://github.com/ngageoint/scale/issues/1283))
- Removed `resource_level` from v6 scheduler REST API ([Issue 1284](https://github.com/ngageoint/scale/issues/1284))
- Update to better handle Docker image names for each job type revision ([Issue 1310](https://github.com/ngageoint/scale/issues/1310))
- Added job type resource editing to Scale job type UI page ([Issue 1206](https://github.com/ngageoint/scale/issues/1206))

Bug Fixes
=========
- Fixed a bug in the v6 job types REST API ([Issue 1291](https://github.com/ngageoint/scale/issues/1291))
- Fixed a bug in the POST job type REST API that prevented a legacy job type from being updated to a Seed-compliant job type ([Issue 1285](https://github.com/ngageoint/scale/issues/1285))
- Fixed a bug with detecting Seed meta-data JSON as a product file ([Issue 1316](https://github.com/ngageoint/scale/issues/1316))
- Fixed a bug with submitting a Seed job type with no defined tags ([Issue 1307](https://github.com/ngageoint/scale/issues/1307))
- Fixed bugs related to handling the Seed manifest ([Issue 1301](https://github.com/ngageoint/scale/issues/1301))

Database Migrations
===================
These are relatively quick database changes applied using [Django migrations](https://docs.djangoproject.com/en/1.11/topics/migrations/) to alter tables, constraints, indexes, etc. The migrations are applied during the start up of the Scale scheduler.
- New fields `source_collection`, `source_sensor`, `source_sensor_class`, and `source_task` are added to the `scale_file` table, along with indexes on those columns. The time to complete this will depend upon the size of your `scale_file` table.
- Removed field `resource_level` from the `scheduler` table
- Added new field `docker_image` to the `job_exe` table
- Added new field `docker_image` to the `job_type_revision` table
- Added new field `docker_image` to the `queue` table

Database Updates
================
These are long running database changes related to actual data row updates that run in the background in a Scale system task. These updates are performed while Scale is running so they don't increase down time when deploying a new Scale version.
- N/A