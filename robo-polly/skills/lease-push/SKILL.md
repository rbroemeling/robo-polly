---
name: lease-push
description: Execute one explicitly authorized, lease-protected branch update.
---

1. Pin the checkout, remote, source SHA and exact authorized `refs/heads/` ref.
   Verify the branch exists, is unprotected and is not the default. Use the
   user's expected SHA or the recorded remote/ref SHA the rewrite was based
   on, captured before rewriting or delegating conflicts. Ask for the SHA if
   neither is trustworthy. Never use a fresh tip to fill or renew the lease.
2. Require `codex-native: true` in the `sys_session_get_info` readiness map.
   Reuse preflight, or use `command -v codex` only when the map is absent.
3. Put `config.yaml` in a fresh workspace subdirectory. Call `sys_session_create`
   once with `config_path`, `title` and a first `message` with the pinned inputs.
   Save any `conversation_id`. Remove the config only after the call returns.

   ```yaml
   spec_version: 1
   name: lease_push
   executor:
     type: omnigent
     config:
       harness: codex-native
   prompt: |
     Run only this command with the exact supplied values and shell-quote arguments:
     git -C <checkout> push --no-follow-tags --recurse-submodules=no --force-with-lease=<target>:<expected-sha> -- <remote> <source-sha>:<target>
     Report its result. Stop on rejection without retrying or refreshing the lease.
   os_env:
     type: caller_process
     cwd: .
     sandbox:
       type: none
   ```

   This separate bundle lacks the stock guardrail inherited by named workers.
   Git enforces the lease. Scope is prompt-only. Server and root-session policies apply.

4. Before yielding, set one 120-second `sys_timer_set` tagged with the pending
   child ID. Read `sys_read_inbox` on wake and cancel on a confirmed result.
   On expiry or missing output, check `sys_session_get_info(session_id=...)` and
   `sys_session_get_history(conversation_id=...)` once for that child. Report
   blockers or uncertainty. Never resend or replace under the same authorization.
