# Personal Assistant AI

A Claude Code plugin for personal-assistant tasks that fall outside client/agency work: onboarding a personal Google account, driving GUI-only apps with no API, and cancelling subscriptions inside mobile apps.

**Claude Code only.** These skills edit local shell dotfiles and drive local OAuth/desktop-automation flows that a sandboxed Cowork session cannot reach.

## Skills

- **`setup-personal-google-account`** — Detects whether an email is a personal webmail account or a Google Workspace account (via a domain check), always confirms the guess with you before proceeding, then sets up an isolated OAuth profile (its own config directory and shell wrapper function) so it coexists with any other Google accounts you've already configured. Does not set up Domain-Wide Delegation — that requires separate super-admin service-account work.
- **`computer-use-via-app-mirroring`** — Drives any GUI-only app (mobile or desktop) via screen mirroring: window-region screenshots, coordinate-math taps, and a scroll-wheel workaround for touch-scroll UIs that don't respond to drag gestures.
- **`cancel-a-subscription`** — Cancels a subscription inside a mobile app: finds the management screen, gets your confirmation before the irreversible step, handles multi-layer retention friction, and verifies the cancellation. Hands off to `computer-use-via-app-mirroring` for the underlying screen-driving mechanics.

## Install

```
claude plugin marketplace add buntysomroy/personal-assistant-plugin
claude plugin install personal-assistant
```

## License

MIT
