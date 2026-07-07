---
name: computer-use-via-app-mirroring
description: Drive a GUI-only app (mobile or desktop) that has no API, no MCP connector, and no accessible UI tree — via screen mirroring plus synthetic input (window-region screenshots, coordinate-math taps, a scroll-wheel workaround). Use when a task needs Claude to operate inside an app's UI and none of these exist — a REST/GraphQL API, an MCP connector, or a web equivalent drivable via claude-in-chrome — e.g. tapping through a phone app's settings, canceling a mobile-app-only subscription, or driving a native macOS app with no scripting dictionary.
---

# Computer Use via Local App Mirroring (Desktop Commander)

**Category:** Reusable technique / capability (not task-specific)
**Applies when:** A task requires operating a GUI-only app (mobile app, desktop app) that has no API, no MCP connector, and no accessible UI tree — the only path in is visually driving the screen, exactly like a human would.

## When to reach for this

Use this whenever a task needs Claude to *do something inside an app's UI* and none of these exist: a REST/GraphQL API, an MCP connector, a web equivalent drivable via `claude-in-chrome`. Concretely: canceling a mobile-app-only subscription, tapping through a phone app's settings, driving a native macOS app with no scripting dictionary.

Route through **Claude Code + Desktop Commander**, not claude.ai chat — chat has no path to local desktop apps at all.

## Core loop

1. **Confirm the target app is open and frontmost.**
   ```bash
   osascript -e 'tell application "System Events" to get name of every process' | grep -i "<app name>"
   osascript -e 'tell application "<App Name>" to activate'
   ```

2. **Get the app window's position + size (in points, not pixels).**
   ```bash
   osascript -e '
   tell application "<App Name>" to activate
   delay 0.5
   tell application "System Events"
       tell process "<App Name>"
           set frontmost to true
           set winPos to position of window 1
           set winSize to size of window 1
           return (winPos as string) & "|" & (winSize as string)
       end tell
   end tell'
   ```
   **Re-check this every time before a capture** — do not cache it. A window can move between captures.

3. **Screenshot ONLY the app's window region, never the full screen.**
   ```bash
   screencapture -x -R<x>,<y>,<w>,<h> /path/to/capture.png
   ```
   Re-activate the app immediately before every single capture:
   ```bash
   osascript -e 'tell application "<App Name>" to activate'
   sleep 0.5
   screencapture -x -R<x>,<y>,<w>,<h> /path/to/capture.png
   ```
   **Gotcha — silent wrong-window capture:** focus can slip to a *different* window (e.g. another chat/app window) between the `activate` call and the capture, especially right after a tap that triggers a network load or app transition. The capture succeeds with no error but grabs the wrong window's content — verify visually (below) before trusting any capture, and if the image content doesn't match the app you expect, re-activate + re-capture rather than proceeding.

4. **Read the screenshot back before acting on it** (Read tool) — never act on an unverified assumption of what's on screen.

5. **Coordinate math for taps.** A `screencapture -R` region on a Retina display returns a PNG at **2x the point dimensions** you passed in. To tap something you see at pixel `(px, py)` in that image:
   ```
   point_x = px / 2
   point_y = py / 2
   absolute_x = window_origin_x + point_x
   absolute_y = window_origin_y + point_y
   ```
   Then:
   ```bash
   cliclick c:<absolute_x>,<absolute_y>
   ```

6. **Scrolling — `cliclick` drag does NOT work for touch-scroll.** A `cliclick dd:… m:… du:…` drag sequence is read by mirrored touch UIs as a **tap at the down-position**, not a scroll gesture — it will misfire and open whatever is under that point (a promo card, a button) instead of scrolling. Confirmed by two separate misfires in the field.

   **Working fix: synthesize a real scroll-wheel event via CoreGraphics (`ctypes`, no extra packages needed):**
   ```python
   import ctypes, sys
   x, y, delta, count = sys.argv[1], sys.argv[2], int(sys.argv[3]), int(sys.argv[4])
   x, y = float(x), float(y)
   AS = ctypes.CDLL("/System/Library/Frameworks/ApplicationServices.framework/ApplicationServices")
   class CGPoint(ctypes.Structure):
       _fields_ = [("x", ctypes.c_double), ("y", ctypes.c_double)]
   AS.CGEventCreateScrollWheelEvent.restype = ctypes.c_void_p
   AS.CGEventCreateScrollWheelEvent.argtypes = [ctypes.c_void_p, ctypes.c_int, ctypes.c_uint32, ctypes.c_int32]
   AS.CGEventPost.argtypes = [ctypes.c_int, ctypes.c_void_p]
   AS.CGEventCreateMouseEvent.restype = ctypes.c_void_p
   AS.CGEventCreateMouseEvent.argtypes = [ctypes.c_void_p, ctypes.c_int, CGPoint, ctypes.c_int]
   kCGEventMouseMoved, kCGHIDEventTap, kCGScrollEventUnitLine = 5, 0, 1
   mv = AS.CGEventCreateMouseEvent(None, kCGEventMouseMoved, CGPoint(x, y), 0)
   AS.CGEventPost(kCGHIDEventTap, mv)
   for _ in range(count):
       ev = AS.CGEventCreateScrollWheelEvent(None, kCGScrollEventUnitLine, 1, delta)
       AS.CGEventPost(kCGHIDEventTap, ev)
   ```
   Run as `python3 scroll.py <x> <y> <delta> <count>` — negative `delta` scrolls down/content-up. Tune `count` (each burst of ~100 at delta -30 moves roughly one screenful); loop it in bursts, screenshotting between bursts to check progress rather than guessing the total needed.

7. **Point the mouse at a genuinely blank part of the screen before scrolling**, not over an icon/button — the scroll event still lands wherever the cursor is, and iOS UI elements can swallow it as a tap-adjacent gesture if you're unlucky. Prefer wide empty margins over card/icon rows.

## Known platform gotcha: iPhone Mirroring specific

- **Auto-disconnects the moment the physical iPhone is actively used**, showing an "iPhone in Use" panel with a "Connect" button. It reconnects only once the phone is locked/idle again — this is outside Claude's control; report it plainly and wait, don't repeatedly retry the same click.
- Has **no accessibility tree** exposed to `System Events` (`entire contents of window 1` returns just a single opaque `group`) — there is no shortcut around the pixel-coordinate approach above.

## Verification discipline

- Screenshot before AND after every tap that changes screen state — never chain multiple blind taps without checking in between.
- If a tap's result doesn't match expectation (wrong screen, unexpected modal), stop and re-orient rather than guessing the next coordinate from the wrong assumption.
- For any action with real-world consequence (a purchase, a cancellation, a send), pause and confirm with the user before the final irreversible tap — this technique gives you hands on the device, not license to act autonomously on stakes the user hasn't signed off on.

---
*First documented: 2026-07-07, discovered while canceling an iFood/Uber One subscription via iPhone Mirroring. See the companion `cancel-a-subscription` skill for how this technique was applied to that case.*
