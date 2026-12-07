---
name: lease-push
description: Execute one explicitly authorized, lease-protected branch update.
---

1. Before recording the lease, rewriting or delegating conflicts, resolve
   `git remote get-url --push --all <remote>` in the checkout. Require exactly
   one endpoint for the authorized repository and pin its literal URL or
   absolute path. Use that endpoint for the protection and ref checks and the
   push. Stop if a remote name or URL rewrite (`insteadOf` or `pushInsteadOf`)
   would change the destination.
   Verify the exact authorized `refs/heads/` ref exists, is unprotected and is
   not the default. Record its tip only before rewrite or conflict work starts.
   Use the user's expected SHA or that endpoint/ref record. Require a full,
   nonzero object ID. Ask for it if unknown. Never renew it.
2. Choose any ready roster worker and copy its `executor` block from
   `agents/<worker>/config.yaml` in this agent's bundle (use `sys_agent_download`
   if needed). Report a blocker if none is ready or the block is unavailable.
   After any rewrite, pin the source SHA. Write `config.yaml` in a fresh
   workspace subdirectory.
   Call `sys_session_create` once with `config_path`, `title` and a first
   `message` containing the pinned inputs, remote name and step 1 checks.
   Save any `conversation_id`. Remove the config after the call returns.

   ```yaml
   spec_version: 1
   name: lease_push
   executor:
     # Copy the selected worker's executor mapping here.
   prompt: |
     Run only the supplied read-only checks and the push below. Repeat the
     endpoint, URL rewrite and branch eligibility checks in the supplied
     checkout immediately before pushing. Stop on a mismatch. Shell-quote
     the pinned values:
     git -C <checkout> push --no-follow-tags --recurse-submodules=no --force-with-lease=<target>:<expected-sha> -- <endpoint> <source-sha>:<target>
     Report its result. Stop on rejection without retrying or refreshing the lease.
   os_env:
     type: caller_process
     cwd: .
     sandbox:
       type: none
   ```

   This separate bundle lacks the stock guardrail inherited by named workers.
   Git enforces the lease. Scope is prompt-only. Configured server defaults or
   inherited root-session policies can still deny the push.

3. Collect the tracked result via `sys_read_inbox`. Use read-only child status
   and history if unclear or missing. Report the outcome or blocker. Never
   resend or replace the lease attempt.
