NOTE!!!!!!!
============
The next release that contains Seed image support needs to talk about (in big bold at the top) that legacy job types are deprecated and users will need to transition to Seed images before moving to Scale v6.0.0. Also need to tell users to transition to use input file meta-data (replacing parse system) and using ingest recipes (replacing trigger system) when these replacement features are added. Also the next release should comment on message changes so admins should pause Scale and flush jobs through before upgrading Scale.
When releasing Scale v6.0.0, we need to include prominently in the release notes that legacy jobs (legacy interface in their job type revision) will not be able to be queued (they will be ignored).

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
- Created new v6 version of the file REST APIs ([Issue 1141](https://github.com/ngageoint/scale/issues/1141))
- Created new v6 version of the Strike REST APIs ([Issue 1143](https://github.com/ngageoint/scale/issues/1143))
- Created new v6 version of the Scan REST APIs ([Issue 1142](https://github.com/ngageoint/scale/issues/1142))
- Created new v6 version of the Job Type REST APIs ([Issue 1218](https://github.com/ngageoint/scale/issues/1218), [Issue 1219](https://github.com/ngageoint/scale/issues/1219))
- Created new v6 version of the Error REST APIs ([Issue 1134](https://github.com/ngageoint/scale/issues/1134))
- Scale now has the capability to run Seed-compliant jobs. See [https://ngageoint.github.io/seed/](https://ngageoint.github.io/seed/) for more information on the Seed specification. ([Issue 971](https://github.com/ngageoint/scale/issues/971), [Issue 1225](https://github.com/ngageoint/scale/issues/1225), [Issue 1232](https://github.com/ngageoint/scale/issues/1232), [Issue 1234](https://github.com/ngageoint/scale/issues/1234), [Issue 1236](https://github.com/ngageoint/scale/issues/1236), [Issue 1238](https://github.com/ngageoint/scale/issues/1238), [Issue 1240](https://github.com/ngageoint/scale/issues/1240), [Issue 1245](https://github.com/ngageoint/scale/issues/1245))
- Created new message to handle creating jobs ([Issue 1169](https://github.com/ngageoint/scale/issues/1169))

Enhancements/Updates
====================
- Improved recipe metrics to handle sub-recipes ([Issue 1165](https://github.com/ngageoint/scale/issues/1165))
- Improved batch metrics to handle sub-recipes ([Issue 1166](https://github.com/ngageoint/scale/issues/1166))
- Updated message for processing job input to handle sub-recipes ([Issue 1167](https://github.com/ngageoint/scale/issues/1167))
- Updated message for processing recipe input to handle sub-recipes ([Issue 1168](https://github.com/ngageoint/scale/issues/1168))

Bug Fixes
=========
- Fixed a bug where the bulk requeue did not correctly handle canceled jobs that had never been queued before ([Issue 1254](https://github.com/ngageoint/scale/issues/1254))
- Fixed bugs relating to how Seed command variable expansion worked ([Issue 1248](https://github.com/ngageoint/scale/issues/1248), [Issue 1252](https://github.com/ngageoint/scale/issues/1252))
- Fixed bug related to the v5 job details REST API ([Issue 1242](https://github.com/ngageoint/scale/issues/1242))
- Fixed vulnerability in the cryptography dependency ([Issue 1257](https://github.com/ngageoint/scale/issues/1257))

Database Migrations
===================
These are relatively quick database changes applied using [Django migrations](https://docs.djangoproject.com/en/1.11/topics/migrations/) to alter tables, constraints, indexes, etc. The migrations are applied during the start up of the Scale scheduler.
- New fields *recipe_id*, *root_recipe_id*, *sub_recipes_total*, and *sub_recipes_completed* are added to the *recipe* table.
- The *error* table is updated to handle Seed errors: new field *job_type_name* is added and the unique index on *name* is changed to a unique multi-column index on (*job_type_name*, *name*).
- The following *job_type* fields are deprecated and are now nullable: *cpus_required*, *custom_resources*, *disk_out_const_required*, *disk_out_mult_required*, *docker_params*, *docker_privileged*, *error_mapping*, *mem_const_required*, *mem_mult_required*, *shared_mem_required*, *timeout*, and *uses_docker*.
- The *job_type* field *archived* is renamed to *deprecated* and *interface* is renamed to *manifest*. Also in the *job_type_revision* table *interface* is renamed to *manifest*.
- A new table named *job_type_tag* is created.
- The following *job* fields are deprecated and are now nullable: *priority*, and *timeout*.
- In the *recipe_input_file* table the *scale_file_id* field is renamed to *input_file_id*.

Database Updates
================
These are long running database changes related to actual data row updates that run in the background in a Scale system task. These updates are performed while Scale is running so they don't increase down time when deploying a new Scale version.
- N/A