NOTE!!!!!!!
============
The next release that contains Seed image support needs to talk about (in big bold at the top) that legacy job types are deprecated and users will need to transition to Seed images before moving to Scale v6.0.0. Also need to tell users to transition to use input file meta-data (replacing parse system) and using ingest recipes (replacing trigger system) when these replacement features are added.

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

- The /v5/products/{id}/ API has been replaced by a v6 version. The new v6 version removes the "sources", "ancestors", and "descendants" fields, which were expensive to include. The new /v6/products/{id}/ API also removes the ability to use the file name in the URL.
- The /v5/jobs/executions/, /v5/job-executions/ and /v5/job-executions/{id}/ APIs are deprecated and have been replaced by /v6/jobs/{job-id}/executions/ and /v6/jobs/{job-id}/executions/{exe-num}/.
- The /v5/recipes/{id}/ API has been replaced by a v6 version. The new v6 version has a different response: the "inputs" section is removed, the "data" section is renamed to "input", and the "recipe_type" section will only contain "id", "name", "version", "title", and "description". The /v5/queue/new-recipe/ and /v5/recipes/{id}/reprocess/ APIs are also replaced with new v6 versions with the same changes in the response.
- The /v5/jobs/, /v5/jobs/{id}/, /v5/queue/new-job/, and /v5/queue/requeue-jobs/ APIs have been replaced with new v6 versions.
- The v5 sources and import/export REST APIs have been deprecated. There are no v6 versions of these APIs.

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
- Created new v6 version of the recipe detail API ([Issue 985](https://github.com/ngageoint/scale/issues/985))
- Created new v6 version of the job detail API ([Issue 984](https://github.com/ngageoint/scale/issues/984))
- Created a new v6 version of the re-queue jobs API that utilizes the messaging system ([Issue 183](https://github.com/ngageoint/scale/issues/183))
- Created a new API for canceling jobs that works similarly to the v6 re-queue jobs API ([Issue 1020](https://github.com/ngageoint/scale/issues/1020))
- Created new v6 version of the batch REST APIs ([Issue 670](https://github.com/ngageoint/scale/issues/670))
- Created new v6 version of the system REST APIs ([Issue 1145](https://github.com/ngageoint/scale/issues/1145))
- Created new system job to delete workspace files ([Issue 1117](https://github.com/ngageoint/scale/issues/1117))
- Created new v6 version of the scheduler REST APIs ([Issue 1144](https://github.com/ngageoint/scale/issues/1144))
- Created new v6 version of the diagnostic REST APIs ([Issue 1133](https://github.com/ngageoint/scale/issues/1133))
- Created new v6 version of the metrics REST APIs ([Issue 1135](https://github.com/ngageoint/scale/issues/1135))
- Created new v6 version of the ingest REST APIs ([Issue 1044](https://github.com/ngageoint/scale/issues/1044))
- Created new v6 version of the node REST APIs ([Issue 1136](https://github.com/ngageoint/scale/issues/1136))

Enhancements/Updates
====================
- Moved job/product publishing to its own backend message ([Issue 1023](https://github.com/ngageoint/scale/issues/1023))
- Added Scale job ID, recipe ID, and batch ID as env vars for all jobs ([Issue 1073](https://github.com/ngageoint/scale/issues/1073))
- Moved recipe reprocessing to the backend messaging system ([Issue 1029](https://github.com/ngageoint/scale/issues/1029))
- Add job count metrics to recipes ([Issue 1035](https://github.com/ngageoint/scale/issues/1035))
- Implemented calculation of job and recipe metrics for batches ([Issue 1037](https://github.com/ngageoint/scale/issues/1037))
- Added capability to turn superseded filtering on/off for the jobs table in the web UI ([Issue 1100](https://github.com/ngageoint/scale/issues/1100))
- The v5 sources REST APIs have been deprecated ([Issue 1139](https://github.com/ngageoint/scale/issues/1139))
- The v5 import/export REST APIs have been deprecated ([Issue 1137](https://github.com/ngageoint/scale/issues/1137))
- Added Scale UI control to set resource level ([Issue 1188](https://github.com/ngageoint/scale/issues/1188))

Bug Fixes
=========
- Fixed bug with job details UI page ([Issue 1108](https://github.com/ngageoint/scale/issues/1108))
- Fixed issues with REST API serializers that broke some APIs ([Issue 1104](https://github.com/ngageoint/scale/issues/1104))
- Fixed bug with detecting file size when a transferring file became lost ([Issue 1112](https://github.com/ngageoint/scale/issues/1112))
- Fixed bug where canceled jobs were getting queued after their parent jobs completed ([Issue 1128](https://github.com/ngageoint/scale/issues/1128))
- Upgraded some Python dependencies to fix security vulnerabilities ([Issue 1182](https://github.com/ngageoint/scale/issues/1182))

JSON Schema Changes
===================
- N/A

Database Migrations
===================
These are relatively quick database changes applied using [Django migrations](https://docs.djangoproject.com/en/1.11/topics/migrations/) to alter tables, constraints, indexes, etc. The migrations are applied during the start up of the Scale scheduler.
- Added the new fields *batch_id*, *recipe_id*, and *root_recipe_id* to the *job* table. Foreign key indexes are also created for these fields.
- Added the new fields *batch_id*, *recipe_id*, *seed_started*, and *seed_ended* to the *job_exe* table. Foreign key indexes are also created for *batch_id* and *recipe_id*. **NOTE: The index creation could potentially take a long time depending on the size of your job_exe table.**
- Added the new fields *batch_id* and *recipe_id* to the *queue* table. Foreign key indexes are also created for these fields.
- Added the new field *batch_id* to the *recipe* table with a foreign key index. Also the new fields *input_file_size*, *source_ended*, *source_started*, *jobs_total*, *jobs_pending*, *jobs_blocked*, *jobs_queued*, *jobs_running*, *jobs_failed*, *jobs_completed*, *jobs_canceled*, and *is_completed* are added to *recipe*.
- The *data* field in the *recipe* table has been renamed to *input*.
- In the *job* table, the *data* field is renamed to *input*, *results* is renamed to *output*, *disk_in_required* is renamed to *input_file_size*, and the *cpus_required*, *mem_required*, and *disk_out_required* fields are removed.
- Added the fields *jobs_total*, *jobs_pending*, *jobs_blocked*, *jobs_queued*, *jobs_running*, *jobs_failed*, *jobs_completed*, *jobs_canceled*, *recipes_completed*, *recipes_total*, *recipe_type_rev_id*, *configuration*, *is_creation_done*, *is_superseded*, *recipes_estimated*, *root_batch_id*, *superseded_batch_id*, and *superseded* to the *batch* table.
- Created a new table called *batch_metrics*.
- Added a new field *resource_level* to the *scheduler* table.
- Renamed the *recipe_job* table to *recipe_node*, renamed its *job_name* field to *node_name*, and added the new field *sub_recipe_id*.

Database Updates
================
These are long running database changes related to actual data row updates that run in the background in a Scale system task. These updates are performed while Scale is running so they don't increase down time when deploying a new Scale version.
- The new *batch_id*, *recipe_id*, and *root_recipe_id* fields on the *job* and *recipe* tables are populated.
- The new *seed_started* and *seed_ended* fields on the *job_exe_end* table are populated.
- The new *is_completed* field on the *recipe* table is set to true for each recipe that has a populated (non-null) *completed* field.
- The new *is_creation_done*, *recipes_estimated*, *recipe_type_rev_id*, and *configuration* fields on the *batch* table are populated with their correct values.