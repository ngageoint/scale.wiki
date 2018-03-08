Breaking changes that need to be made before going to v6

1. Deprecate (in v5) and remove (in v6) the ingest detail API by file name
2. Do issues 588 and 621 to remove docker_params and is_privileged
3. Remove resource fields (renaming one field) from job
4. Remove mem_required from job type and port REST APIs
5. New v6 requeue API (returns 202)
6. New v6 job and recipe detail APIs (update for Seed and recipe improvements)
7. New v6 queue job and queue recipe APIs should split data into input and configuration
8. Deprecate import/export APIs
9. New v6 create batch API should put configuration (i.e. priority) into configuration field
10. Rework v6 jobs API for Seed and make same query param changes as new v6 requeue API, also re-work include_superseded param so all are returned by default, also add batch and recipe info to return and allow filtering (Issue #1113)
11. Create new v6 job type create, get, and edit APIs for Seed (make sure it only lets you change appropriate fields, nothing in/from Seed manifest)
12. Remove v4
13. Rework error APIs for Seed
14. Rework reprocess recipe API to use messaging backend
15. Clear out the stuff from the database update and make users do the db update with the last version of Scale 5 and transition all algorithms to Seed before moving to Scale 6. This means the job_exe index (job_id, exe_num) and removal of batch_job and batch_recipe models will occur with the release of Scale 6.
16. Need to standardize all JSON on the same latest version as the REST API. REST API serializers need to use the Python classes to perform conversion to latest version and then strip out version info. Deprecated REST API serializers need to use Python class that matches their version to perform conversion and then strip out version info.
17. Create new v6 versions of every JSON schema. The new JSON for data (job_data, recipe_data, etc) should be designed to work with the Seed interface.
18. Get rid of is_active for job types and recipe types
19. New v6 recipes API, will have new fields for job counts and is_completed