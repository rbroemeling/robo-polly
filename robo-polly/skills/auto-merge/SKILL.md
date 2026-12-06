---
name: auto-merge
description: Merge explicitly authorized GitHub PRs with the requested method and a pinned head.
---

# auto-merge

1. Resolve the user's PR reference to a unique repository and PR number.
   Read its state, draft status, base, head and review decision. If already
   merged, report the existing merge commit. For work in this RoboPolly
   workflow, require passing `cross-review` for the current head. For other
   existing PRs, pin the observed head and run any separately requested
   review. No registry entry is needed on that route.
2. Use the explicitly requested method. Check repository settings and base
   branch rules, including linear history, for the allowed methods. With no
   explicit method, use a known user or repository preference if allowed.
   Otherwise prefer rebase for independent commits, squash for one objective
   across several commits, or another allowed method, including merge commits.
   A required queue uses `mergeQueue.configuration.mergeMethod`. Report an
   unverifiable queue method or an unavailable explicit method (including
   a queue mismatch) before making changes. If already queued on the pinned
   head with the right method, proceed to confirmation.
3. Respect GitHub's required approvals and checks. Report missing approvals,
   closed or draft PRs, conflicts and failed required checks as blockers. Use
   `wait-for-github` for pending required checks on the pinned head. On a
   changed head, restart at step 1 if cross-review applies. Otherwise report
   the change and stop. Recheck state, base branch, head and eligibility
   before each write.
4. Check the title and body against the pinned diff. Use `gh pr edit` only for
   stale or materially inaccurate fields, with `--body-file` for a body edit.
   Preserve accurate fields, issue links, closing keywords and required
   template sections. Stop if an edit fails. Base a custom squash message on
   the checked title and body.
5. Via `gh api graphql`, use `mergePullRequest` with the selected method
   (`MERGE`, `REBASE` or `SQUASH`) for a direct merge, or `enqueuePullRequest`
   for a required queue. Pass the PR node ID and `expectedHeadOid` either
   way. These mutations avoid the CLI's implicit auto-merge on queue branches.
   Never bypass protections or request branch deletion. On a changed head
   or pending checks, return to step 3 within the same deadline.
6. Confirm `MERGED` and read the merge commit with
   `gh pr view <number> --repo <owner/repo> --json state,mergeCommit`.
   If queued, use `wait-for-github` for the merge, reporting a head change,
   queue removal or deadline expiry with the current state. Report other
   blockers without claiming success.
