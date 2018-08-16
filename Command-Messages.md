This is an overview of the various command messages:

**Message Type:** blocked_jobs<br>
**Inputs:** Up to 1000 job IDs, status change time<br>
**Next Commands:** update_recipe_metrics<br>
**Execute:**
 - Select and lock applicable job models
 - Update applicable jobs to BLOCKED status
 - Send update_recipe_metrics messages for affected recipes

**Message Type:** cancel_jobs<br>
**Inputs:** Up to 100 job IDs, cancel time<br>
**Next Commands:** update_recipe_metrics, update_recipes<br>
**Execute:**
 - Select and lock applicable job models
 - Update applicable jobs to CANCELED status
 - Mark applicable queue models as canceled
 - Send update_recipe_metrics messages for affected recipes
 - Send update_recipes messages to update dependent jobs that should now be BLOCKED

**Message Type:** cancel_jobs_bulk<br>
**Inputs:** Filter fields for started time, ended time, error categories, error IDs, job IDs, job type IDs, and status, current job ID field to track progress filtering across all jobs<br>
**Next Commands:** cancel_jobs_bulk, cancel_jobs<br>
**Execute:**
 - Select up to a max batch size of job models that fit the filter criteria
 - Compile list of job models that can be canceled
 - Send new cancel_jobs_bulk message with current job ID set to lowest job retrieved so progress is made through the jobs table
 - Send cancel_jobs messages for filtered jobs that can be canceled

**Message Type:** completed_jobs<br>
**Inputs:** Up to 100 (job_id, exe_num) pairs, ended time<br>
**Next Commands:** publish_job, update_recipe_metrics, update_recipes<br>
**Execute:**
 - Select and lock applicable job models
 - Ignore jobs for which this message is obsolete
 - Update jobs to COMPLETED that are in valid state
 - Set job output if execution output has been set
 - Query all jobs that are both COMPLETED and have output and create update_recipes and publish_job messages for them
 - Send update_recipe_metrics messages for affected recipes

**Message Type:** create_batch_recipes<br>
**Inputs:** Batch ID, flag to indicate if previous batch recipes are done, current recipe ID field to track progress re-processing previous batch recipes<br>
**Next Commands:** create_batch_recipes, reprocess_recipes<br>
**Execute:**
 - Retrieve batch
 - If this batch is re-processing a previous batch, select up to a max size of recipes from the previous batch (recipes < the current recipe ID tracker)
 - Send new reprocess_recipes messages for the previous batch recipes
 - If not finished with previous batch, send new create_batch_recipes message with current recipe ID set to lowest recipe retrieved so progress is made through the previous batch recipes

**Message Type:** create_job_exe_end<br>
**Inputs:** Up to 10 job_exe_end models<br>
**Next Commands:** None<br>
**Execute:**
 - Retrieve job_exe_end models with the given IDs to filter out any models that already exist
 - Bulk create the job_exe_end models that don't exist

**Message Type:** create_jobs<br>
**Inputs:** count, job_type_name, job_type_version, job_type_rev_num, event_id (optional), input_data (optional), root_recipe_id (optional), superseded_recipe_id (optional), recipe_id (optional), recipe_node_name (optional), batch_id (optional), process_input (optional)<br>
**Next Commands:** process_job_input<br>
**Execute:**
 - Retrieve job type and job type revision
 - Query database to see if these jobs have already been created, if so jump to last step
 - If job(s) to create belong to a recipe that is superseding another recipe, query to get the corresponding superseded jobs
 - Bulk create the new job models in the database
 - If the job(s) to create belong to a recipe, bulk create the recipe_node models in the database
 - If the job(s) have their input data or if they are in a recipe and process_input is True, send a process_job_input message for each new job

**Message Type:** delete_files<br>
**Inputs:** Up to 100 ScaleFile IDs, purge flag<br>
**Next Commands:** purge_jobs<br>
**Execute:**
 - If purge flag is `true`: Execute query to delete given ScaleFile entries
 - If purge flag is `false`: Execute query to mark given ScaleFile entries as deleted and unpublished

