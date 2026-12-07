---
name: lease-push
description: Execute one explicitly authorized, lease-protected branch update.
---

1. Before recording the lease, rewriting or delegating conflicts, resolve
   `git remote get-url --push --all <remote>` in the checkout. Require exactly
   one endpoint for the authorized repository and pin its literal URL or
   absolute path. Use that endpoint for the protection and ref checks and the
   push. Before checks and dispatch, stop if a remote name or URL rewrite
   (`insteadOf` or `pushInsteadOf`) would change the destination.
   Verify the exact authorized `refs/heads/` ref exists, is unprotected and is
   not the default. Record its tip only before rewrite or conflict work starts.
   Use the user's expected SHA or that endpoint/ref record. Ask for it if
   unknown. Never renew it.
2. Choose any available `agy`, `codex` or `claude_code` from the roster and
   substitute its harness ID below. If none is available, report the blocker.
   Pin the source SHA. Put `config.yaml` in a fresh workspace subdirectory.
   Call `sys_session_create` once with `config_path`, `title` and a first
   `message` with the pinned inputs. Save any `conversation_id`. Remove the
   config only after the call returns.

   ```yaml
   spec_version: 1
   name: lease_push
   executor:
     type: omnigent
     config:
       harness: <selected-harness>
   prompt: |
     Run only this command with the exact supplied values and shell-quote arguments:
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
   and history if unclear or missing. Report uncertainty without redispatching.
