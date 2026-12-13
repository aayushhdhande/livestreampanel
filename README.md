# NEON — Ultimate Streamer Live Dashboard

A responsive, single-screen command centre built for dual-platform streamers to monitor **YouTube Live** and **Twitch Live** streams, transparent live chats, and an IST-synchronized centerpiece clock.

## Features

- **IST Master Clock (Interactive Toggle)**
  - Synchronized to Indian Standard Time (`Asia/Kolkata`, UTC+5:30).
  - Click anywhere on the clock (or press `C`) to hide both stream and chat columns for a pure Clock-Only view; click again to restore your exact previous layout.
  - Automatically repositions to the opposite side when only one stream is active.

- **Vertically Stacked Dual & Single Stream Layouts**
  - **Desktop Dual Mode:** YouTube (Video top, Chat below) on the left, Clock in the center, Twitch (Video top, Chat below) on the right.
  - **Automatic Single-Stream Mode:** Expands the active platform column and shifts the clock opposite when only one stream is configured or enabled.
  - **Compact Side Controls:** Shrink the YouTube side, Twitch side, or both via panel header icons or **Settings → Streams** with an adjustable compact scale slider (52%–90%).
  - **Adjustable Stream-to-Chat Ratio:** Customize the vertical split between video players and live chats.

- **Official Embeds & Transparent Glassmorphism Chats**
  - Uses official YouTube and Twitch iframe embeds with zero simulated streams or fake chat messages.
  - Adjustable chat opacity, glassmorphism blur, optional dark-chat lighten blend mode, font scaling, column width balance, and panel density.
  - One-click **Popout** buttons on both chat panels for quick access if a hosting environment restricts embedded chat.

- **Dedicated Mobile Experience**
  - Vertical Video-first, Chat-below stacking optimized for touchscreens.
  - **Mobile Chat-Only Mode:** Hide video players to monitor both chats simultaneously, YouTube chat only, Twitch chat only, or hide both while keeping the clock accessible.
  - Includes a desktop **Preview Mobile Layout** toggle in Settings for testing.

- **Backgrounds & Custom Live Backgrounds**
  - Built-in presets: **Pure OLED Black** (`#000000`), **Deep OLED Black**, **GTA VI Miami**, **Dark Gradient**, **Cyberpunk Neon**, **Minimal Abstract**, and **Midnight Blue**.
  - **Live Background Support:** Upload local videos (MP4/WebM with play/pause/mute/restart), animated GIFs, custom images, or embed a looping YouTube video behind the dashboard with brightness overlay and blur controls.

- **Persistent Settings**
  - All layout, stream, chat, background, and mobile preferences automatically save to browser `localStorage`.

## Quick Start

### Run Locally
Because official Twitch embeds and YouTube Live Chat require a valid `parent` / `embed_domain` hostname (and HTTPS for production), serve `streamer_live_dashboard.html` over a local server rather than opening it via `file://`:

```bash
# Using Python 3
python3 -m http.server 8080
