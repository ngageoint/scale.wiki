Breaking Changes
================
- N/A

Deprecated
==========
- The v3 version of the REST API is now deprecated. We recommend that you migrate all use of the Scale REST API to use the new v4 REST API. There are only a few changes between the v3 and v4 versions:
  1. The old log API /job-executions/{id}/logs/ is NOT available in v4 (returns 404).
  2. For the job details API, v4 does not include the deprecated "input_files" and "products" fields while v3 still does.
  3. For the recipe details API, v4 does not include the deprecated "input_files" field while v3 still does.

Known Issues
============
- N/A

New Features
============
- New capability to define configurable settings for job types. Configurable settings are key/value pairs that can be passed into a job's interface. They should reflect environmental concerns (e.g. database hostname), not affect the actual products produced by an algorithm. The setting names accepted/required by a job type can be defined in the latest version of the Job Interface schema. The default setting values for a job type can be defined within a new Job Type Configuration schema stored within the job_type table. Unlike a job's data (inputs), which are static, settings can be edited at any time and apply immediately for any job execution running of that job type. ([Issue 573](https://github.com/ngageoint/scale/issues/573), [Issue 665](https://github.com/ngageoint/scale/issues/665))
- The Job Interface schema now allows the use of environment variables for passing information to an algorithm in addition to command line arguments. The environment variables defined in the interface may make use of the same input data/setting substitution that the command line arguments use. ([Issue 573](https://github.com/ngageoint/scale/issues/573))

Enhancements/Updates
====================
- Update to detect errors where a Docker container terminates unexpectedly ([Issue 625](https://github.com/ngageoint/scale/issues/625))
- Update to Scale container cleanup to improve efficiency and possibly eliminate a failure condition ([Issue 678](https://github.com/ngageoint/scale/issues/678))

Bug Fixes
=========
- Fixed critical bug where a node that changes agent ID would stop receiving new tasks from the scheduler ([Issue 660](https://github.com/ngageoint/scale/issues/660))
- Fixed UI bug where log polling did not stop after closing the window ([Issue 658](https://github.com/ngageoint/scale/issues/658))
- Fixed the query for unpublishing products to be much more efficient ([Issue 653](https://github.com/ngageoint/scale/issues/653))
- Improved efficiency for the ingest status REST API to prevent timeouts on the data feed page ([Issue 637](https://github.com/ngageoint/scale/issues/637), [Issue 663](https://github.com/ngageoint/scale/issues/663))
- Property inputs now affect created product UUIDs ([Issue 685](https://github.com/ngageoint/scale/issues/685))

JSON Schema Changes
===================
- The Job Interface schema has been updated to version 1.2 to add the following new capabilities:
  1. Defining environment variables that get passed to the job when it runs
  2. Defining configurable settings that can be set in Scale and get passed to the job as environment variables or command        line arguments.
- The Job Configuration schema has been updated to version 1.1 to contain the values of the configurable settings that should be passed to the job execution.

Database Migrations
===================
- A new configuration field is added to the job_type table to contain the default setting values that should be passed.
- An index was added to the data_ended field in the scale_file table.
- Two new fields, data_started and data_ended, were added to the ingest table, and an index was added to the ingest_ended field. The data time metrics displayed on the data feed page (from the ingest status API) are now based on the ingest table's fields (data_started, data_ended) instead of scale_file. Going forward whenever a source file is parsed, it's data time is copied into both the scale_file and ingest tables. Users may wish to backfill data by copying the data_started and data_ended fields from the scale_file table to the same fields in the linked rows in the ingest table (those fields will be null for ingest rows created prior to this migration). Such a copy may be very expensive for large numbers of ingested files, so users are left to do as much backfilling as they desire. If backfilling is not done, the history on the data feed page (when based on data time) will be blank as old ingests will have null fields.