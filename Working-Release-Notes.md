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
- The v3 version of the REST API has now been removed. All HTTP calls to the v3 REST API will result in a 404 status code. Please migrate all use of the Scale REST API to use the new v5 REST API.
- Support for Docker 1.10 and DC/OS 1.8 has been dropped. Please upgrade to Docker 1.11+ and DC/OS 1.9+.
- A new env var `SCALE_BROKER_URL` has been added for connecting Scale to a new required message broker component, either RabbitMQ (for on-premise environments) or AWS SQS (for AWS environments). If the env var is not specified, Scale will automatically deploy RabbitMQ.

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
- New UI page for creating/handling workspace scans ([Issue 815](https://github.com/ngageoint/scale/issues/815))
- New v5 /status/ REST API for getting near-real time scheduler state regarding node status and execution metrics. There are also new v5 versions of the node REST API calls. ([Issue 735](https://github.com/ngageoint/scale/issues/735), [Issue 833](https://github.com/ngageoint/scale/issues/833), [Issue 854](https://github.com/ngageoint/scale/issues/854))
- New REST API created to queue built-in diagnostic jobs that can be used for testing Scale ([Issue 841](https://github.com/ngageoint/scale/issues/841))
- Removed the v3 REST API and moved to the v5 REST API as the new default ([Issue 847](https://github.com/ngageoint/scale/issues/847))
- The node UI pages are completely new and re-designed to work off of the new /v5/status/ REST API to provide near-real time node status ([Issue 823](https://github.com/ngageoint/scale/issues/823))
- A message queuing backend is being added to Scale to allow asynchronous event processing for future scalability. A new env var `SCALE_BROKER_URL` has been added to connect Scale to the message broker. If none is specified, Scale automatically deploys RabbitMQ. ([Issue 865](https://github.com/ngageoint/scale/issues/865))

Enhancements/Updates
====================
- Moved location of batch creation button on batch UI page ([Issue 818](https://github.com/ngageoint/scale/issues/818))
- Strike UI page now allows reordering of ingest rules ([Issue 688](https://github.com/ngageoint/scale/issues/688))
- Added display of shared memory field to job type UI page ([Issue 783](https://github.com/ngageoint/scale/issues/783))
- Updated development documentation ([Issue 809](https://github.com/ngageoint/scale/issues/809))
- Updated Scale to use Django 1.11 ([Issue 168](https://github.com/ngageoint/scale/issues/168))
- Created error for general health check failures ([Issue 825](https://github.com/ngageoint/scale/issues/825))
- Improved health checks for Vault ([Issue 810](https://github.com/ngageoint/scale/issues/810))
- Added env var to suppress Vault SSL warnings for DC/OS self-signed certificates if desired ([Issue 831](https://github.com/ngageoint/scale/issues/831))
- Updated Scale to only clean up Docker volumes with a "scale_" prefix ([Issue 836](https://github.com/ngageoint/scale/issues/836))
- Improved scheduling performance when queue is very large ([Issue 845](https://github.com/ngageoint/scale/issues/845))
- Improved job type metrics (counts over last 3 hours) performance on the job types UI page ([Issue 839](https://github.com/ngageoint/scale/issues/839))
- Update QuickStart documentation to discuss input/output workspaces ([Issue 855](https://github.com/ngageoint/scale/issues/855))
- Relaxed Strike's SQS format requirements ([Issue 844](https://github.com/ngageoint/scale/issues/844))
- Updated scan documentation to discuss recursive flag ([Issue 853](https://github.com/ngageoint/scale/issues/853))
- Updated our logging system to work with Docker 1.11+, support for Docker 1.10 is dropped ([Issue 790](https://github.com/ngageoint/scale/issues/790))

Bug Fixes
=========
- Fixed UI pagination bug ([Issue 808](https://github.com/ngageoint/scale/issues/808))
- Fixed issues deploying Vault in Docker ([Issue 804](https://github.com/ngageoint/scale/issues/804))
- Fixed scan bug in dealing with unmatched files ([Issue 848](https://github.com/ngageoint/scale/issues/848))

JSON Schema Changes
===================
- N/A

Database Migrations
===================
- As part of the update to Django 1.11, all json fields in the PostGIS database will be rewritten as jsonb fields. **This is a very expensive migration since it will require multiple tables to be rewritten.**
- A new field called status is added to the scheduler table to hold the near-real time scheduler state in JSON form.
- The shared_resource tables are removed.
- A new index is added for the job_exe.ended field.
- A new index is added for the job.last_status_change field.
- The node field archived is renamed to deprecated.