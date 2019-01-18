NOTE!!!!!!!
============
The next release needs to tell users to transition to use input file meta-data (replacing parse system) and using ingest recipes (replacing trigger system) when these replacement features are added. Also the next release should comment on message changes so admins should pause Scale and flush jobs through before upgrading Scale.
When releasing Scale v6.0.0, we need to include prominently in the release notes that legacy jobs (legacy interface in their job type revision) will not be able to be queued (they will be ignored).

Seed Job Support
===========
Scale now has support for Seed-compliant jobs. [Seed](https://github.com/ngageoint/seed) is a standard designed to encapsulate batch jobs within Docker containers. Seed allows for a Dockerized job to specify its inputs, outputs, resource requirements, etc. and enables easy and fast deployment with a Seed-compatible job framework (such as Scale). Legacy job types are now considered deprecated. After upgrading to Scale v5.6.0, users should transition all of their jobs to be Seed-compliant. In Scale v6.0.0, all support for legacy job types will be removed.

Dependencies
============
- DC/OS 1.10+
- Docker 1.13+
- ElasticSearch 2.4
- PostgreSQL 9.4+, PostGIS 2.0+
- Message Broker (RabbitMQ 3.6 or Amazon Web Services SQS)
- Vault 0.6.2+ (only if not using DC/OS Enterprise for secrets storage)

Breaking Changes
================
- The v4/ REST API endpoints were removed from this release.

Future Deprecated (Do NOT include in release notes)
===================================================
The v5 REST API has been deprecated and replaced by the v6 REST API. See the REST API documentation for all of the details on the v6 REST API. The following list details some of the major changes from v5 to v6:

- The /v5/jobs/executions/, /v5/job-executions/ and /v5/job-executions/{id}/ APIs are deprecated and have been replaced by /v6/jobs/{job-id}/executions/ and /v6/jobs/{job-id}/executions/{exe-num}/.
- The /v5/recipes/{id}/ API has been replaced by a v6 version. The new v6 version has a different response: the "inputs" section is removed, the "data" section is renamed to "input", and the "recipe_type" section will only contain "id", "name", "version", "title", and "description". The /v5/queue/new-recipe/ and /v5/recipes/{id}/reprocess/ APIs are also replaced with new v6 versions with the same changes in the response.
- The /v5/jobs/, /v5/jobs/{id}/, /v5/queue/new-job/, and /v5/queue/requeue-jobs/ APIs have been replaced with new v6 versions.
- The v5 sources, products, and import/export REST APIs have been deprecated. There are no v6 versions of these APIs.
- Deprecated the "reprocess_recipes" message in favor of a create-recipes message ([Issue 1172](https://github.com/ngageoint/scale/issues/1172))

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
- Created a message to queue purge jobs for deleting a job's product files ([Issue 1209](https://github.com/ngageoint/scale/issues/1209))
- Created new v6 workspace REST APIs ([Issue 1146](https://github.com/ngageoint/scale/issues/1146))
- Implemented new command message to create recipes (handling reprocessing and sub-recipes as well) ([Issue 1170](https://github.com/ngageoint/scale/issues/1170))
- Implemented the setting of source meta-data fields on jobs ([Issue 1275](https://github.com/ngageoint/scale/issues/1275))
- Implemented a new command message to delete a source file for a purge ([Issue 1211](https://github.com/ngageoint/scale/issues/1211))
- Implemented a new command message for purging a recipe ([Issue 1210](https://github.com/ngageoint/scale/issues/1210))
- Implemented v6 REST API call to initiate a source file purge ([Issue 1212](https://github.com/ngageoint/scale/issues/1212))
- Implemented the creation of purge results to detail what was deleted during a source file purge ([Issue 1126](https://github.com/ngageoint/scale/issues/1126))
- Implemented a new command message that updates a recipe and handles sub-recipes ([Issue 1171](https://github.com/ngageoint/scale/issues/1171))
- Blocked v5 job type API editing of certain seed manifest properties ([Issue 1334](https://github.com/ngageoint/scale/issues/1334))
- Implemented v6 checking for Job Type's workspace in the pre-task ([Issue 1321](https://github.com/ngageoint/scale/issues/1321))
- Implemented the copying of job source meta-data fields to products ([Issue 1194](https://github.com/ngageoint/scale/issues/1194))
- Added additional source meta-data fields to the recipe model ([Issue 1276](https://github.com/ngageoint/scale/issues/1276)]
- Added additional source meta-data fields to the job type API ([Issue 1354](https://github.com/ngageoint/scale/issues/1354))
- Added additional source meta-data fields to the v6 recipes REST API ([Issue 1358](https://github.com/ngageoint/scale/issues/1358))
- Implemented using the new v6 recipe logic ([Issue 1177](https://github.com/ngageoint/scale/issues/1177))
- Added the ability to stop a purge ([Issue 1395](https://github.com/ngageoint/scale/issues/1395))
- Implemented the new Recipe Condition model ([Issue 1173](https://github.com/ngageoint/scale/issues/1173))
- Added a new message for recipe conditions ([Issue 1174](https://github.com/ngageoint/scale/issues/1174))
- Added a new message to create recipe conditions ([Issue 1382](https://github.com/ngageoint/scale/issues/1382))
- Implemented handling the recipe conditions in an update_recipe message ([Issue 1175](https://github.com/ngageoint/scale/issues/1175))
- Updated the scheduler to use Mesos HTTP v1 Scheduler API ([Issue 1040](https://github.com/ngageoint/scale/issues/1040))
- Completed the v6 GET Recipe Types REST API ([Issue 1379](https://github.com/ngageoint/scale/issues/1379))
- Implemented the v6 PATCH/POST Recipe Types REST APIs ([Issue 1178](https://github.com/ngageoint/scale/issues/1178))
- Removed grep from docker commands ([Issue 1448](https://github.com/ngageoint/scale/issues/1448))
- Updated the status API to include node failed cleanup tasks ([Issue 1444](https://github.com/ngageoint/scale/issues/1444))
- Added ability to cancel jobs with name/version combo ([Issue 1454](https://github.com/ngageoint/scale/issues/1454))
- Added ability to requeue jobs with name/version combo ([Issue 1434](https://github.com/ngageoint/scale/issues/1434))
- Updated Amazon S3 Strike Version to list instead of single value ([Issue 1450](https://github.com/ngageoint/scale/issues/1450))
- Updated job-types REST API to filter job types by multiple keywords ([Issue 1435](https://github.com/ngageoint/scale/issues/1435))
- Updated recipe-types REST API to filter recipe types by multiple keywords ([Issue 1440](https://github.com/ngageoint/scale/issues/1440))
- Updated v6 job-types REST API to allow an ID query parameter ([Issue 1390](https://github.com/ngageoint/scale/issues/1390))
- Updated v6 job-types REST API to return a list of versions for the job type ([Issue 1422](https://github.com/ngageoint/scale/issues/1422))
- Added support for deployment within access controlled DCOS cluster ([Issue 1439](https://github.com/ngageoint/scale/issues/1439))
- Implemented the v6 queue REST API ([Issue 1140](https://github.com/ngageoint/scale/issues/1140))
- Added an additional environment variable to inject recipe metadata to a job runtime ([Issue 1458](https://github.com/ngageoint/scale/issues/1458))
- Implemented the v6 GET Recipe REST APIs ([Issue 1179](https://github.com/ngageoint/scale/issues/1179))
- Added tracking of the Vault status to the v5 and v6 status REST API ([Issue 1359](https://github.com/ngageoint/scale/issues/1359))
- Implemented recipe configuration ([Issue 1106](https://github.com/ngageoint/scale/issues/1106))
- Implemented the v6 reprocess recipe REST API ([Issue 1381](https://github.com/ngageoint/scale/issues/1381))
- Implemented data filters ([Issue 1384](https://github.com/ngageoint/scale/issues/1384))
- Updated v6 job-types validation to check for output-workspaces ([Issue 1476](https://github.com/ngageoint/scale/issues/1476))

Enhancements/Updates
====================
- Changed UI filter table to default to a time window of 24 hours ([Issue 1327](https://github.com/ngageoint/scale/issues/1327))
- Added privileged label to the Job Types list ([Issue 1362](https://github.com/ngageoint/scale/issues/1362))

Bug Fixes
=========
- Added a new column to allow correct version sorting for job types ([Issue 1294](https://github.com/ngageoint/scale/issues/1294))
- Fixed bug so that Seed jobs that do not provide a required output can result in the correct error being applied ([Issue 1247](https://github.com/ngageoint/scale/issues/1247))
- Fixed race condition bug where two jobs trying to create the same directory at the same time would result in an error ([Issue 703](https://github.com/ngageoint/scale/issues/703))
- Fixed bug where Seed job types prevented the recipe editor from working ([Issue 1350](https://github.com/ngageoint/scale/issues/1350))
- Fixed bug where a node reset (during an offline or deprecated state) wasn't resetting all of the node state ([Issue 1347](https://github.com/ngageoint/scale/issues/1347))
- Fixed a bug where the purge process could delete additional source files ([Issue 1342](https://github.com/ngageoint/scale/issues/1342))
- Fixed a bug where the v5 Recipe-Type details api fails to convert the Seed job type manifest into a legacy job type interface by accessing a missing field. ([Issue 1374](https://github.com/ngageoint/scale/issues/1374))
- Fixed a bug where the Filter PurgeResults record edits on trigger_event and not source_file ([Issue 1397](https://github.com/ngageoint/scale/issues/1397))
- Fixed a bug where purge_jobs were modified to have the file_ancestry link deleted before job_exe ([Issue 1394](https://github.com/ngageoint/scale/issues/1394))
- Fixed a bug where the v6 Job Type REST API was returning a 500 Server Error for v5 Job Types ([Issue 1375](https://github.com/ngageoint/scale/issues/1375))
- Fixed a bug where the v5 Recipe-Type API returns a 500 error if 'inputs' or 'outputs' were not defined in the manifest ([Issue 1400](https://github.com/ngageoint/scale/issues/1400))
- Fixed a bug where expanding the node reset method resulted in the health check being None when performing checks on that variable later ([Issue 1406](https://github.com/ngageoint/scale/issues/1406))
- Fixed a bug where seed jobs with inputs defined to be multiple, but only receiving one input were incorrectly setting the injected input environment variable ([Issue 1409](https://github.com/ngageoint/scale/issues/1409) [Issue 1430](https://github.com/ngageoint/scale/issues/1430))
- Fixed a bug to correct the scale-delete-files fixture ([Issue 1425](https://github.com/ngageoint/scale/issues/1425))
- Fixed a bug where cleanup errors were returning 0 even when an error occurred ([Issue 1443](https://github.com/ngageoint/scale/issues/1443))
- Fixed a bug where the JobConfiguration was failing to validate against non-seed job types ([Issue 1431](https://github.com/ngageoint/scale/issues/1431))
- Fixed a bug where the recipe type details serializer was not returning the proper recipe type definition ([Issue 1472](https://github.com/ngageoint/scale/issues/1472))

Database Migrations
===================
These are relatively quick database changes applied using [Django migrations](https://docs.djangoproject.com/en/1.11/topics/migrations/) to alter tables, constraints, indexes, etc. The migrations are applied during the start up of the Scale scheduler.
- Adds new column `version_array` to table `job_type`
- Adds new columns `source_collection`, `source_sensor`, `source_sensor_class`, `source_task`, `source_ended`, and `source_started` to table `job`
- New table `purge_results` is created
- In the `workspace` table, the `archived` column is renamed to `deprecated` and the `total_size` and `used_size` columns are removed.

Database Updates
================
These are long running database changes related to actual data row updates that run in the background in a Scale system task. These updates are performed while Scale is running so they don't increase down time when deploying a new Scale version.
- N/A