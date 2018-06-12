This is a scratch space for random things, such as a temporary TODO list! :)

Updates needed in Seed branch:
Make InvalidJobConfiguration a ValidationException
Implement JobConfiguration validation against a Seed manifest
Rename job_config (2.0) and have it transition to new v6 configuration
Have job_config be able to transition JobConfiguration to v2.0 JSON
Use JobConfiguration to set priority and output workspaces in configurators (allow v1 job data to still set output workspaces)
Update job_models to save job configurations in correct JSON versions
Update queue migration 15
Move JobExecution stuff to job/execution/configuration
Make Data work with old results
Have v2.0 job data/results use the new v6 data JSON for saving into the database