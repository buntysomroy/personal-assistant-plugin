---
name: cancel-a-subscription
description: Cancel (or check the status of) a recurring subscription that lives inside a mobile app with no direct billing-portal API. Use when the user asks to cancel a subscription, check whether one is still active, or stop a recurring charge that's managed through a phone app rather than a website — e.g. "cancel my iFood subscription", "is this still charging me", "cancel Uber One". Hands off to the companion computer-use-via-app-mirroring skill for the underlying screen-driving mechanics.
---

# Cancelling a Subscription via a Mobile App

**Category:** Task-specific procedure
**Applies when:** The user asks to cancel (or check the status of) a recurring subscription that lives inside a mobile app with no direct billing-portal API.

**If the app has no API/web billing portal accessible another way, this requires driving the phone's screen — see the companion `computer-use-via-app-mirroring` skill for the mechanics (window capture, tap coordinates, scroll workaround). This skill only covers the subscription-cancellation-specific path; don't duplicate the mirroring technique here.**

## Before touching anything

1. **Confirm which subscription actually needs canceling.** Bundled subscriptions are common (e.g. one plan silently includes a second brand's benefit — "Clube iFood" bundles Uber One). Don't assume the user's guess about which app/account holds it is exactly right; verify inside the app before acting.
2. **Navigate to the account/profile subscription-management screen** — typically `Profile/Perfil → [Plan name] → Gerenciar assinatura / Manage subscription`, often several screens deep and requiring a scroll past marketing/benefits content to reach the actual management section (usually near the bottom, under a "More info" / "Mais informações" heading).
3. **Read and report the actual state before acting**: plan name, price, next billing date, and what's bundled. Present this to the user and get explicit confirmation before tapping cancel — this is a real, hard-to-reverse financial action, not a reversible UI toggle.

## The cancellation flow itself

Expect **retention friction, often multiple layers**:
- A benefits-recap screen with a big "Keep it" button and a small, easy-to-miss "Cancel anyway" text link — the small link is the real path, the big button is not.
- A reason-selection form (radio buttons) that must be answered before a "Confirm cancellation" button becomes tappable.
- A SECOND retention popup after selecting a reason, again with a prominent "keep" button and small "continue canceling" link.
- Only after both retention layers does a final "Confirm cancellation" tap actually cancel.

**Don't be surprised by multiple retention layers — budget for 2-3 confirmation screens before the real one.** Each screen's real "proceed" action is consistently the smaller, less prominent, often red-text link — never the large colored button.

## After cancellation

- **Capture and report the confirmation message verbatim** (e.g. "Sua assinatura foi cancelada, mas volte quando quiser!").
- **Check whether an already-scheduled charge survives cancellation.** Some platforms show a next-charge date that was pre-authorized before the cancel and may still process (benefits continuing through that date rather than an immediate cutoff) — flag this ambiguity explicitly to the user rather than declaring "fully canceled, no further charges" without confirming which behavior applies. Recommend they check their statement around that date.
- **Check task-tracking systems for a stale open item** (calendar reminders, task lists, work-item trackers) referencing the now-canceled subscription, so the user can close it out — but don't assume one exists; personal subscriptions are often tracked outside any business systems (a personal Google Calendar/Tasks, not a work tracker).

---
*First documented: 2026-07-07, from canceling iFood's "Clube + Uber One" bundled subscription. See `computer-use-via-app-mirroring` for the underlying screen-driving technique.*
