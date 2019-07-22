NOTE!!!!!!!
============
The next release needs to tell users to transition to use input file meta-data (replacing parse system) and using ingest recipes (replacing trigger system) when these replacement features are added. Also the next release should comment on message changes so admins should pause Scale and flush jobs through before upgrading Scale.
When releasing Scale v6.0.0, we need to include prominently in the release notes that legacy jobs (legacy interface in their job type revision) will not be able to be queued (they will be ignored).

Seed Job Support
===========
Scale now has support for Seed-compliant jobs. [Seed](https://github.com/ngageoint/seed) is a standard designed to encapsulate batch jobs within Docker containers. Seed allows for a Dockerized job to specify its inputs, outputs, resource requirements, etc. and enables easy and fast deployment with a Seed-compatible job framework (such as Scale). Legacy job types are now considered deprecated. After upgrading to Scale v5.6.0, users should transition all of their jobs to be Seed-compliant. In Scale v6.0.0, all support for legacy job types will be removed.

Dependencies
============
- DC/OS 1.10+
- Docker 1.13+
- ElasticSearch 2.4
- PostgreSQL 9.4+, PostGIS 2.0+
- Message Broker (RabbitMQ 3.6 or Amazon Web Services SQS)
- Vault 0.6.2+ (only if not using DC/OS Enterprise for secrets storage)

Future Deprecated (Do NOT include in release notes)
===================================================
N/A

Breaking Changes
================
The v5 REST API has been deprecated and replaced by the v6 REST API. See the REST API documentation for all of the details on the v6 REST API. The following list details some of the major changes from v5 to v6:

- The /v5/jobs/executions/, /v5/job-executions/ and /v5/job-executions/{id}/ APIs are deprecated and have been replaced by /v6/jobs/{job-id}/executions/ and /v6/jobs/{job-id}/executions/{exe-num}/.
- The /v5/recipes/{id}/ API has been replaced by a v6 version. The new v6 version has a different response: the "inputs" section is removed, the "data" section is renamed to "input", and the "recipe_type" section will only contain "id", "name", "version", "title", and "description". The /v5/queue/new-recipe/ and /v5/recipes/{id}/reprocess/ APIs are also replaced with new v6 versions with the same changes in the response.
- The /v5/jobs/, /v5/jobs/{id}/, /v5/queue/new-job/, and /v5/queue/requeue-jobs/ APIs have been replaced with new v6 versions.
- The v5 sources, products, and import/export REST APIs have been deprecated. There are no v6 versions of these APIs.
- Deprecated the "reprocess_recipes" message in favor of a create-recipes message ([Issue 1172](https://github.com/ngageoint/scale/issues/1172))

Deprecated
==========
- Legacy job types are now deprecated. Please transition all of your job types to be [Seed-compliant](https://github.com/ngageoint/seed).


Known Issues
============
- Batch is not yet completely functional. This will be corrected by 7.1.0

New Features
============
- 

Enhancements/Updates
====================
- Now showing job/job type max tries ([#1697](https://github.com/ngageoint/scale/issues/1697))
- Added is_active filtering to job type status ([#1696](https://github.com/ngageoint/scale/issues/1696))
- Updated the way nvidia-docker is called ([#1685](https://github.com/ngageoint/scale/issues/1685))
- Added an authentication toggle for testing purposes ([#1672](https://github.com/ngageoint/scale/issues/1672))
- Added checklist for system testing ([#1669](https://github.com/ngageoint/scale/issues/1669))
- Made media types not required to match ([#1668](https://github.com/ngageoint/scale/issues/1668))
- Added a diagnostic recipe ([#1667](https://github.com/ngageoint/scale/issues/1667))
- Added JSON output to result data ([#1660](https://github.com/ngageoint/scale/issues/1660))
- Updated job_id and exe_num index to unique ([#1659](https://github.com/ngageoint/scale/issues/1659))
- Removed old job_exe fields ([#1658](https://github.com/ngageoint/scale/issues/1658))
- Kick off recipes from ingest jobs ([#1656](https://github.com/ngageoint/scale/issues/1656))
- Allowed cancel of old strike jobs ([#1644](https://github.com/ngageoint/scale/issues/1644))
- Removed old database updater code ([#1641](https://github.com/ngageoint/scale/issues/))
- Attached conditions to optional output ([#1634](https://github.com/ngageoint/scale/issues/1634))
- Added default registry to silo deploy ([#1631](https://github.com/ngageoint/scale/issues/1631))
- Added documentation for the DATABASE_URL usage ([#1617](https://github.com/ngageoint/scale/issues/1617))
- Added shoudl_be_retried field to error API ([#1613](https://github.com/ngageoint/scale/issues/1613))
- Added retry of system errors ([#1611](https://github.com/ngageoint/scale/issues/1611))
- Allowed editing of recipe type is_active flag ([#1608](https://github.com/ngageoint/scale/issues/1608))
- Updated validation for seed manifest to match the seed cli ([#1604](https://github.com/ngageoint/scale/issues/1604))
- Added seed-silo to the scale deploy ([#1599](https://github.com/ngageoint/scale/issues/1599))
- set_recipe_input_data_v6 contained trigger references ([#1591](https://github.com/ngageoint/scale/issues/1591))
- Temporarily disabled batches ([#1581](https://github.com/ngageoint/scale/issues/1581))
- Added error when creating two errors with the same name/job-type-name combination ([#1567](https://github.com/ngageoint/scale/issues/1567))
- Converted configurations to v6 ([#1551](https://github.com/ngageoint/scale/issues/1551))
- Updated the recipe type documentation ([#1540](https://github.com/ngageoint/scale/issues/1540))
- Populated legacy job data ([#1537](https://github.com/ngageoint/scale/issues/1537))
- Added support for periods in API urls ([#1536](https://github.com/ngageoint/scale/issues/1536))
- Replaced logstash with fluentd ([#1531](https://github.com/ngageoint/scale/issues/1531))
- Updated the Job Type base serializer to include is_paused and unmet_resources ([#1528](https://github.com/ngageoint/scale/issues/1528))
- Added missing v6 job type endpoints ([#1527](https://github.com/ngageoint/scale/issues/1527))
- Added fields to recipes API for gallery view ([#1526](https://github.com/ngageoint/scale/issues/1526))
- Backport decline offers patch ([#1525](https://github.com/ngageoint/scale/issues/1525))
- Verified X-Pack protected Elasticsearch support ([#1520](https://github.com/ngageoint/scale/issues/1520))
- Outstanding Scale offers in mesos ([#1516](https://github.com/ngageoint/scale/issues/1516))
- Reset the unmet_resources flag after a while ([#1511](https://github.com/ngageoint/scale/issues/1511))
- Added `v7` support for all API calls ([#1508](https://github.com/ngageoint/scale/issues/1508))
- Added the job-type-names endpoint ([#1503](https://github.com/ngageoint/scale/issues/1503))
- Removed the v5 APIs ([#1500](https://github.com/ngageoint/scale/issues/1500),[#1501](https://github.com/ngageoint/scale/issues/1501),[#1502](https://github.com/ngageoint/scale/issues/1502))
- Added job type resource warnings for resources with non-supported names ([#1493](https://github.com/ngageoint/scale/issues/1493))
- Added resource warnings for jobs that will never be scheduled due to unfulfilled resources ([#1492](https://github.com/ngageoint/scale/issues/1492))
- Added support for a Cancel All button ([#1483](https://github.com/ngageoint/scale/issues/1483))
- Added ID to job type list REST API results ([#1482](https://github.com/ngageoint/scale/issues/1482))
- Added warnings displaying cleanup failures ([#1445](https://github.com/ngageoint/scale/issues/1445))
- Removed old recipe code ([#1377](https://github.com/ngageoint/scale/issues/1377))
- Added details for queued jobs ([#1335](https://github.com/ngageoint/scale/issues/1335))
- Disabled trigger rules in v5 ([#1322](https://github.com/ngageoint/scale/issues/1322))
- Removed greedy GPU scheduling logic ([#1306](https://github.com/ngageoint/scale/issues/1306))
- DCOS SDK integration ([#1282](https://github.com/ngageoint/scale/issues/1282))
- Added the Scale v6 UI into Docker images ([#1270](https://github.com/ngageoint/scale/issues/1270))
- Removed the trigger system ([#1181](https://github.com/ngageoint/scale/issues/1181))
- Removed legacy job types ([#1155](https://github.com/ngageoint/scale/issues/1155))
- Clear out database update ([#1149](https://github.com/ngageoint/scale/issues/1149))
- Changed the job execution index to be unique ([#1055](https://github.com/ngageoint/scale/issues/1055))
- Return all JSON fields in correct version for API called ([#1042](https://github.com/ngageoint/scale/issues/1042))
- Scheduler Warnings/Errors ([#1032](https://github.com/ngageoint/scale/issues/1032))
- Added 'Cancel All' functionality to Jobs list ([#682](https://github.com/ngageoint/scale/issues/682))
- Removed job type is_privileged ([#621](https://github.com/ngageoint/scale/issues/621))
- Removed the Job Type docker_params ([#588](https://github.com/ngageoint/scale/issues/508))
- Updated the Meso interface install ([#406](https://github.com/ngageoint/scale/issues/406))
- Django Auth Integration ([#280](https://github.com/ngageoint/scale/issues/280))
- Upgraded to the latest Mesos ([#21](https://github.com/ngageoint/scale/issues/21))


Bug Fixes
=========
- Removed trying to set sharedmem ([#1720](https://github.com/ngageoint/scale/issues/1720))
- Corrected issue with SILO_URL and UI deployment ([#1709](https://github.com/ngageoint/scale/issues/1709))
- Corrected not being able to update scheduled job types ([#1706](https://github.com/ngageoint/scale/issues/1706))
- Corrected invalid invalid resources warnings ([#1705](https://github.com/ngageoint/scale/issues/1705))
- Corrected errors validation 400 response ([#1701](https://github.com/ngageoint/scale/issues/1701))
- Blocking user from creating job and recipe with the name `validation` ([#1695](https://github.com/ngageoint/scale/issues/1695))
- Corrected error validating recipe with condition node ([#1693](https://github.com/ngageoint/scale/issues/1693))
- Corrected scans endlessly listed as QUEUED ([#1691](https://github.com/ngageoint/scale/issues/1691))
- Corrected workspace description optional bug ([#1689](https://github.com/ngageoint/scale/issues/1689))
- Corrected alter index bug ([#1682](https://github.com/ngageoint/scale/issues/1682))
- Corrected bug where jobs weren't being canceled ([#1666](https://github.com/ngageoint/scale/issues/1666))
- Corrected security vulnerability with dependency ([#1661](https://github.com/ngageoint/scale/issues/1661))
- Corrected paged results returning 403 forbidden ([#1654](https://github.com/ngageoint/scale/issues/1654))
- Corrected error when updating strike job input data ([#1650](https://github.com/ngageoint/scale/issues/1650))
- Corrected error validating empty outputs ([#1649](https://github.com/ngageoint/scale/issues/1649))
- Corrected requeuejobsview missing serializer_class ([#1648](https://github.com/ngageoint/scale/issues/1648))
- Corrected stuck strike jobs issue ([#1647](https://github.com/ngageoint/scale/issues/1647))
- Corrected error where v6 batches don't override priority ([#1645](https://github.com/ngageoint/scale/issues/1645))
- Corrected stale status bug ([#1642](https://github.com/ngageoint/scale/issues/1642))
- Corrected daily metrics job failure ([#1640](https://github.com/ngageoint/scale/issues/
- Corrected job type details 500 error ([#1639](https://github.com/ngageoint/scale/issues/))
- Corrected recipe types server 500 error ([#1638](https://github.com/ngageoint/scale/issues/1638))
- Added logic to catch multiple POSTS of the same recipe type definition ([#1636](https://github.com/ngageoint/scale/issues/1636))
- Corrected recipe type 500 error ([#1633](https://github.com/ngageoint/scale/issues/1633))
- Corrected issue where bootstrap was not passing consistent BACKEND variable ([#1628](https://github.com/ngageoint/scale/issues/1628))
- Corrected bug where legacy job types crash Scale ([#1626](https://github.com/ngageoint/scale/issues/1626))
- Corrected the Scale Casino recipe type ([#1624](https://github.com/ngageoint/scale/issues/1624))
- Corrected migration causing OOM with large dataset ([#1620](https://github.com/ngageoint/scale/issues/1620))
- Corrected invalid .yml files bug ([#1615](https://github.com/ngageoint/scale/issues/1615))
- Corrected reprocessing recipe doesn't use latest recipe revision bug ([#1601](https://github.com/ngageoint/scale/issues/1601))
- Corrected requeue all button can't filter on job type in 5.9 ([#1600](https://github.com/ngageoint/scale/issues/1600))
- Removed unnecessary required recipe type revision number from ingest configuration ([#1598](https://github.com/ngageoint/scale/issues/1598))
- v5.9.x job-type validation throws no attribute error ([#1595](https://github.com/ngageoint/scale/issues/1595))
- Corrected bug where updating recipe type revision broke strikes ([#1594](https://github.com/ngageoint/scale/issues/1594))
- Corrected recipe message bomb ([#1593](https://github.com/ngageoint/scale/issues/1593))
- Corrected REST API broken in 5.9.x ([#1590](https://github.com/ngageoint/scale/issues/1590))
- Corrected bug where fluentd deploy sometimes drops ([#1589](https://github.com/ngageoint/scale/issues/1589))
- Corrected batch job priority bug ([#1586](https://github.com/ngageoint/scale/issues/1586))
- Corrected issue where batches were taking too long ([#1580](https://github.com/ngageoint/scale/issues/1580))
- Corrected issue where updated recipe definition message wasn't being added to message factory ([#1574](https://github.com/ngageoint/scale/issues/1574))
- Corrected error queueing v6 recipe from parse job ([#1572](https://github.com/ngageoint/scale/issues/1572))
- Corrected issue where batch_id column in the scale_file table was empty ([#1571](https://github.com/ngageoint/scale/issues/1571))
- Corrected issue where Scale UI wasn't working in IE 11 ([#1568](https://github.com/ngageoint/scale/issues/1568))
- Corrected bug where couldn't edit legacy job type used in v6 recipe ([#1566](https://github.com/ngageoint/scale/issues/1566))
- Corrected bug where INPUT_METADATA environment variable is too long ([#1565](https://github.com/ngageoint/scale/issues/1565))
- Corrected workspace lost when superseding v6 recipe ([#1564](https://github.com/ngageoint/scale/issues/1564))
- Corrected duplicate job type creation attempt returns 500 error ([#1562](https://github.com/ngageoint/scale/issues/1562))
- Corrected job configuration bugs ([#1559](https://github.com/ngageoint/scale/issues/1559))
- Corrected reprocess recipe failures ([#1555](https://github.com/ngageoint/scale/issues/1555))
- Corrected infinite message loop ([#1554](https://github.com/ngageoint/scale/issues/1554))
- Corrected bug where data_type_tags was being saved as a set() ([#1552](https://github.com/ngageoint/scale/issues/1552))
- Check in GPU resource validation was missing ([#1548](https://github.com/ngageoint/scale/issues/1548))
- Typo in models.py prevented logging from being displayed ([#1457](https://github.com/ngageoint/scale/issues/1547))
- Single File Directory Bug ([#1545](https://github.com/ngageoint/scale/issues/1545))
- Corrected bug in the 6.9.0 job_data save_parse_results ([#1542](https://github.com/ngageoint/scale/issues/1542))
- Corrected issue in deployment where LOGSTASH_DOCKER_IMAGE was unset ([#1541](https://github.com/ngageoint/scale/issues/1541))
- Corrected v5 job details serializer bug ([#1538](https://github.com/ngageoint/scale/issues/1538))
- Corrected v6 error api filtering ([#1524](https://github.com/ngageoint/scale/issues/1524))
- Added support for other characters in data type tags ([#1518](https://github.com/ngageoint/scale/issues/1518))
- Corrected bootstrap failure on DCOS 1.10.9 ([#1479](https://github.com/ngageoint/scale/issues/1479))
- Corrected bug where recipe jobs were stuck in pending state ([#1438](https://github.com/ngageoint/scale/issues/1438))
- Corrected deadlocks when locking job models ([#1102](https://github.com/ngageoint/scale/issues/1102))

Database Migrations
===================
These are relatively quick database changes applied using [Django migrations](https://docs.djangoproject.com/en/1.11/topics/migrations/) to alter tables, constraints, indexes, etc. The migrations are applied during the start up of the Scale scheduler.
- Related to v5:
- The ___ of the job type execution fields were removed.

Database Updates
================
These are long running database changes related to actual data row updates that run in the background in a Scale system task. These updates are performed while Scale is running so they don't increase down time when deploying a new Scale version.
- N/A