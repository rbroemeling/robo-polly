---
name: merge-pr
description: Merge explicitly authorized GitHub PRs with the requested method and a pinned head.
---

# merge-pr

1. Resolve the authorized repository and PR number. Pin the base branch and
   head SHA. Require `cross-review` at that head for work in this RoboPolly
   workflow. For other PRs honor any separately requested review. If already
   merged, report the existing merge commit.
2. Use the requested method, an allowed user or repository preference, or
   another allowed method. A required queue uses its configured method. Verify
   any explicit method against the allowed methods or
   `mergeQueue.configuration.mergeMethod` as applicable. Stop if unavailable
   or unverifiable.
3. Before writes, verify the PR is open and non-draft and the base is unchanged.
   On a changed head, restart at step 1 if cross-review applies, otherwise stop.
   Verify GitHub's required approvals and checks before merging or enqueuing.
   Use `wait-for-github` for pending checks and report other blockers.
4. Check title and body against the pinned diff, including for an already
   queued PR. Use `gh pr edit` only for stale or materially inaccurate fields,
   with `--body-file` for the body. Preserve issue links, closing keywords and
   required sections. Stop if the edit fails.
5. Never bypass protections. Immediately before a direct merge, repeat step 3
   and require a fresh GitHub `mergeStateStatus` of `CLEAN`, `HAS_HOOKS` or
   `UNSTABLE`, with required checks passing. Stop on any other or missing state.
   Use GitHub GraphQL `mergePullRequest` with the selected method, or
   `enqueuePullRequest` for a required queue. Both take the PR node ID and
   `expectedHeadOid`. Skip enqueue if `mergeQueueEntry.headCommit.oid` matches.
   For pending checks or changed head, return to step 3 within the same deadline.
6. Confirm `MERGED` and report the merge commit. While queued, use
   `wait-for-github` and read `mergeQueueEntry` on each refresh. Report queue
   removal, a changed head or deadline expiry without claiming a merge.
