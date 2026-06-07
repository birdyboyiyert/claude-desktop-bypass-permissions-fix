# Claude Desktop (Linux) — "Bypass Permissions" silently downgrades to Accept Edits

A debugging write-up: how I diagnosed and fixed a bug in the community
[`claude-desktop-debian`](https://github.com/aaddrick/claude-desktop-debian)
repackage of Claude Desktop, where **Bypass Permissions mode could never be
enabled** from the in-app toggle on Linux.

> TL;DR — the per-account *opt-in* and *gate* flags get written, but the
> **master switch** `bypassPermissionsModeEnabled` never gets set, so every
> session is downgraded to Accept Edits at launch.

> 🤖 **Want Claude to just fix it for you?** Paste the prompt in
> [`fix-with-claude.md`](./fix-with-claude.md) into Claude Code — it verifies
> your build is safe first, then applies the fix.

---

## Symptom

Starting a session shows:

```
Bypass Permissions mode isn't enabled. The session started in Accept Edits —
enable Bypass Permissions in Settings to use it.
```

…even though the in-app Settings toggle appears to have been turned on.

## "Is this app even safe?" — I checked first

Before disabling my own permission prompts on a **non-official** build, I
audited the install. Worth doing on any community repackage:

| Check | How | Result |
|---|---|---|
| What is it? | `dpkg -l \| grep claude` | `claude-desktop 1.9255.2-2.0.16` — Anthropic's real app version, repackaged by `claude-desktop-debian` |
| Launcher/wrapper scripts | read `launcher-common.sh`, `doctor.sh`, `/usr/bin/claude-desktop` | Clean — only display/keyring/launch plumbing. No `curl`/`wget`/`eval`/`/dev/tcp` |
| Root install script | read `postinst` | Clean — only sets setuid on `chrome-sandbox` |
| App code network endpoints | `strings app.asar \| grep -oE 'https?://...'` | Only Anthropic/Google/Slack/Sentry/Bedrock + bundled-library doc URLs. No pastebins, raw IPs, or webhook C2 |
| File integrity | `dpkg -V claude-desktop` | All files match package checksums — nothing tampered post-install |

**Verdict:** trustworthy repackage of the genuine app, not a trojaned fork.

> ⚠️ One inherent caveat (true of the official app too): the config stores a
> live auth token. **Never** post your real `config.json` /
> `claude_desktop_config.json` anywhere.

## Root cause

The desktop log told the whole story:

```
[CCD] Downgrading session <id> bypassPermissions → acceptEdits at start
      — bypassPermissionsModeEnabled pref is off
```

and earlier:

```
Cannot set permission mode to bypassPermissions because the session was not
launched with --dangerously-skip-permissions
```

Inspecting `~/.config/Claude/claude_desktop_config.json`, the per-account
flags were present:

```jsonc
{
  "preferences": {
    "bypassPermissionsOptInByAccount": { "<account-uuid>": true },
    "bypassPermissionsGateByAccount":  { "<account-uuid>": true }
    // ❌ but the master switch was MISSING:
    // "bypassPermissionsModeEnabled": true
  }
}
```

The app reads `bypassPermissionsModeEnabled` at session start; with it absent
(treated as `false`), it downgrades the session — regardless of the opt-in/gate
flags the toggle had written.

## The fix

Add the master switch to `~/.config/Claude/claude_desktop_config.json` inside
`preferences`:

```jsonc
{
  "preferences": {
    "bypassPermissionsModeEnabled": true,
    "bypassPermissionsOptInByAccount": { "<account-uuid>": true },
    "bypassPermissionsGateByAccount":  { "<account-uuid>": true }
  }
}
```

Then **fully quit** Claude Desktop (not just close the window — the app can
rewrite this file on exit) and relaunch. Sessions now start in Bypass
Permissions.

### Optional CLI-side backup

`~/.claude/settings.json` (or `settings.local.json`) also supports:

```jsonc
{ "permissions": { "defaultMode": "bypassPermissions" } }
```

## Safety note

Bypass Permissions means the app runs tools/commands **without asking each
time**. That's a real convenience/safety trade — only enable it if you trust
the build (see the audit above) and understand a malicious prompt or file could
then run unchallenged.

---

*Environment: Linux, `claude-desktop` 1.9255.2-2.0.16 (`claude-desktop-debian`).
Account UUIDs and tokens redacted throughout.*
