# Now Playing / Cloudzz interactive Spotify UI  (Fabric, Minecraft 1.21.11)

A translucent Spotify player for Minecraft: album art, title, artist, progress, previous / play-pause / next,
an expandable dropdown with your REAL Spotify queue and song search, and a settings popup.

## Keys (all rebindable under Options > Controls > "Now Playing")
- K  connect Spotify (opens your browser once)
- J  open the settings popup + mouse mode. Press J again to close everything.
- H  mouse mode only (no popup): frees the cursor so you can click the player. Press H again to close.

The card is only clickable in mouse mode (Minecraft needs a free cursor for that). On stream it is just the clean card.

## In mouse mode
- Drag the card anywhere (stays inside the screen). Needs "Edit mode" on and "Lock position" off.
- Drag the corner handle (bottom-right) to resize; proportions are kept.
- Click prev / play-pause / next. They call Spotify for real.
- Click the arrow (bottom-right of the card) to open or close the dropdown:
  - Queue tab: your upcoming songs. Click one to play it.
  - Search tab: type a song and press Enter (or pause typing). Click a result to play it.
  - Shuffle and Repeat buttons are in the dropdown header.
- Mouse wheel scrolls long lists.
- The little sliders icon at the top-right of the card opens/closes the settings popup.

## Settings popup
Hide/Show HUD, accent color (5 presets + rainbow slider), transparency, UI size, edit mode, lock position,
reset position, reset size. Everything saves automatically to config/nowplaying_ui.json.
Accent color only affects buttons, progress bar and highlights - the background stays dark and translucent.

## Spotify requirements and limits (please read)
- Playback control, queue and play-from-search need **Spotify Premium** and an **active device**
  (open Spotify on your PC/phone and start any song once).
- Since Feb 2026, Spotify apps in development mode need the app OWNER to have Premium, allow at most 5 users,
  and search returns at most 10 results. The mod shows these messages in-game instead of failing silently.
- This version asks for one extra permission (modify playback). **Press K once to reconnect.**
- Clicking a queue/search song starts that song directly (Spotify has no "jump to queue item" call),
  so Spotify may reorder what comes after it.

## Setup (unchanged)
1. developer.spotify.com/dashboard -> your app -> Redirect URI exactly: http://127.0.0.1:8888/callback
2. Client ID goes in .minecraft/config/nowplaying.json  {"clientId": "..."}

## Build the JAR
Option A - GitHub (nothing to install):
1. Upload everything in this folder (including the hidden .github folder) to a GitHub repo.
2. Actions tab -> "Build mod" run -> download artifact "nowplaying-jar" -> use nowplaying-1.0.0.jar (not -sources).
   The run also makes "gradle-wrapper-files" (gradlew, gradlew.bat, gradle/wrapper) for local builds.
Option B - locally (Java 21, Gradle 9.2+):
   gradle wrapper --gradle-version 9.2.1
   ./gradlew build      (Windows: gradlew.bat build)    -> build/libs/

## Install
Put nowplaying-1.0.0.jar in .minecraft/mods with Fabric API 0.141.3+1.21.11 and Fabric Loader 0.18.4+.
Delete the old Now Playing jar first.
