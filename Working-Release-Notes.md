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
- Nodes now run health check tasks periodically that monitor various health conditions of the node. If a node is unhealthy, it goes into a DEGRADED state that prevents the running of new jobs. This also removes the old automatic node pausing capability. ([Issue 713](https://github.com/ngageoint/scale/issues/713), [Issue 723](https://github.com/ngageoint/scale/issues/723))

Enhancements/Updates
====================
- System job timeouts are now system errors instead of algorithm errors ([Issue 632](https://github.com/ngageoint/scale/issues/632))
- Improved build system to optionally install/not install epel-release ([Issue 676](https://github.com/ngageoint/scale/issues/676))
- Created system errors for missing and deleted job input files, as well as added new field to indicate which errors should be automatically retried ([Issue 700](https://github.com/ngageoint/scale/issues/700))
- The scale_file, product_file and source_file tables were refactored to improve database performance when querying for files ([Issue 708](https://github.com/ngageoint/scale/issues/708))
- New REST API for returning the products from a given source file ([Issue 729](https://github.com/ngageoint/scale/issues/729))
- Added ability to filter by data time to source file REST API ([Issue 669](https://github.com/ngageoint/scale/issues/669))

Bug Fixes
=========
- Fixed bug with extra inputs in a job's data JSON that are not defined within the job type interface ([Issue 666](https://github.com/ngageoint/scale/issues/666))
- Fixed bug with S3 bucket validation ([Issue 667](https://github.com/ngageoint/scale/issues/667))
- Fixed bug where timed out job executions were failing to be cleaned up ([Issue 704](https://github.com/ngageoint/scale/issues/704))
- Fixed bug when job type default settings are defined with non-string values ([Issue 722](https://github.com/ngageoint/scale/issues/722))
- Fixed bug where new jobs created by re-processing were not correctly marked as BLOCKED ([Issue 711](https://github.com/ngageoint/scale/issues/711))

JSON Schema Changes
===================
- N/A

Database Migrations
===================
- A new field, should_be_retried, is added to the error table to indicate which errors should be automatically retried.
- There are significant database changes as a result of the scale_file refactor. The ingest and file_ancestry_link tables have their source_file and product_file foreign keys changed to be based on scale_file.id. The fields in source_file and product_file are added to the scale_file table. Temporary copies of the source_file and product_file tables are made, those two tables are dropped, and the copied source and product data is merged into the scale_file table. In addition, the scale_file table has a new field called file_type that indicates if a file is a 'SOURCE' or 'PRODUCT'. New indexes are set up for the new scale_file fields. **This migration is very expensive and can take a considerable amount of time depending on the size of the scale_file table. As one reference point, the migration took approximately 3 hours to perform with a scale_file table containing approximately 4 million rows.**
- A new field, batch_id, is added to the file_ancestry_link table and is populated with the correct, historical batch IDs. This migration takes time proportional to the number of recipes that have been created through batches.
- The scheduler table fields max_node_errors and node_error_period are removed.