Breaking Changes
================
- The new logging system requires Scale to have access to a logstash Docker image and access to an ElasticSearch cluster. New environment variables are required to connect Scale to logstash (env SCALE_LOGGING_ADDRESS) and ElasticSearch (env SCALE_ELASTICSEARCH_URL). See the documentation for more info.
- Use of the REST API without a version in the URL is now removed. All REST API calls now require an explicit version specified in the URL (ex. http://host.domain/api/v3/status/). Right now both v3 and v4 versions are supported. See the REST API documentation for more details.

Deprecated
==========
- The v3 version of the REST API is now deprecated. We recommend that you migrate all use of the Scale REST API to use the new v4 REST API. There are only a few changes between the v3 and v4 versions:
  1. The old log API /job-executions/{id}/logs/ is NOT available in v4 (returns 404).
  2. For the job details API, v4 does not include the deprecated "input_files" and "products" fields while v3 still does.
  3. For the recipe details API, v4 does not include the deprecated "input_files" field while v3 still does.

Known Issues
============
- Over time Docker volumes created by Scale will accumulate on the nodes. These volumes will need to be deleted on a regular basis (recommended at least hourly). A script can be set up to run under cron or as a DC/OS task that periodically deletes any dangling Docker volumes.

New Features
============
- New logging capability utilizing logstash and ElasticSearch ([Issue 15](https://github.com/ngageoint/scale/issues/15), also many other issues). The new logging capability greatly improves scheduler performance as the scheduler no longer has to collect logs after a job completes. Also the logging display in the Scale UI now joins messages from stdout and stderr into a single stream that highlights the stderr messages in red. With log messages stored in ElasticSearch, users now have the option of using additional tools on top of ElasticSearch (such as Kibana) for searching/analyzing Scale logs.
- New env var CONFIG_URI allows Scale to pass a Docker credentials file to Mesos for running Docker tasks ([Issue 370](https://github.com/ngageoint/scale/issues/370))
- New UI page for creating and managing Strikes ([Issue 287](https://github.com/ngageoint/scale/issues/287))
- New S3 mounting feature to improve performance for jobs that read only a small part of a large file from an S3 bucket ([Issue 389](https://github.com/ngageoint/scale/issues/389))
- New REST API allowing the user to re-process a recipe ([Issue 457](https://github.com/ngageoint/scale/issues/457))
- New capability to create "batches" that re-process a large collection of recipes through the REST API ([Issue 54](https://github.com/ngageoint/scale/issues/54), [Issue 63](https://github.com/ngageoint/scale/issues/63), [Issue 64](https://github.com/ngageoint/scale/issues/64), [Issue 65](https://github.com/ngageoint/scale/issues/65))
- v3 REST API is deprecated in favor of the new v4 REST API; also the deprecated ability to omit a version in the URL (which defaulted to v3) has been removed ([Issue 536](https://github.com/ngageoint/scale/issues/536))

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
- Scale UI displays information on superseded jobs ([Issue 344](https://github.com/ngageoint/scale/issues/344))
- Updated job REST API to allow filter control for superseded jobs ([Issue 497](https://github.com/ngageoint/scale/issues/497))
- Updated recipe REST API to allow filter control for superseded recipes ([Issue 495](https://github.com/ngageoint/scale/issues/495))
- Updated sources REST API to include superseded fields ([Issue 483](https://github.com/ngageoint/scale/issues/483))
- Scale now also recognizes the ".nitf" extension for NITF files ([Issue 479](https://github.com/ngageoint/scale/issues/479))
- Scale UI now tails job logs using the new logging system ([Issue 472](https://github.com/ngageoint/scale/issues/472))
- Improvements to the Scale DC/OS package ([Issue 507](https://github.com/ngageoint/scale/issues/507), [Issue 546](https://github.com/ngageoint/scale/issues/546), [Issue 547](https://github.com/ngageoint/scale/issues/547), [Issue 557](https://github.com/ngageoint/scale/issues/557))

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
- Improved performance for post-task database query ([Issue 44](https://github.com/ngageoint/scale/issues/44))
- Fixed bug where database integer overflows caused failures in the Scale daily metrics generation ([Issue 525](https://github.com/ngageoint/scale/issues/525))
- Bug fix for the Re-queue Job REST API ([Issue 532](https://github.com/ngageoint/scale/issues/532))
- Fixed bug causing job failures for optional inputs ([Issue 485](https://github.com/ngageoint/scale/issues/485))
- Bug fix so that invalid geometries in results manifests result in an "Invalid Results Manifest" error ([Issue 509](https://github.com/ngageoint/scale/issues/509))
- Removed unnecessary stderr logging from pre and post tasks ([Issue 446](https://github.com/ngageoint/scale/issues/446))
- Bug fix allowing the UI recipe editor to accept not filling in a media type ([Issue 511](https://github.com/ngageoint/scale/issues/511))

JSON Schema Changes
===================
- N/A

Database Migrations
===================
- The job_exe current_stdout_url and current_stderr_url fields are removed as part of the new logging capability.
- A new table named task_update is created to hold all task status updates from Mesos.
- New tables are created for the new batch feature.
- Some metrics table fields have been converted from Integer to BigInteger to handle large metric values.