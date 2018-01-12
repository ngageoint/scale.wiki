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
- The /v5/products/{id}/ API has been replaced by a v6 version. The new v6 version removes the "sources", "ancestors", and "descendants" fields, which were expensive to include. The new /v6/products/{id}/ API also removes the ability to use the file name in the URL.
- The /v5/jobs/executions/, /v5/job-executions/ and /v5/job-executions/{id}/ APIs are deprecated and have been replaced by /v6/jobs/{job-id}/executions/ and /v6/jobs/{job-id}/executions/{exe-num}/.

Deprecated
==========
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
- Added new v6 REST APIs for accessing information on a job's executions ([Issue 983](https://github.com/ngageoint/scale/issues/983))
- Implemented a configurable system logging level (set through the scheduler REST API) that controls the logging output of Scale system components ([Issue 394](https://github.com/ngageoint/scale/issues/394))

Enhancements/Updates
====================
- The failing/re-queuing of running jobs after a scheduler restart has been moved to the messaging backend ([Issue 1009](https://github.com/ngageoint/scale/issues/1009))
- The job type ID has been added to the meta-data for each captured job log message in ElasticSearch ([Issue 948](https://github.com/ngageoint/scale/issues/948))
- The completion of running jobs has been moved to the messaging backend ([Issue 1013](https://github.com/ngageoint/scale/issues/1013))
- The time range filter on the source file UI page is now disabled when filtering on file name ([Issue 1076](https://github.com/ngageoint/scale/issues/1076))
- The usage of the file_ancestry_link model has been refactored to improve performance. Eventually we anticipate removing this model entirely. ([Issue 1019](https://github.com/ngageoint/scale/issues/1019))

Bug Fixes
=========
- Fixed bug where a command message exception would kill the entire message handler ([Issue 1054](https://github.com/ngageoint/scale/issues/1054))
- Fixed the create_job_exe_ends command message to handle duplicate models ([Issue 1056](https://github.com/ngageoint/scale/issues/1056))
- Fixed bug where a PostgreSQL database restart/crash would cause the scheduler to hold onto old connections and fail to recover. Now the scheduler will exit and restart appropriately ([Issue 1031](https://github.com/ngageoint/scale/issues/1031)).
- Fixed a bug that occurs when legacy job types use existing builtin system errors ([Issue 1052](https://github.com/ngageoint/scale/issues/1052))
- Fixed bug where extra whitespace was left in command arguments when optional inputs were omitted ([Issue 1016](https://github.com/ngageoint/scale/issues/1016))
- Fixed bug with hidden filter criteria for tables on data UI page ([Issue 1075](https://github.com/ngageoint/scale/issues/1075))
- Fixed critical bug in the recipe update message that prevented child jobs from being queued ([Issue 1079](https://github.com/ngageoint/scale/issues/1079))
- Fixed bug where the scheduler background threads could be created multiple times and insert duplicate job executions ([Issue 1074](https://github.com/ngageoint/scale/issues/1074))
- The Scale system database update now finds duplicate job executions caused by the bug that was fixed in [Issue 1074](https://github.com/ngageoint/scale/issues/1074) and deletes them ([Issue 1077](https://github.com/ngageoint/scale/issues/1077))

JSON Schema Changes
===================
- N/A

Database Migrations
===================
These are relatively quick database changes applied using [Django migrations](https://docs.djangoproject.com/en/1.11/topics/migrations/) to alter tables, constraints, indexes, etc. The migrations are applied during the start up of the Scale scheduler.
- A new field `system_logging_level` is added to the `scheduler` table
- New fields `source_started` and `source_ended` are added to the `job` table

Database Updates
================
These are long running database changes related to actual data row updates that run in the background in a Scale system task. These updates are performed while Scale is running so they don't increase down time when deploying a new Scale version.
- The database update now finds duplicate job executions caused by the bug that was fixed in [Issue 1074](https://github.com/ngageoint/scale/issues/1074) and deletes them