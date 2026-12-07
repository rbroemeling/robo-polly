# RoboPolly maintenance

Maintain `robo-polly/` as a minimal floating diff on top of the pristine Polly bundle shipped in the latest Omnigent wheel published on PyPI. `polly-upstream.lock` records the pinned Omnigent release and its pristine Polly Git tree.

- Run `./polly-upstream check` to review upstream changes since the pin. To track a new release, run `./polly-upstream update` from a clean worktree. It applies the upstream changes and advances the pin in the same commit. Review that commit and drop local changes when upstream provides equivalent behavior.
- Keep RoboPolly-specific changes small and focused. Reuse upstream behavior wherever it meets the requirement, and preserve upstream file layout, naming, and formatting wherever possible.
- Before opening or updating a PR that changes `robo-polly/`, commit the bundle changes and run `./polly-upstream diff`. It compares the committed bundle with the pinned pristine tree. Verify that each remaining difference is needed for RoboPolly.

## Pull request descriptions

Include a Markdown table comparing the committed `robo-polly/` bundle with pristine Polly in every PR description, including docs-only PRs. Use the `Bundle vs. pristine Polly`, `Files`, `Insertions`, `Deletions`, and `Changed lines` columns. Changed lines is the sum of insertions and deletions.

List the PR base commit, the previous PR head if one was already reported, and the current PR head. Include the commit SHA in each row and refresh the table when the PR head changes. For each row, compare the commit’s `robo-polly/` tree against the pristine tree recorded in its `polly-upstream.lock` using `git diff --shortstat <pristine-tree> <commit>:robo-polly`. Identify the pinned Polly release in the heading when shared or in each row when the pin changes.
