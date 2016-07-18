**Known Issues**
- Over time Docker volumes created by Scale will accumulate on the nodes. These volumes will need to be deleted on a regular basis (recommended at least hourly). A script can be set up to run under cron or as a DCOS task that periodically deletes any dangling Docker volumes.

**Sprint 07-04-2016**

New Features
- New REST API to retrieve source file details ([Issue 349](https://github.com/ngageoint/scale/issues/349))

Enhancements/Updates
- Update to allow multiple Scale frameworks in Mesos without volume name collisions ([Issue 313](https://github.com/ngageoint/scale/issues/313))
- REST API updates to support superseding ([Issue 58](https://github.com/ngageoint/scale/issues/58), [Issue 59](https://github.com/ngageoint/scale/issues/59), [Issue 61](https://github.com/ngageoint/scale/issues/61), [Issue 62](https://github.com/ngageoint/scale/issues/62))
- Improved datagrid scrolling ([Issue 362](https://github.com/ngageoint/scale/issues/362))

Bug Fixes
- Fixed issue where job table would disappear ([Issue 376](https://github.com/ngageoint/scale/issues/376))
- Fixed issue creating new workspaces ([Issue 363](https://github.com/ngageoint/scale/issues/363))

JSON Schema Changes
- N/A

Database Migrations
- N/A

Deprecations
- N/A

**Sprint 06-20-2016**

New Features
- Implemented product superseding ([Issue 53](https://github.com/ngageoint/scale/issues/53))

Enhancements/Updates
- Updated S3 broker to handle EC2 role-based authentication ([Issue 360](https://github.com/ngageoint/scale/issues/360))
- Re-worked Job Load page in the UI ([Issue 284](https://github.com/ngageoint/scale/issues/284))

Bug Fixes
- Fixed ordering on job type failure rate page ([Issue 351](https://github.com/ngageoint/scale/issues/351))
- Fixed detection of task launch errors ([Issue 355](https://github.com/ngageoint/scale/issues/355))
- Fixed date/time formatting in the UI ([Issue 353](https://github.com/ngageoint/scale/issues/353))
- Fixed hanging issue in UI when re-queuing jobs ([Issue 329](https://github.com/ngageoint/scale/issues/329))

JSON Schema Changes
- N/A

Database Migrations
- N/A

Deprecations
- N/A

**Sprint 06-06-2016**

New Features
- Implemented recipe superseding ([Issue 52](https://github.com/ngageoint/scale/issues/52))
- New UI page to create/configure workspaces ([Issue 254](https://github.com/ngageoint/scale/issues/254))
- New workspace broker that handles AWS S3 buckets ([Issue 18](https://github.com/ngageoint/scale/issues/18))
- Created future standard for executable algorithm containers ([Issue 324](https://github.com/ngageoint/scale/issues/324)): [Seed](https://github.com/ngageoint/seed/)

Enhancements/Updates
- Mesos now performs a force pull before running each Docker task ([Issue 263](https://github.com/ngageoint/scale/issues/263))

Bug Fixes
- The UI now displays metrics in useful human-readable units ([Issue 341](https://github.com/ngageoint/scale/issues/341))
- The UI now longer creates a hyperlink for files with no valid link ([Issue 340](https://github.com/ngageoint/scale/issues/340))
- The UI now correctly handles more than 100 job types ([Issue 330](https://github.com/ngageoint/scale/issues/330), [Issue 316](https://github.com/ngageoint/scale/issues/316))
- Fixes for recipe editor ([Issue 295](https://github.com/ngageoint/scale/issues/295))

JSON Schema Changes
- N/A

Database Migrations
- The recipe_job table will be entirely re-written in order to support recipe superseding. This migration may take a very long time to complete.

Deprecations
- N/A