**Message Type:** failed_jobs<br>
**Inputs:** Up to 100 (job_id, exe_num) pairs sorted by error_id, ended time<br>
**Next Commands:** queued_jobs (for retried jobs), update_recipe_metrics, update_recipes (for failed jobs)<br>
**Execute:**
 - Select and lock applicable job models, then select for job related fields
 - Ignore jobs for which this message is obsolete
 - Jobs to retry are sent in queued_jobs messages
 - Jobs that aren't retried are updated to FAILED status and sent in update_recipes messages
 - Send update_recipe_metrics messages for affected recipes

**Message Type:** pending_jobs<br>
**Inputs:** Up to 1000 job IDs, status change time<br>
**Next Commands:** update_recipe_metrics<br>
**Execute:**
 - Select and lock applicable job models
 - Update applicable jobs to PENDING status
 - Send update_recipe_metrics messages for affected recipes

**Message Type:** process_job_input<br>
**Inputs:** Job ID<br>
**Next Commands:** queued_jobs<br>
**Execute:**
 - Query for job model with related job_type_rev, recipe and recipe__recipe_type_rev models
 - If job is in recipe and does not have input data yet:
   - Query job's recipe dependencies to get their output data
   - Combine dependency outputs into job's input data, and then validate and set input data on the job model
 - In a transaction:
   - Lock job model
   - Bulk create job input file models
   - Create file ancestry link models
   - Update job input meta-data fields (input_file_size, source_started, etc)
 - If job has never been queued, send queued_jobs message

**Message Type:** process_recipe_input<br>
**Inputs:** Recipe ID<br>
**Next Commands:** update_recipes<br>
**Execute:**
 - Query for recipe model with related recipe_type_rev, recipe and recipe__recipe_type_rev models
 - If recipe is a sub-recipe and does not have input data yet:
   - Query sub-recipe's recipe dependencies to get their output data
   - Combine dependency outputs into sub-recipe's input data, and then validate and set input data on the sub-recipe model
 - In a transaction:
   - Lock recipe model
   - Bulk create recipe input file models
   - Update recipe input meta-data fields (input_file_size, source_started, etc)
 - Send update_recipes message for recipe

**Message Type:** publish_job<br>
**Inputs:** Job ID<br>
**Next Commands:** None<br>
**Execute:**
 - Select job model with latest job_exe model
 - Publish the job's products<br>

**Message Type:** queued_jobs<br>
**Inputs:** Up to 100 (job_id, exe_num) pairs, requeue flag, optional priority<br>
**Next Commands:** update_recipe_metrics<br>
**Execute:**
 - Select and lock applicable job models
 - Ignore jobs for which this message is obsolete (also only accept jobs for first queue or re-queue depending on requeue flag)
 - Update applicable jobs to QUEUED status
 - Select QUEUED jobs with related fields
 - Select input files for QUEUED jobs
 - Bulk create new queue models
 - Send update_recipe_metrics messages for affected recipes

**Message Type:** purge_jobs<br>
**Inputs:** Up to 100 job IDs<br>
**Next Commands:** None<br>
**Execute:**
 - In a transaction:
   - Select JobExecution where job ID is in the list of given purge_job_ids
   - Select and Delete the following models (in order) where job_exe was selected:
     - TaskUpdate
     - JobExecutionOutput
     - JobExecutionEnd
   - Delete selected job_exes
   - Select and delete the following (in order) where job ID is in the list of given purge_job_ids:
     - FileAncestryLink
     - BatchJob
     - RecipeNode
     - JobInputFile
     - Queue
     - Job<br>

**Message Type:** reprocess_recipes<br>
**Inputs:** Up to 100 root recipe IDs, new recipe type revision ID, event ID, all_jobs boolean, job names, optional batch ID<br>
**Next Commands:** process_recipe_input, cancel_jobs, unpublish_jobs<br>
**Execute:**
 - Select and lock latest (non-superseded) recipe models for the given root recipe IDs
 - Select recipe type model and all needed recipe type revision models
 - Bulk create new recipe models
 - Supersede old recipe models
 - Select recipe_job models for all jobs in superseded recipes
 - Bulk create recipe_job models for jobs that are being copied into new recipes
 - Supersede old job models
 - Send cancel_jobs messages for all superseded jobs
 - Send unpublish_jobs messages for all jobs "deleted" from the superseded recipes
 - Send process_recipe_input messages for all new recipes

