---
name: lease-push
description: Execute one explicitly authorized, lease-protected branch update.
---

1. Verify the target is an existing, unprotected, non-default branch. Pin the
   checkout, remote, source commit SHA and full `refs/heads/` target. Use the
   expected SHA supplied by the user or the recorded SHA for that remote and
   ref on which the rewrite was based, captured before rewriting or delegating
   conflict work. If neither is trustworthy, ask for the expected SHA. Never
   fetch or read the current tip to synthesize or renew a lease after work began.
2. Require `configured_harnesses["codex-native"] == true` via
   `sys_session_get_info` even on a force-push-only turn. Reuse any current
   preflight. If the map is absent, use `command -v codex`. Report any
   unavailable harness or launch error.
3. Write `config.yaml` in a fresh temporary directory inside the workspace.
   Launch it with `sys_session_create(config_path=..., message=...)` and pass
   the exact checkout, remote, source SHA, target ref and expected SHA. Remove
   the temporary config after dispatch and collect the result via the inbox.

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

   Named bundle workers inherit the root's blast-radius policy in Omnigent
   0.24.0. The separately bound worker lacks that stock guardrail. Its limits
   are prompt-only except for Git's lease. On rejection or launch failure, stop
   and report. Do not refresh or redispatch under the same authorization.
