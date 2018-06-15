This is a scratch space for random things, such as a temporary TODO list! :)

Updates needed in Seed branch:<br>
Make Data work with old results<br>
Need to disable saving of recipes until recipe redesign is done? We don't want to save recipe definition 2.0<br>
Do v6 job configuration REST API docs<br>
Make InvalidJobConfiguration a ValidationException (and update v6 JSON unit test)<br>
Implement JobConfiguration validation against a Seed manifest<br>
Rename job_config (2.0), add do_validate (update _convert_from_v2), and have it transition to new v6 configuration<br>
Have job_config be able to transition JobConfiguration to v2.0 JSON<br>
Use JobConfiguration to set priority and output workspaces in configurators (allow v1 job data to still set output workspaces)<br>
Transition remaining logic (pre/post tasks) that use output workspace in data<br>
Update job_models to save job configurations in correct JSON versions<br>
Update queue migration 15<br>
Move JobExecution stuff to job/execution/configuration<br>
Have v2.0 job data/job results/recipe data use the new v6 data JSON for saving into the database<br>
Need to add Docker image to job type revision and scheduling logic<br>
Consider how to handle errors<br>