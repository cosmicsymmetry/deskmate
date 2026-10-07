# Desk agent: Mac notifications on the panel -- Track G design

Brainstormed with the owner 2026-10-04..07. Branch `track-g/desk-agent`, worktree
`.worktrees/track-g`. Status: **design approved section by section; this written spec
awaits the owner's review.** One precondition is open: the notification source has not
been read on the owner's Mac (see "Precondition").

## What it is

A notification from an app on the owner's Mac appears full screen on the panel for a
configurable time, then the panel returns to the loop. A tap during that time opens, on
the Mac, what the owner set for that app: the app itself, or a link (for example Gmail
in the browser). The Mac and the panel talk over Bluetooth; the server never sees a
notification.

The roadmap's description of G ("a headless daemon that runs local actions: open a URL,
focus an app, run a macro") was narrowed by the owner to exactly this. A context-aware
grid of actions that follows the active window was raised and dropped.

## Owner decisions

| Question | Decision |
|---|---|
| Which notifications | Any app on the Mac, as macOS shows them -- not per-service integrations |
| Which apps reach the panel | Opt-in: only apps switched on in the menu bar app; none by default |
| How long it stays | Full screen until a configurable timeout, then back to the loop. Until-tapped stays the pomodoro alert's behaviour only |
| What it shows | App, sender and the start of the message |
| A second one arrives | The newest replaces the one showing and restarts the timer |
| Path from Mac to panel | Bluetooth, direct. **Changing firmware is authorized for this track** (owner, 2026-10-05) |
| Does the server know | No. Settings live in the menu bar app; the server never sees a notification |
| Who draws | The Mac renders a picture (macOS fonts: Cyrillic, emoji, real app icons); the panel shows it |
| Layout | Full screen, not a banner (chosen from mockups at the panel's real size) |
| Who it is for | The owner's own desk first; whether buyers get it is decided later |

## What does not change

The server, the web window, config schema v11 and protocol v2 between server and panel.
No server deploy is part of this track. A tap on a notification never reaches the server.

## Measured: what Bluetooth costs the firmware

Two throwaway builds of `70a0639` with ESP-IDF v5.5.5, one as-is and one with NimBLE and
a minimal bonded peripheral (one service, one characteristic, advertising, bonding store).
The baseline matched the recorded `v2.3.0-brightness` figures to the byte.

| | Today | With Bluetooth | Change |
|---|---:|---:|---:|
| Image, of a 4 MB OTA slot | 1,594,627 | 1,819,123 | +224,496 |
| DIRAM used (static) | 203,763 | 228,259 | +24,496 |
| DIRAM remaining (static) | 137,997 | 113,501 | |
| IRAM (16 KB fixed region) | 16,384 | 16,384 | 0 |

This corrects the tap-to-face spec's 2026-09-23 note that IRAM being full rules
Bluetooth out: the fixed region did not move; the controller's fast code landed in the
shared DIRAM. **Not measured** and owed on the board: heap the controller and host
allocate at boot, and the effect of radio coexistence on Wi-Fi (tap latency, picture
push time).

## Architecture

Three new pieces:

1. **The Deskboy menu bar app** -- macOS, Swift, menu bar only, starts at login.
2. **A Bluetooth link** -- one GATT service, one paired Mac per panel.
3. **A notification layer in the firmware** -- drawn above whatever the panel shows.

One notification:

1. It arrives on the Mac from a switched-on app.
2. The app renders it full screen (448x368), compresses it in the panel's RLE565 format,
   and sends it with an id and the timeout.
3. The panel shows it over the current card. A newer one replaces it and restarts the timer.
4. At timeout the panel shows what was underneath, unchanged.
5. A tap removes it and sends the id back. The Mac opens that app's configured target.

**Security, both ways.** The panel returns only an id the Mac issued; the Mac maps it to
its own settings, so nothing on the link can make the Mac run anything else (the stance
the tap-to-face spec fixed for Track G). Only the paired Mac may write to the panel.

## The menu bar app

- **Source.** Reads the macOS notification database
  (`~/Library/Group Containers/group.com.apple.usernoted/db2/db`), which needs Full Disk
  Access, watching it for changes so a new record is picked up within about a second.
  Parses app bundle id, title, subtitle, body, date. Fallback if the database proves
  unusable: banners read through the Accessibility API (misses anything never shown as a
  banner).
- **Settings**, in the menu: apps that have recently notified, each with a switch (off
  at first); per app, what a tap opens (default: the app; or a URL); one global timeout;
  pairing status.
- **Rendering.** The approved full-screen layout: app icon and name, sender, message cut
  on whole lines. The RLE565 encoder is tested byte for byte against the firmware's
  fixtures, as the Web Serial codec is.
- **Taps.** A short-lived map from id to the app's tap setting. Unknown or expired ids do
  nothing. Opening uses the bundle id or the URL.
- **Distribution.** Built and signed on the owner's Mac for now; a notarized download
  for buyers is a later decision.
- **Repository rule.** `CLAUDE.md` says there is no desktop app and that one, if wanted,
  is written from scratch. This is that app; the sentence is updated in the same change.
  It does not talk to the server.

## The Bluetooth link

Contract: `docs/protocol/ble-v1.md`, frozen once merged, with byte fixtures shared by the
firmware host tests and the Mac app's tests.

- **Hello** (both ways, on connect): versions; a mismatch is refused cleanly.
- **Show** (Mac to panel): id, timeout, picture in chunks.
- **Tapped** (panel to Mac): the id only.
- **Pairing.** "Pair panel" in the menu; the panel shows a six-digit passkey, the owner
  types it on the Mac. LE Secure Connections, bonded, stored on both sides, survives
  reboots. The panel then accepts no other central. Unpair from the Mac; a factory reset
  over the cable clears the bond on the panel.
- **Integrity.** A Show appears only when every chunk arrived and the checksum passes; a
  newer Show cancels a transfer in progress.
- **Bounds.** Every byte is untrusted: per-message size caps, the picture must decode to
  exactly 448x368, malformed input is refused without a reboot.

## The firmware

- **Layer order**, top first: OTA update screen; standalone clock when there is no host
  link; the notification; the server's interrupts (e.g. the pomodoro alert); the loop.
  A Show during an OTA is dropped. The server's state is never touched.
- **The timer runs on the panel**, so a Mac disconnect mid-display still clears on time.
- **Memory.** The picture decodes into PSRAM like a picture card's frame; NimBLE's
  buffers go to PSRAM where ESP-IDF allows it.
- **Repository rules.** Message parsing and chunk assembly in `core/`, plain C, host
  tested under `test` and `sanitize`. Bluetooth callbacks never touch LVGL; they post to
  the UI queue. The standalone clock survives Bluetooth failing to start.
- **Release.** One image, `v2.4.0-ble`, delivered by OTA. Verified on `dev-0005`: an OTA
  download *from* the new image; pairing; a notification shown and timed out; a tap
  opening the app; and Wi-Fi tap latency and picture push time measured before and after.

## Failure handling

| Situation | What the owner sees |
|---|---|
| Mac out of range or Bluetooth off | Menu bar: "Panel not connected". Notifications are skipped, not queued |
| Full Disk Access missing or revoked | One sentence in the menu, with a button to the System Settings pane |
| Panel refuses a Show | The reason in the menu; the panel keeps what it showed |
| macOS changes the database format | "Unsupported notification format" in the menu; the parser never guesses |

## Testing

- **Precondition first** (below).
- **Mac app:** the parser against captured, anonymized records kept in the repo; the
  encoder byte for byte against firmware fixtures; the id-to-target map.
- **Firmware host tests:** the BLE protocol and chunk assembly under `test` and
  `sanitize`, with mutation probes on every bounds check.
- **The board:** the checks under "Release". Nothing is called working until seen on
  `dev-0005`.

## Precondition

The notification database has not been read on the owner's Mac (macOS 26.6.2). On
2026-10-05 and 2026-10-07 the terminal was refused: "Operation not permitted" and
"authorization denied". It needs Full Disk Access for a few minutes to confirm the
database's location, schema and record format on this macOS. The plan starts with this
check; if the database is unusable, the source becomes the Accessibility fallback and
this spec is amended before any other work.

## Not in this track

- The context-aware action grid (dropped by the owner).
- Tap coordinates on the server wire (C2).
- Any server or web-window change.
