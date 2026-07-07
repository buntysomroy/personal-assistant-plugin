---
name: setup-personal-google-account
description: Onboard a new personal or Workspace Google account for CLI access via an isolated OAuth profile (Claude Code only). Use when the user wants to set up a new Google account for gws-style CLI use, connect a personal Gmail, or add another Google Workspace account alongside existing ones — e.g. "set up my personal Gmail", "add bsomroy@gmail.com", "onboard a new Google account", "I need CLI access to this Google account". Does NOT set up Domain-Wide Delegation (DWD) — that requires separate super-admin service-account work, out of scope here.
---

# Setup Personal Google Account

**Claude Code only.** This skill edits local shell dotfiles (`~/.zshrc` or `~/.bash_profile`) and runs local OAuth setup commands. If you cannot run Bash and edit local dotfiles in this environment (e.g. a sandboxed Cowork session), stop here and tell the user: "This skill requires Claude Code — it edits local shell config and runs local OAuth commands that aren't reachable from this environment."

## What this does

Sets up an isolated `gws`-CLI OAuth profile for a Google account (personal webmail or a Workspace account you don't administer via Domain-Wide Delegation), following the proven pattern already used for `gws-zm` and `gws-personal`: its own token-cache config directory, and a shell wrapper function that clears any inherited `GOOGLE_WORKSPACE_CLI_TOKEN` so no other profile's token can silently override it.

**Does not touch `gws`, `gws-zm`, or `gws-personal`.** Those existing wrappers stay exactly as they are — this skill only ever *appends* a new wrapper for a new account.

**Does not set up Domain-Wide Delegation.** If the target is a Workspace account you administer and actually need DWD (service-account-based, no per-user OAuth consent), tell the user that's a separate, manual super-admin flow and out of scope for this skill.

## Step 1 — Get the target email and a short label

Ask the user for:
1. The target email address.
2. A short label for it (lowercase, `[a-z0-9-]` only) — used as `~/.config/gws-<label>/` and the `gws-<label>` shell function name. Suggest a default: the email's local-part, sanitized (e.g. `newuser@gmail.com` → `newuser`).

**Check for a label collision first.** If `~/.config/gws-<label>/` already exists, tell the user and ask for a different label — never silently overwrite an existing profile's config directory.

## Step 2 — Domain check

Classify the email's domain against this known-consumer-webmail list:

```
gmail.com, googlemail.com, outlook.com, hotmail.com, live.com, msn.com,
yahoo.com, icloud.com, me.com, aol.com, protonmail.com, proton.me,
gmx.com, mail.com, zoho.com
```

- Domain matches the list → guess = **personal**.
- Domain does not match → guess = **likely Workspace** (a domain not on this list is usually a company/organization domain, but could also be a personal custom domain — that's exactly why Step 3 exists).

This is a heuristic, not a determination. It only produces a guess to confirm.

## Step 3 — Always confirm before proceeding

**Never proceed on the heuristic alone.** Using the platform's blocking question tool, present the guess to the user and ask them to confirm or correct it:

> "This looks like a **[personal / Workspace]** account based on the domain. Is that right, or is this actually the other kind?"

Why this matters: a custom domain that isn't on the webmail list might still be a personal account (e.g. a personal domain that isn't `gmail.com`) rather than a Workspace account the user actually administers. Domain-Wide Delegation requires being the Workspace super-admin — a wrong guess here should never silently steer toward a DWD-style flow. If the user overrides the guess, use their answer, not the heuristic's.

## Step 4 — Set up the isolated OAuth profile

Both the personal and Workspace (non-DWD) paths use the identical mechanism — OAuth against that specific account, isolated from every other configured profile:

1. Create `~/.config/gws-<label>/`.
2. Detect the user's shell (`$SHELL`) and append a new wrapper function to the appropriate rc file (`~/.zshrc` for zsh, `~/.bash_profile` for bash) — **append only, never edit or reorder existing content**:

   ```bash
   # gws-<label>: gws CLI against <email>, OAuth login stored in its own
   # config dir — coexists with any other gws-* profile, zero collision.
   gws-<label>() {
     GOOGLE_WORKSPACE_CLI_TOKEN= GOOGLE_WORKSPACE_CLI_CONFIG_DIR="$HOME/.config/gws-<label>" command gws "$@"
   }
   ```

   This mirrors the existing `gws-zm` / `gws-personal` wrappers exactly: `GOOGLE_WORKSPACE_CLI_TOKEN` is cleared so no inherited token from another profile can override the config-dir-scoped credentials (`TOKEN` is highest-priority in `gws`'s resolution order), and `GOOGLE_WORKSPACE_CLI_CONFIG_DIR` points at the new profile's isolated directory.

3. Instruct the user:
   - Open a **new** terminal (so the just-appended function is loaded).
   - Run: `gws-<label> auth setup --login`
   - Complete the browser consent screen **as `<email>`**.
   - If the consent screen 404s or rejects the account, the underlying OAuth client may need `<email>` added as a test user (or the app published) in the Google Cloud Console — tell the user this is a possible next step, not something this skill can fix directly.
4. Verify: `gws-<label> auth status` should report an authenticated session.

## Step 5 — Confirm no collateral edits

Before finishing, confirm the shell rc file's existing `gws` / `gws-zm` / `gws-personal` blocks (and any other pre-existing content) are unchanged — the only diff should be the newly appended `gws-<label>` block at the end.
