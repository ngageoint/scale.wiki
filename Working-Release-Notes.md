Dependencies
============
- DC/OS 1.8+
- Docker 1.10
- ElasticSearch 2.4
- PostgreSQL 9.4+, PostGIS 2.0+
- Vault 0.6.2+ (only if not using DC/OS Enterprise for secrets storage)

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
- New UI page for creating/handling workspace scans ([Issue 815](https://github.com/ngageoint/scale/issues/815))

Enhancements/Updates
====================
- Moved location of batch creation button on batch UI page ([Issue 818](https://github.com/ngageoint/scale/issues/818))
- Strike UI page now allows reordering of ingest rules ([Issue 688](https://github.com/ngageoint/scale/issues/688))
- Added display of shared memory field to job type UI page ([Issue 783](https://github.com/ngageoint/scale/issues/783))
- Updated development documentation ([Issue 809](https://github.com/ngageoint/scale/issues/809))
- Updated Scale to use Django 1.11 ([Issue 168](https://github.com/ngageoint/scale/issues/168))

Bug Fixes
=========
- Fixed UI pagination bug ([Issue 808](https://github.com/ngageoint/scale/issues/808))
- Fixed issues deploying Vault in Docker ([Issue 804](https://github.com/ngageoint/scale/issues/804))

JSON Schema Changes
===================
- N/A

Database Migrations
===================
- As part of the update to Django 1.11, all json fields in the PostGIS database will be rewritten as jsonb fields. **This is a very expensive migration since it will require multiple tables to be rewritten.**