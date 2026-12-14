---
name: pkexec
description: Use pkexec instead of sudo for privileged commands. Use whenever a command needs root, a package install, a service restart, or when sudo fails with "no tty" or "a password is required".
---

# Use pkexec, not sudo

This machine has no terminal password prompt. `sudo` hangs or fails here.

- `pkexec <cmd>` — polkit asks for auth in a GUI dialog.
- Keep the environment when it matters: `pkexec env DISPLAY="$DISPLAY" XAUTHORITY="$XAUTHORITY" <cmd>`.
- No `-S`, no password piping, no `sudo -i`. `pkexec` cannot take a password from stdin.
- Batch calls: `pkexec sh -c 'cmd1 && cmd2'` instead of many prompts.
- If it fails with "not authorized" or no polkit agent, tell the user to run it themselves; do not retry with sudo.
- Never run `pkexec` in background jobs or with timeouts — the dialog needs the user.
