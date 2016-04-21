Sprint 03-28-2016

Features
- Upgraded Django REST Framework to the latest 3.3.x release.
- REST API now includes a version prefix in all URLs. i.e. /v3/job-types/
- Added a new REST API /version to get the current version/build information.
- Added new example algorithms:
 - Adaptive Cosine Estimation spectral matching
 - Principal Components Analysis of spectral bands
 - Ingest plugin for generic binary data
 - Calculate a visual hash (image) from generic binary data

Bug Fixes
- Fixed travis build issues

Deprecations
- Old REST API URLs without a version prefix will be removed in a future release.

Sprint 04-11-2016

Features
- Improved Scale error tracking to detect task launch issues and general algorithm errors with no exit code mapping

Bug Fixes
- Fixed issues tracking NFS and database errors that occur in the pre and post tasks