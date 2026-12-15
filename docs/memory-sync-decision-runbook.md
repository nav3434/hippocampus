# Memory Sync decision identity recovery runbook

Status: source-only recovery procedure for SYS-12. Production deployment requires the approved exact source SHA and Operations execution.

## Defect

`memory_sync_decision_inventory` used to treat any observation whose free-text content merely contained the target `record_id` as an identity candidate. A cross-record reference such as an observation mentioning `rec-...` could therefore create a false `identity_conflict` even though that observation did not claim the target canonical identity.

The fixed selector considers an observation an identity candidate only when at least one identity-bearing field matches exactly:

- database `source` equals the requested snapshot path;
- a complete content line is exactly `record_id=<requested record id>`;
- a complete content line is exactly `snapshot_path=<requested snapshot path>`.

Free-text mentions do not count. The existing `exactDecision` validation is unchanged and remains fail-closed for true duplicates, source collisions, record-id collisions, wrong entity/type/kind, or ambiguous multiple candidates.

## Source acceptance

Before deployment, require:

1. Exact approved Git commit/PR HEAD.
2. `npm run typecheck` passes.
3. `npm run build` passes.
4. `tests/memory-sync-decision.test.ts` passes, including:
   - free-text reference to another record id is ignored;
   - source collision remains an identity conflict;
   - structured record-id collision remains an identity conflict;
   - duplicate exact identity remains an identity conflict;
   - exact legacy identity is still reused.

Do not reset or force-push canonical repositories, delete the blocked job, or create a replacement semantic snapshot.

## Minimal production recovery

Use the existing Memory Sync Decision deployment mechanism and `Dockerfile.memory-sync-decision`; do not introduce a new service or database.

1. Confirm `memory-sync.timer` is still stopped before changing the server.
2. Record current deployed image/container/source identity for rollback.
3. Deploy only the accepted Memory Sync Decision source build.
4. Read-only preflight the original blocked identity:
   - job: `job-7c736d897335c57812cfaacc`;
   - snapshot: `snapshots/finance/rec-7c736d897335c57812cfaacc.md`.
5. Confirm the unrelated project-management observation that merely references the finance record id is no longer returned as an identity candidate.
6. Confirm there is still no exact existing finance identity before allowing the job to proceed. If a true source/record-id collision or multiple exact candidates appear, stop fail-closed and do not call append.
7. Run the existing problematic job once through the normal Memory Sync path. Do not construct a replacement job and do not blindly retry an unknown write outcome.
8. Verify the resulting canonical writeback/readback in Git and the expected Hippocampus identity. Confirm the job did not perform a second remember for the same identity.
9. Only after the single E2E succeeds, restore the existing `memory-sync.timer` with Operations and verify its active state.

## Rollback

If deployment or the single E2E fails before a confirmed canonical write, restore the previously recorded Memory Sync Decision image/source and keep `memory-sync.timer` stopped. Preserve the original job for diagnosis; do not delete, reset, or recreate it.

If the write outcome is uncertain, do not retry. Reconcile the exact identity and Git writeback first using the existing fail-closed recovery path.
