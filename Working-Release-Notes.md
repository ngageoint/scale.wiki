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
- New S3 mounting feature to improve performance for jobs that read only a small part of a large file from an S3 bucket ([Issue 389](https://github.com/ngageoint/scale/issues/389))
- New REST API allowing the user to re-process a recipe ([Issue 457](https://github.com/ngageoint/scale/issues/457))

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
- Errors with a results manifest now result in the job being tagged with algorithm errors instead of system errors ([Issue 129](https://github.com/ngageoint/scale/issues/129))
- The Scale scheduler and jobs now reconnect to logstash if it goes down and comes back up ([Issue 478](https://github.com/ngageoint/scale/issues/478))
- The Scale web server and logstash now reconnect to ElasticSearch if one or more executors go down ([Issue 442](https://github.com/ngageoint/scale/issues/442))
- On Scale scheduler restart, the Scale logstash container is also restarted automatically ([Issue 441](https://github.com/ngageoint/scale/issues/441))
- Scale UI displays information on superseded recipes ([Issue 345](https://github.com/ngageoint/scale/issues/345))
- Scale IO displays information on superseded jobs ([Issue 344](https://github.com/ngageoint/scale/issues/344))
- Updated job REST API to allow filter control for superseded jobs ([Issue 497](https://github.com/ngageoint/scale/issues/497))
- Updated recipe REST API to allow filter control for superseded recipes ([Issue 495](https://github.com/ngageoint/scale/issues/495))
- Updated sources REST API to include superseded fields ([Issue 483](https://github.com/ngageoint/scale/issues/483))
- Scale now also recognizes the ".nitf" extension for NITF files ([Issue 479](https://github.com/ngageoint/scale/issues/479))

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
- Fixed error display on the log page ([Issue 473](https://github.com/ngageoint/scale/issues/473))
- Fixed bug preventing the saving of data types in recipe triggers ([Issue 474](https://github.com/ngageoint/scale/issues/474))
- Fixed bug where incorrect use of the HTTP IF_MODIFIED_SINCE header was causing only partial logs to be visible within Scale ([Issue 434](https://github.com/ngageoint/scale/issues/434))
- Fixed bug where not all nodes would appear on the nodes page ([Issue 466](https://github.com/ngageoint/scale/issues/466))
- Fixed bug with creating a new Strike on the Strike page ([Issue 460](https://github.com/ngageoint/scale/issues/460))
- Fixed bug where HTTP 500 was returned when queuing a new job via the REST API ([Issue 508](https://github.com/ngageoint/scale/issues/508))

JSON Schema Changes
===================
- N/A

Database Migrations
===================
- The job_exe current_stdout_url and current_stderr_url fields are removed as part of the new logging capability.
- A new table named task_update is created to hold all task status updates from Mesos.