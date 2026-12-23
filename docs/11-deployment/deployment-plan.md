# Proposed deployment and rollback plan

## Topology review
Compare a supervised local demonstration with a hosted API and separate media worker. Evaluate host permissions, private networking, scratch storage, protected credentials, allowed data regions, backups and spend limits. See [Figure 14](../14-diagrams/14-deployment.md).

## Later release procedure
Record the package identity and configuration schema, restore a cleared backup in isolation and verify migrations before promotion. Test sign-in, project access, upload status, an abstaining question and a short render. Verify a second user cannot retrieve any resulting object.

If a release fails, stop admission of new jobs, account for leased work, roll back compatible binaries and restore metadata only after reconciling revocations and artifact versions. Record elapsed recovery and any retained failures. No deployment exists.
