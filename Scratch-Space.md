This is a scratch space for random things, such as a temporary TODO list! :)

Updates needed in Seed branch:<br>
Move JobExecution stuff to job/execution/configuration<br>
Have job_config be able to transition JobConfiguration to v2.0 JSON<br>
Implement JobConfiguration validation against a Seed manifest<br>
Update job/job_type models to save/retrieve job configurations in correct JSON versions<br>
Update recipe type models to save/retrieve job definitions in correct JSON versions<br>
Update queue migration 15<br>
Use JobConfiguration to set priority and output workspaces in configurators (allow v1 job data to still set output workspaces)<br>
Transition remaining logic (pre/post tasks) that use output workspace in data<br>
Have v2.0 job data/job results/recipe data use the new v6 data JSON for saving into the database<br>
Need to add Docker image to job type revision and scheduling logic<br>
Consider how to handle errors<br>