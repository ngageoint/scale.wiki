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

Deprecated
==========
- The /v5/products/{id}/ API has been replaced by a v6 version. The new v6 version removes the "sources", "ancestors", and "descendants" fields, which were expensive to include. The new /v6/products/{id}/ API also removes the ability to use the file name in the URL.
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
- Created a new /v5/products/{id}/sources/ REST API to return the source files for a particular product ([Issue 892](https://github.com/ngageoint/scale/issues/892))
- Created new top level data UI page that allows filtering a table of source files and viewing source file details. The details include tables for the jobs, products, and ingests associated with a particular source file. ([Issue 876](https://github.com/ngageoint/scale/issues/876))
- Implemented backend message passing capability that utilizes RabbitMQ or SQS. This messaging backend will be used in the future to improve system scalability. ([Issue 838](https://github.com/ngageoint/scale/issues/838))
- Implemented new capability to define custom scalar resources on nodes and then add those custom resource requirements to job types ([Issue 873](https://github.com/ngageoint/scale/issues/873))
- Added capability for job's memory requirements to be based upon the job's input file size ([Issue 914](https://github.com/ngageoint/scale/issues/914))

Enhancements/Updates
====================
- Refactored scheduler to decrease resource fragmentation, block lower priority jobs from starving higher priority jobs, and improve handling of lost task ([Issue 852](https://github.com/ngageoint/scale/issues/852), [Issue 923](https://github.com/ngageoint/scale/issues/923))
- Deprecated the v5 product detail API to remove expensive fields and removed ability to use file name in the URL ([Issue 893](https://github.com/ngageoint/scale/issues/893))
- Added load balance support to Scale's ElasticSearch ([Issue 869](https://github.com/ngageoint/scale/issues/869))
- Relaxed health checks for RabbitMQ ([Issue 870](https://github.com/ngageoint/scale/issues/870))
- Added a Docker pull task to the start of every job execution. This prevents any issues where a long Docker pull would time out the Mesos task staging ([Issue 880](https://github.com/ngageoint/scale/issues/880))
- Added additional filters to products REST API, including recipe and batch filters ([Issue 842](https://github.com/ngageoint/scale/issues/842))
- Updated /v5/status/ REST API to include scheduler, resource, and metrics information ([Issue 887](https://github.com/ngageoint/scale/issues/887))
- Added UI About section text to the online docs so we can remove the About page later ([Issue 908](https://github.com/ngageoint/scale/issues/908))
- Added scheduler status information to the /v5/status/ REST API ([Issue 911](https://github.com/ngageoint/scale/issues/911))
- Job and recipe REST APIs can now be filtered by batch ([Issue 850](https://github.com/ngageoint/scale/issues/850))
- Batches now track counts for completed jobs and recipes ([Issue 851](https://github.com/ngageoint/scale/issues/851))

Bug Fixes
=========
- Fixed bugs in the recipe detail UI page ([Issue 655](https://github.com/ngageoint/scale/issues/655))
- Fixed bug in the node detail UI page ([Issue 867](https://github.com/ngageoint/scale/issues/867))
- Fixed final bug in recipe detail UI page ([Issue 894](https://github.com/ngageoint/scale/issues/894))
- Fixed broken job type pausing ([Issue 883](https://github.com/ngageoint/scale/issues/883))
- Fixed bug where Docker login credentials were not correctly passed to Scale Docker pull tasks ([Issue 707](https://github.com/ngageoint/scale/issues/707))
- Fixed bug with overflow on the documentation pages ([Issue 901](https://github.com/ngageoint/scale/issues/901))
- Removed Apache example files from the Scale Docker build ([Issue 907](https://github.com/ngageoint/scale/issues/907))

JSON Schema Changes
===================
- Created a new JSON schema (version 1.0) for representing a set of scalar resources.

Database Migrations
===================
- A new table called *job_input_file* is created.
- The table *recipe_file* is renamed to *recipe_input_file* and gets a new field called *recipe_input*.
- The following new fields are added to the *scale_file* table: *batch_id*, *job_output*, *recipe_id*, *recipe_job*, *recipe_type_id*, *source_ended*, and *source_started*.
- A new field *resources* is added to table *job_exe*.
- A new field *custom_resources* is added to table *job_type*.
- In the *queue* table, the *disk_in_required* field is renamed to *input_file_size*, a new *resources* field is added, and the *node_required*, *cpus_required*, *disk_out_required*, *disk_total_required*, and *mem_required* fields are removed.
- Two new fields, *completed_job_count* and *completed_recipe_count*, are added to the *batch* table.
- In the *job_type* table, *mem_required* is renamed to *mem_const_required* and a new field *mem_mult_required* is added.