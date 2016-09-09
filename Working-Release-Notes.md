Breaking Changes
================
- New environment variables are required to connect Scale to logstash (env SCALE_LOGGING_ADDRESS) and ElasticSearch (env SCALE_ELASTICSEARCH_URL) for the new logging capability. Alternatively in a DC/OS environment you can set DEPLOY_LOGGING to 'true', which will automatically deploy logstash in DC/OS for you. See the docs for more info.

Deprecated
==========
- Use of the REST API without the version in the URL is deprecated. Please add the v3 version to your REST API calls. See the REST API documentation for more details.
- The old REST API endpoint for retrieving job execution logs is deprecated in favor of a new, more powerful, log API. See the REST API documentation for details.

Known Issues
============
- Over time Docker volumes created by Scale will accumulate on the nodes. These volumes will need to be deleted on a regular basis (recommended at least hourly). A script can be set up to run under cron or as a DC/OS task that periodically deletes any dangling Docker volumes.

New Features
============
- New logging capability utilizing logstash and ElasticSearch ([Issue 15](https://github.com/ngageoint/scale/issues/15))
- New env var CONFIG_URI allows Scale to pass a Docker credentials file to Mesos for running Docker tasks ([Issue 370](https://github.com/ngageoint/scale/issues/370))
- New UI page for creating and managing Strikes ([Issue 287](https://github.com/ngageoint/scale/issues/287))

Enhancements/Updates
====================
- Associated jobs and products are now displayed on the UI ingest detail page ([Issue 380](https://github.com/ngageoint/scale/issues/380))
- Minor improvement to handling of Scale Docker image tagging ([Issue 419](https://github.com/ngageoint/scale/issues/419))
- Added documentation for Job Configuration, a JSON document schema used internally by Scale ([Issue 218](https://github.com/ngageoint/scale/issues/218))
- UI now uses the REST API version prefix ([Issue 411](https://github.com/ngageoint/scale/issues/411))
- Metrics page now shows total sum/count ([Issue 433](https://github.com/ngageoint/scale/issues/433))
- System job types can now be paused ([Issue 393](https://github.com/ngageoint/scale/issues/393))
- Improved scheduler response to Mesos status updates; also the database now stores all Mesos task status updates ([Issue 412](https://github.com/ngageoint/scale/issues/412))
- Added file name filtering on the ingests page ([Issue 60](https://github.com/ngageoint/scale/issues/60))
- Added additional task/execution information to the job detail page ([Issue 430](https://github.com/ngageoint/scale/issues/430))

Bug Fixes
=========
- Fixes made to the UI nodes page ([Issue 410](https://github.com/ngageoint/scale/issues/410), [Issue 408](https://github.com/ngageoint/scale/issues/408))
- Unit test correction involving the mesos.interface Python library ([Issue 391](https://github.com/ngageoint/scale/issues/391))
- Fixed job re-queue button on job detail page ([Issue 427](https://github.com/ngageoint/scale/issues/427))
- Fixed recipe trigger page not handling data_types field ([Issue 428](https://github.com/ngageoint/scale/issues/428))
- Fixed pausing/resuming a node on the nodes page ([Issue 426](https://github.com/ngageoint/scale/issues/426))
- Fixed various issues with nodes REST API ([Issue 418](https://github.com/ngageoint/scale/issues/418))
- Fixed issue where finished tasks were not getting exit codes set to 0 ([Issue 359](https://github.com/ngageoint/scale/issues/359))
- Fixed bug where unset CONFIG_URI environment variables caused the scheduler to fail ([Issue 456](https://github.com/ngageoint/scale/issues/456))

JSON Schema Changes
===================
- N/A

Database Migrations
===================
- The job_exe current_stdout_url and current_stderr_url fields are removed as part of the new logging capability.
- A new table named task_update is created to hold all task status updates from Mesos.