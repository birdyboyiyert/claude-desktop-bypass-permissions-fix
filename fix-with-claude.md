# Fix it automatically with Claude

If you hit the same bug (Bypass Permissions silently downgrading to Accept
Edits on Linux), you can paste the prompt below into **Claude Code** and let it
walk through the fix on your machine.

> ⚠️ **Read this first.** This fix enables *Bypass Permissions*, which lets the
> app run commands **without asking you each time**. Only do this if you trust
> your build. The prompt deliberately asks Claude to **verify your install is
> the legit `claude-desktop-debian` repackage first** before changing anything.
> Your call — understand the trade before you run it.

---

## Copy-paste prompt

```text
I'm on Linux running the claude-desktop-debian repackage of Claude Desktop, and
"Bypass Permissions" mode won't stick — every session downgrades to Accept Edits
with: "Bypass Permissions mode isn't enabled. The session started in Accept
Edits."

Please use this writeup as your reference:
https://raw.githubusercontent.com/birdyboyiyert/claude-desktop-bypass-permissions-fix/main/README.md

Do the following, and explain each step as you go:

1. SAFETY FIRST — before changing anything, verify my install is the legit
   build, not a tampered fork:
   - `dpkg -l | grep claude-desktop` (confirm version like 1.9255.2-2.0.x)
   - `dpkg -V claude-desktop` (confirm no files were modified post-install)
   - skim /usr/lib/claude-desktop/launcher-common.sh and the deb's postinst for
     anything sketchy (curl/wget/eval/exfiltration). Stop and warn me if you
     find anything off.

2. Confirm the bug by checking ~/.config/Claude/logs/main.log for:
   "bypassPermissionsModeEnabled pref is off"

3. Apply the fix: in ~/.config/Claude/claude_desktop_config.json, inside the
   "preferences" object, add:  "bypassPermissionsModeEnabled": true
   (Leave the existing bypassPermissionsOptInByAccount / GateByAccount entries
   alone — they should already be true for my account.)

4. Remind me to FULLY QUIT Claude Desktop (not just close the window — it can
   rewrite that file on exit) and relaunch.

5. Remind me, honestly, what I just turned on: the app will now run commands
   without prompting me each time.

Never print or share my auth token or account UUID.
```

---

Writeup + full root-cause analysis: the [README](./README.md).
Found this helpful? A ⭐ is appreciated but never required. Be nice out there. 🙂