**Message Type:** requeue_jobs<br>
**Inputs:** Up to 100 (job_id, exe_num) pairs, optional priority<br>
**Next Commands:** queued_jobs, uncancel_jobs<br>
**Execute:**
 - Select job models and collect jobs that are valid for re-queue
 - Collect jobs that are valid for being uncanceled
 - Increase max_tries field for jobs that will be re-queued
 - Send queued_jobs messages to queue the jobs that will be re-queued
 - Send uncancel_jobs messages to uncancel jobs

**Message Type:** requeue_jobs_bulk<br>
**Inputs:** Filter fields for started time, ended time, error categories, error IDs, job IDs, job type IDs, and status, current job ID field to track progress filtering across all jobs, priority<br>
**Next Commands:** requeue_jobs_bulk, requeue_jobs<br>
**Execute:**
 - Select up to a max batch size of job models that fit the filter criteria
 - Compile list of job models that can be re-queued
 - Send new requeue_jobs_bulk message with current job ID set to lowest job retrieved so progress is made through the jobs table
 - Send requeue_jobs messages for filtered jobs that can be re-queued

**Message Type:** restart_scheduler<br>
**Inputs:** When timestamp<br>
**Next Commands:** failed_jobs, create_job_exe_end<br>
**Execute:**
 - Select job_exe models that match QUEUED/RUNNING job models
 - Create failed_jobs messages for (job ID and exe_num) pairs with scheduler-lost error
 - Create create_job_exe_end messages for job_exe models containing failed job_exe_end models with scheduler-lost error

**Message Type:** running_jobs<br>
**Inputs:** Up to 100 (job_id, exe_num) pairs sorted by node_id, started time<br>
**Next Commands:** update_recipe_metrics<br>
**Execute:**
 - Select and lock applicable job models
 - Check job status and exe_num to determine whether each job model should have full update (includes status), partial update (just node), or no update (since exe_num has increased)
 - Do a partial update per node to set node field
 - Do a single update to set status to RUNNING for all jobs that need a full update
 - Send update_recipe_metrics messages for affected recipes

**Message Type:** uncancel_jobs<br>
**Inputs:** Up to 1000 job IDs, uncancel time<br>
**Next Commands:** update_recipe_metrics, update_recipes<br>
**Execute:**
 - Select and lock applicable job models
 - Update applicable jobs to PENDING status
 - Send update_recipes messages for all job IDs
 - Send update_recipe_metrics messages for affected recipes

**Message Type:** unpublish_jobs<br>
**Inputs:** Up to 100 job IDs, unpublish time<br>
**Next Commands:** None<br>
**Execute:**
 - Mark all products produced by the given job IDs as unpublished

**Message Type:** update_batch_metrics<br>
**Inputs:** Up to 100 batch IDs<br>
**Next Commands:** None<br>
**Execute:**
 - Execute query to generate recipe metrics for the batch
 - Execute query to generate job metrics for the batch
 - Execute query to generate job metrics per job name for the batch

**Message Type:** update_recipe_metrics<br>
**Inputs:** Up to 100 recipe IDs<br>
**Next Commands:** update_recipe_metrics, update_batch_metrics<br>
**Execute:**
 - Update the job and sub-recipe count metrics in the given recipe models
 - Send update_recipe_metrics messages for recipes that contain this message's recipes
 - Send update_batch_metrics messages for batches associated with any top-level (not a sub-recipe) recipe updated by this message

**Message Type:** update_recipes<br>
**Inputs:** Up to 100 recipe IDs<br>
**Next Commands:** blocked_jobs, pending_jobs, process_job_input<br>
**Execute:**
 - Lock applicable recipe models
 - Process recipe handlers in batches, ensuring that each batch does not exceed 1000 jobs (unless a single recipe exceeds that on its own)
 - Bulk create job and recipe_job models for recipe jobs that are ready to be created
 - Create messages for recipe jobs that should be updated to BLOCKED/PENDING status
 - For jobs ready for their input, set the job input from the recipe input and ancestor inputs
 - Create process_job_input messages for jobs that are ready for first queue
 - Set is_completed for newly completed recipes
