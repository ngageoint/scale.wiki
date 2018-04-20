Breaking changes that need to be made before going to v6:

1. Do issues 588 and 621 to remove docker_params and is_privileged
2. Remove resource fields (renaming one field) from job
3. Remove mem_required from job type and port REST APIs
4. Remove v4 REST API
5. Clear out the stuff from the database update and make users do the db update with the last version of Scale 5 and transition all algorithms to Seed before moving to Scale 6. This means the job_exe index (job_id, exe_num) and removal of batch_job and batch_recipe models will occur with the release of Scale 6.

Changes to job type, job, and job execution REST APIs:
1. Create new v6 versions of every JSON schema. The new JSON for data (job_data, recipe_data, etc) should be designed to work with the Seed interface.
2. Get rid of is_active for job types
3. Rework v6 jobs API for Seed and make same query param changes as new v6 requeue API, also re-work include_superseded param so all are returned by default, also add batch and recipe info to return and allow filtering (Issue #1113)
4. New v6 job detail API (update for Seed)
5. New POST /jobs/requeue/ API has already been added
6. Create new v6 job type create, get, and edit APIs for Seed (make sure it only lets you change appropriate fields, nothing in/from Seed manifest)
7. APIs returning JSON must be returning correct schema version with version info stripped out

Changes to recipe type and recipe REST APIs:
1. Get rid of is_active for recipe types
2. New v6 recipes API, will have new fields for job counts and is_completed
3. Rework reprocess recipe API to use messaging backend
4. New v6 recipe detail APIs (update for Seed)
5. APIs returning JSON must be returning correct schema version with version info stripped out