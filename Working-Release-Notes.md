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
- N/A

Enhancements/Updates
====================
- Updated REST APIs for creating, importing, and editing job types to take secret setting values provided in the configuration JSON and store them in Vault for security ([Issue 816](https://github.com/ngageoint/scale/issues/816))
- Updated trigger rules to allow matching on one tag within a list of data tags (match any) and allow a file to be excluded (not matched) with any tag within an exclusion list ([Issue 88](https://github.com/ngageoint/scale/issues/88))

Bug Fixes
=========
- Fixed bug where /v4/products/{file_name}/ was inadvertently removed (404) instead of deprecated ([Issue 932](https://github.com/ngageoint/scale/issues/932))
- Fixed bug where files detected by Strike or Scan that did not match any ingest rules were not marked as DEFERRED ([Issue 936](https://github.com/ngageoint/scale/issues/936))
- Fixed a NodeJS dependency issue related to CentOS repositories ([Issue 943](https://github.com/ngageoint/scale/issues/943))
- Fixed a bug in retrieving secret settings values from Vault ([Issue 938](https://github.com/ngageoint/scale/issues/938))
- Fixed bug where Docker config was not working in pull tasks ([Issue 945](https://github.com/ngageoint/scale/issues/945))

JSON Schema Changes
===================
- N/A

Database Migrations
===================
- N/A