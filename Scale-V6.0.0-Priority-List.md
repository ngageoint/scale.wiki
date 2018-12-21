# Scale V6
This is the revised implementation priority list for Scale V6, with a target release date of end of January, 2019.

## [Seed Integration](https://github.com/ngageoint/scale/projects/3)
Scale v6 will fully support Seed integration.

### TODO / IP:
* Documentation update for algorithm development ([Issue 998](https://github.com/ngageoint/scale/issues/998))

<details>
<summary> These will not be completed before v6.0.0</summary>

* Inject Recipe Metadata As Environment Variables To Each Job ([Issue 1458](https://github.com/ngageoint/scale/issues/1458))
* System job for moving files ([Issue 1161](https://github.com/ngageoint/scale/issues/1161))
</details>

### Completed:
<details>
<summary>Items completed for seed integration</summary>

* Seed Parse Data ([Issue 1157](https://github.com/ngageoint/scale/issues/1157))
* Design v6 Job Type and Job REST APIs ([Issue 1204](https://github.com/ngageoint/scale/issues/1204))
* Seed implementation roadmap ([Issue 927](https://github.com/ngageoint/scale/issues/927))
* Seed implemenation phase 1 ([Issue 971](https://github.com/ngageoint/scale/issues/971))
* Seed 1.0.0 Schema update ([Issue 1225](https://github.com/ngageoint/scale/issues/1225))
* Append packageVersion for Seed job types to Docker image ([Issue 1232](https://github.com/ngageoint/scale/issues/1232))
* Fix Seed error bugs ([Issue 1234](https://github.com/ngageoint/scale/issues/1234))
* Fix error caching bug ([Issue 1236](https://github.com/ngageoint/scale/issues/1236))
* Support side-car metadata capture from Seed job types ([Issue 1228](https://github.com/ngageoint/scale/issues/1228))
* Fix bug with triggering Seed jobs ([Issue 1238](https://github.com/ngageoint/scale/issues/1238))
* Fix bug in Seed job pre-task ([Issue 1240](https://github.com/ngageoint/scale/issues/1240))
* Fix v5 job details bugs ([Issue 1242](https://github.com/ngageoint/scale/issues/1242))
* Fix bug passing Seed job results to legacy job ([Issue 1245](https://github.com/ngageoint/scale/issues/1245))
* Fix Seed command expression ([Issue 1248](https://github.com/ngageoint/scale/issues/1248))
* Fix bug clearing job output directory ([Issue 1252](https://github.com/ngageoint/scale/issues/1252))
* Parse Scale file meta-data for Seed ([Issue 1106](https://github.com/ngageoint/scale/issues/1106))
* Fix Seed manifest bugs ([Issue 1301](https://github.com/ngageoint/scale/issues/1301))
* v6 Job Type create breaks on missing tags ([Issue 1307](https://github.com/ngageoint/scale/issues/1307))
* Remove concat logic for job_type docker_image ([Issue 1310](https://github.com/ngageoint/scale/issues/1310))
* Fix bug with Seed job capturing manifest json with wildcard capture pattern ([Issue 1316](https://github.com/ngageoint/scale/issues/1316))
* Fix Seed missing output error ([Issue 1247](https://github.com/ngageoint/scale/issues/1247))
* Copy job source meta-data fields to product ([Issue 1194](https://github.com/ngageoint/scale/issues/1194))
* Check for job type workspace in pre-task ([Issue 1321](https://github.com/ngageoint/scale/issues/1321))
* Inject Recipe Metadata As Environment Variables To Each Job ([Issue 1458](https://github.com/ngageoint/scale/issues/1458))
</details>

## [Recipe Redesign](https://github.com/ngageoint/scale/projects/21)
Recipes will be redesigned to operate on data filtering instead of triggers. Recipes may be comprised of sub-recipes.

### TODO / IP:
* Implement data filters ([Issue 1384](https://github.com/ngageoint/scale/issues/1384))
* Add conditions to v6 recipe definition JSON Schema ([Issue 1385](https://github.com/ngageoint/scale/issues/1385))
* Determine non-breaking changes between revisions ([Issue 1267](https://github.com/ngageoint/scale/issues/1267))

### Nice-to-Haves:
* Diagnostic recipe ([Issue 1191](https://github.com/ngageoint/scale/issues/1191))
* Add conditions to diagnostic recipe ([Issue 1197](https://github.com/ngageoint/scale/issues/1197))

### Completed:
<details>
<summary> Items completed for recipe redesign</summary>

* Handle recipe conditions in update_recipe message ([Issue 1175](https://github.com/ngageoint/scale/issues/1175))
* Message to create recipe conditions ([Issue 1382](https://github.com/ngageoint/scale/issues/1382))
* Message for recipe conditions ([Issue 1174](https://github.com/ngageoint/scale/issues/1174))
* Recipe conditions ([Issue 1173](https://github.com/ngageoint/scale/issues/1173))
* Use new recipe logic ([Issue 1177](https://github.com/ngageoint/scale/issues/1177))
* Handle recipe conditions in reprocess_recipes message ([Issue 1176](https://github.com/ngageoint/scale/issues/1176))
* Update message to reprocess recipes ([Issue 1172](https://github.com/ngageoint/scale/issues/1172))
* New message to update recipes ([Issue 1171](https://github.com/ngageoint/scale/issues/1171))
* New message to create jobs ([Issue 1169](https://github.com/ngageoint/scale/issues/1169))
* New message to process recipe inputs ([Issue 1168](https://github.com/ngageoint/scale/issues/1168))
* New message to process job input ([Issue 1167](https://github.com/ngageoint/scale/issues/1167))
* Update batch metrics ([Issue 1166](https://github.com/ngageoint/scale/issues/1166))
* Update recipe metrics ([Issue 1165](https://github.com/ngageoint/scale/issues/1165))
* New recipe handling 2.0 ([Issue 1184](https://github.com/ngageoint/scale/issues/1184))
* New recipe handling ([Issue 1163](https://github.com/ngageoint/scale/issues/1163))
* v6 GET Recipe REST APIs ([Issue 1179](https://github.com/ngageoint/scale/issues/1179))
</details>

## Recipe Editor
UI changes to support the new Recipe Redesign

## Batching
Completed

## Directory Scanning
See JM for notes

## Data Sets
Defined bundles of data; jobs/recipes could be kicked off with these data sets instead of being limited to single workspaces.

### TODO / IP:
* Data Sets ([Issue 1067](https://github.com/ngageoint/scale/issues/1067))

## [Purging file data and meta-data](https://github.com/ngageoint/scale/projects/18)

### TODO / IP:
* Purge file ([Issue 1087](https://github.com/ngageoint/scale/issues/1087))
* Create a flowchart for the message chain that comprises the purge process  ([Issue 1345](https://github.com/ngageoint/scale/issues/1345))

### Completed:
<details>
<summary>Items completed for File Purge</summary>

* Correct scale-delete-files fixture ([Issue 1425](https://github.com/ngageoint/scale/issues/1425))
* Filter PurgeResults record edits on trigger_event and not source_file ([Issue 1397](https://github.com/ngageoint/scale/issues/1397))
* Modify purg_jobs to have file_ancestry_link deleted before job_exe ([Issue 1394](https://github.com/ngageoint/scale/issues/1394))
* Add ability to stop purge ([Issue 1395](https://github.com/ngageoint/scale/issues/1395))
* Provide purge results ([Issue 1126](https://github.com/ngageoint/scale/issues/1126))
* v6 Purge Source File ReST API ([Issue 1212](https://github.com/ngageoint/scale/issues/1212))
* Fix purge workflow to only purge the given source file ([Issue 1342](https://github.com/ngageoint/scale/issues/1342))
* Purge source file message ([Issue 1211](https://github.com/ngageoint/scale/issues/1211))
* Recipe purge ([Issue 1210](https://github.com/ngageoint/scale/issues/1210))
* Delete job files message ([Issue 1209](https://github.com/ngageoint/scale/issues/1209))
* Seedify delete_files SYSTEM job ([Issue 1308](https://github.com/ngageoint/scale/issues/1308))
* File Purge - Remove records related to the Job model ([Issue 1207](https://github.com/ngageoint/scale/issues/1207))
* Create a system job that will unpublish a file ([Issue 1117](https://github.com/ngageoint/scale/issues/1117))
* purge_recipe unexpected function return ([Issue 1429](https://github.com/ngageoint/scale/issues/1429))
</details>

## No Longer Planned for V6
The following features from the previous Scale priority list will no longer be implemented as part of Scale v6. 

* Message-based product publish
* Custom executor
* Scaling up to 1000 nodes
* Logging 3.0
* Preemptive scheduling
* Auto-scaling nodes
* Scale PKI Authentication with external IdAM
* Job/Recipe Forking
* Data Affinity
* Recipe level metrics
* Multi-tenancy
* Scale products into ODS
* Process data from ODS