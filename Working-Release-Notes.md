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
- Added new REST APIs for querying general Scale files, as well as the file inputs for jobs and recipes ([Issue 954](https://github.com/ngageoint/scale/issues/954))

Enhancements/Updates
====================
- Update to how the Scale build works ([Issue 1006](https://github.com/ngageoint/scale/issues/1006))
- Moved the job failure handling to the backend messaging system for improved scalability. **This also corrects the bug introduced in v5.2.0 where jobs would ignore their completion/failure and remain stuck in the RUNNING state.** ([Issue 977](https://github.com/ngageoint/scale/issues/977))

Bug Fixes
=========
- Fixed a bug related to batch job creation ([Issue 963](https://github.com/ngageoint/scale/issues/963))
- Fixed a bug with trigger rules ([Issue 991](https://github.com/ngageoint/scale/issues/991))
- Fixed some performance issues related to large numbers of file ancestry links ([Issue 994](https://github.com/ngageoint/scale/issues/994))
- Fixed issue where Docker pull fails if dangling images cannot be cleaned up ([Issue 951](https://github.com/ngageoint/scale/issues/951))
- Fixed a bug with the queue migration introduced in Scale v5.2.0 ([Issue 1002](https://github.com/ngageoint/scale/issues/1002))
- Fixed a bug where the Docker cleanup would fail on containers that never started ([Issue 952](https://github.com/ngageoint/scale/issues/952))
- Fixed documentation regarding the *SCALE_BROKER_URL* env var ([Issue 997](https://github.com/ngageoint/scale/issues/997))

JSON Schema Changes
===================
- N/A

Database Migrations
===================
These are relatively quick database changes applied using [Django migrations](https://docs.djangoproject.com/en/1.11/topics/migrations/) to alter tables, constraints, indexes, etc. The migrations are applied during the start up of the Scale scheduler.
- A new field *is_system* is added to the *recipe_type* table.

Database Updates
================
These are long running database changes related to actual data row updates that run in the background in a Scale system task. These updates are performed while Scale is running so they don't increase down time when deploying a new Scale version.
- N/A