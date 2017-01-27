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
- Scale will now submit tasks to pull the Scale Docker image on each node after the node has completed initial cleanup. This ensures that the Docker pull occurs within a task, allowing for more control and prevents initial pre-tasks and system jobs from failing due to Docker pull issues. ([Issue 614](https://github.com/ngageoint/scale/issues/614))
- The timeout system has been modified so that the job type timeout applies specifically to the main algorithm task, not the entire job execution. In addition, appropriate timeouts and reconciliation is performed for each task's staging and running duration. This will improve Scale's resiliency, as well as convey the actual problem when a timeout occurs. ([Issue 596](https://github.com/ngageoint/scale/issues/596))

Enhancements/Updates
====================
- System job timeouts are now system errors instead of algorithm errors ([Issue 632](https://github.com/ngageoint/scale/issues/632))
- Improved build system to optionally install/not install epel-release ([Issue 676](https://github.com/ngageoint/scale/issues/676))

Bug Fixes
=========
- Fixed bug with extra inputs in a job's data JSON that are not defined within the job type interface ([Issue 666](https://github.com/ngageoint/scale/issues/666))
- Fixed bug with S3 bucket validation ([Issue 667](https://github.com/ngageoint/scale/issues/667))
- Fixed bug where timed out job executions were failing to be cleaned up ([Issue 704](https://github.com/ngageoint/scale/issues/704))

JSON Schema Changes
===================
- N/A

Database Migrations
===================
- N/A