---
title: How I Restore Claude Code Sessions with Multiple Profiles in Herdr
date: 2026-12-04
categories:
  - Software
tags:
  - Linux
  - Herdr
  - Claude Code
---

I use two Claude Code profiles on Linux. I launch my work account with `cwork` and my personal account with `chome`. Each alias sets `CLAUDE_CONFIG_DIR` so Claude uses a separate folder for that account.

Both aliases work inside Herdr. The problem shows up after a Herdr server restart. Herdr 0.9.5 normally reopens Claude with `claude --resume <session-id>`. The alias only sets the config directory for the original launch, so the plain resume command can look in `~/.claude` and miss the conversation.

I used a Claude Code `SessionStart` hook to give Herdr the profile path along with the session ID. This setup uses Herdr 0.9.5 and Python 3.9 or newer on Linux. The workaround came from [Herdr discussion #5669](https://github.com/herdrdev/herdr/discussions/5669).

## Step 1: Set Up the Two Claude Profiles

These are the aliases in my Bash configuration.

```bash
alias cwork='CLAUDE_CONFIG_DIR="$HOME/.claude-work" command claude'
alias chome='CLAUDE_CONFIG_DIR="$HOME/.claude-personal" command claude'
```

Herdr's built-in Claude integration was already installed in both profiles. If you're setting them up for the first time, open Claude and sign in to each profile, then run the integration installer for each config directory.

```bash
CLAUDE_CONFIG_DIR="$HOME/.claude-work" herdr integration install claude
CLAUDE_CONFIG_DIR="$HOME/.claude-personal" herdr integration install claude
```

## Step 2: Save the Hook Script

I saved the full script below as `~/.config/herdr/claude-profile-resume.py`. The same file works for both profiles. It reads the session ID from Claude's hook input and gets the config directory from the running process's environment.

The arguments after `--` in the script's `herdr pane report-agent-session` command become Herdr's `resume_argv`. For my work profile, the command is equivalent to `env CLAUDE_CONFIG_DIR="$HOME/.claude-work" claude --resume <session-id>`, with the actual absolute path and session ID filled in. The script skips subagent events and checks for headless `claude -p` runs so a one-off command doesn't take over the pane's saved conversation.

```python
"""Tell Herdr how to reopen a Claude session in the right profile.

Background
----------
Herdr can restore your panes after it restarts. For Claude it runs
"claude --resume <session id>". That only works for the default profile
(~/.claude). A session started with another profile, such as
CLAUDE_CONFIG_DIR=~/.claude-work, is stored in that profile's folder, so a
plain resume can't find it and prints "No conversation found".

What this script does
---------------------
Claude runs this script every time a session starts, resumes, is cleared or
compacted (a SessionStart hook). If the session uses a profile other than the
default one, the script tells Herdr the exact command that reopens it:

    env CLAUDE_CONFIG_DIR=<profile folder> claude --resume <session id>

Herdr saves that command and uses it on the next restore.

Any profile works, including new ones, as long as its settings.json has this
hook. Sessions in the default profile are left to Herdr's own Claude support.

Approach from https://github.com/herdrdev/herdr/discussions/5669
"""

import json
import os
from pathlib import Path
import subprocess
import sys
import time
from uuid import UUID

# Claude's default profile folder. Herdr already resumes these sessions.
DEFAULT_PROFILE = Path.home() / ".claude"

# How long to keep trying when Herdr hasn't noticed Claude in the pane yet.
RETRY_FOR_SECONDS = 5
RETRY_PAUSE_SECONDS = 0.25
HERDR_CALL_TIMEOUT_SECONDS = 2


def is_headless():
    """Is this a one-off "claude -p" run rather than an interactive session?

    A "claude -p" (print mode) run started inside a pane would otherwise
    replace the pane's real session with one that ends a moment later.

    The script climbs up from itself through the processes that started it
    until it reaches the nearest Claude process, then checks whether that
    Claude was started with -p or --print. It stops there, so a -p belonging
    to some unrelated program further up (such as "ssh -p 2222") is ignored.
    """
    pid = os.getppid()
    while pid > 1:
        process = Path("/proc") / str(pid)
        try:
            args = (process / "cmdline").read_bytes().split(b"\0")
            status = (process / "status").read_text()
        except OSError:
            return False
        # Claude shows up as "claude" or as a path ending in "/claude".
        if os.path.basename(args[0]) == b"claude" or any(
            arg.endswith(b"/claude") for arg in args[:2]
        ):
            return b"-p" in args or b"--print" in args
        parent = [line for line in status.splitlines() if line.startswith("PPid:")]
        if not parent:
            return False
        pid = int(parent[0].split()[1])
    return False


def main():
    # 1. Only act inside a Herdr pane, and only for a non-default profile.
    pane = os.environ.get("HERDR_PANE_ID")
    config = os.environ.get("CLAUDE_CONFIG_DIR")
    if os.environ.get("HERDR_ENV") != "1" or not pane or not config:
        return 0
    profile = Path(config).expanduser().resolve()
    if profile == DEFAULT_PROFILE.resolve() or not profile.is_dir():
        return 0

    # 2. Read the session details Claude hands to this hook.
    event = json.load(sys.stdin)
    # Skip events from sub-agents: the pane belongs to the main session.
    if event.get("hook_event_name") != "SessionStart" or event.get("agent_id"):
        return 0

    # 3. Make sure this really is a Claude session. Other tools that reuse
    #    Claude's hooks (Devin, for example) have different-looking IDs.
    session_id = event.get("session_id", "")
    try:
        if not isinstance(session_id, str) or str(UUID(session_id)) != session_id:
            return 0
    except ValueError:
        return 0
    #    Its conversation file must be <session id>.jsonl inside this profile.
    transcript = Path(event.get("transcript_path") or "")
    if transcript.name != f"{session_id}.jsonl" or not transcript.resolve().is_relative_to(profile / "projects"):
        return 0

    # 4. Leave one-off "claude -p" runs alone (see is_headless above).
    if is_headless():
        return 0

    # 5. Tell Herdr how to reopen this session. The sequence number is the
    #    current time, so if several reports arrive, Herdr keeps the newest.
    command = [
        os.environ.get("HERDR_BIN_PATH") or "herdr",
        "pane", "report-agent-session", pane,
        "--source", "custom:claude-profile",
        "--agent", "claude",
        "--seq", str(time.time_ns()),
        "--agent-session-id", session_id,
        "--agent-session-path", str(transcript),
        "--", "env", f"CLAUDE_CONFIG_DIR={profile}", "claude", "--resume", session_id,
    ]

    # 6. This hook runs in the background, sometimes before Herdr has noticed
    #    Claude in the pane. Herdr then answers "resume_not_accepted", so keep
    #    trying for a few seconds. A slow Herdr reply counts as another try.
    deadline = time.monotonic() + RETRY_FOR_SECONDS
    while True:
        try:
            result = subprocess.run(
                command, capture_output=True, text=True, timeout=HERDR_CALL_TIMEOUT_SECONDS
            )
            if result.returncode == 0:
                return 0
            error = (result.stderr or result.stdout).strip()
            worth_retrying = "resume_not_accepted" in error
        except subprocess.TimeoutExpired:
            error = "Herdr did not answer in time"
            worth_retrying = True
        if not worth_retrying or time.monotonic() >= deadline:
            print(f"Herdr Claude profile hook: {error}", file=sys.stderr)
            return 1
        time.sleep(RETRY_PAUSE_SECONDS)


if __name__ == "__main__":
    sys.exit(main())
```

## Step 3: Add the SessionStart Hook

I added the object below to the existing `hooks.SessionStart` array in both files.

- `~/.claude-work/settings.json`
- `~/.claude-personal/settings.json`

Keep Herdr's built-in hook in the array and append this as a second entry.

```json
{
  "matcher": "^(startup|resume|clear|compact|fork)$",
  "hooks": [
    {
      "type": "command",
      "command": "python3 \"$HOME/.config/herdr/claude-profile-resume.py\"",
      "async": true,
      "timeout": 10
    }
  ]
}
```

The entry belongs in Claude's settings. The script sends `resume_argv` to Herdr after Claude supplies the actual session ID. Running the hook in the background gives Herdr time to detect Claude in the pane while the hook retries if needed. [Claude Code hook reference](https://code.claude.com/docs/en/hooks#sessionstart)

## Step 4: Register Existing Conversations and Test Restore

I kept my existing Herdr panes. For a conversation that was already open, I could use `/exit` to return to the pane's shell, run `cwork --resume` or `chome --resume`, and select the same conversation. That gives the hook a chance to register it. Any new session launched with either alias runs the hook at startup.

To check restore, run `herdr --session claude-restore-test` from a terminal outside Herdr. Start one conversation under each profile and leave both panes open. From a second terminal outside Herdr, stop only the named test server, then open it again.

```bash
herdr --session claude-restore-test server stop
herdr --session claude-restore-test
```

Check that each pane reopened its original conversation under the right account. A client detach and reattach keeps the existing Claude processes running, so the server restart is what exercises the saved resume commands.
