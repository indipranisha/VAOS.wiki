# Storage and sample management — 1.3.24

Open the account menu → Settings → Storage. Wait for a measured usage snapshot
before changing limits. If measurements fail or the backend is older, save stays
disabled and a retry/unavailable message replaces the loading state.

## Limits

The sample cap cannot be below the current stored count. The managed-data budget
cannot be below existing managed usage or exceed 75% of currently free space on
the DATA volume. Projected additional crops must fit the selected budget and disk
headroom. Admission checks also run during supported writes. This is an
application policy, not an operating-system quota on all external processes.

## Date-based retention

Choose a local day, hour or custom range and preview it. The end is exclusive.
The preview shows sample count, exact image bytes and an estimate of attributable
SQLite storage. No record changes during preview. A signed short-lived preview
binds a later action to the selected records; changes require another preview.

Delete requires explicit count confirmation and the relevant deletion permission.
Transfer additionally requires sensitive access and an eligible attached external
volume. It writes a private SQLite archive containing images, labels, review
metadata and integrity hashes, verifies it, then removes local rows. Camera
credentials are excluded. Failures preserve local data; an archive may be retained
as a copy if final removal cannot complete. Keep the drive connected.

Active detector training blocks removal/transfer. SQLite pages become reusable
after deletion; physical file size need not shrink immediately. There is no
automatic VACUUM or archive reimport. Job status and preview tokens are process-local.

Read the detailed [storage policy](https://github.com/indipranisha/VAOS/blob/v1.3.24/docs/STORAGE.md)
and [range/archive contract](https://github.com/indipranisha/VAOS/blob/v1.3.24/docs/SAMPLE_STORAGE.md).
