# Custom Remote & Control Options for 2026 Roku 43" Select Series 4K (`43R4E5`)

Notes from exploring how to give an elderly parent fixed, predictable channel numbers (e.g., "PBS = 52") on a **2026 Roku 43" Select Series 4K Smart TV** ([Amazon `B0FZF9BG95`](https://www.amazon.com/dp/B0FZF9BG95), model `43R4E5`, running **Roku OS**).

---

## 1. Writing & Sideloading a Roku App (and Why It Won't Solve Global Remapping)

Roku TVs run **Roku OS** (no Android APKs, no built-in WebView for arbitrary HTML/JS).

- **Enable Developer Mode (free):**
  1. Enroll in the free Roku Developer Program.
  2. On the Roku remote, press: **Home ×3, Up ×2, Right, Left, Right, Left, Right**.
  3. Note the TV's IP address, set a developer password, and open `http://<tv-ip>` in a browser (`rokudev` + your password) to upload `.zip` packages via the Development Application Installer.
- **Two app stacks:**
  - **BrightScript + SceneGraph XML** — standard Roku stack (`.brs` + `.xml`).
  - **RSG 2.0 SDK (public beta, Oct 2026)** — requires **Roku OS 16.0+**, Node.js 24+, and pnpm 11; uses the `rk` CLI (`rk device add`, `rk dev`) to build and sideload.
- **Platform limits:**
  - **Only 1 sideloaded app at a time** (uploading another replaces the existing one).
  - **No permanent private channels.** Beta apps support up to 20 testers via access code (max 10 beta apps per account), but **expire after 120 days**.
  - **No global key interception:** `onKeyEvent()` only runs when your app is in the foreground. A sideloaded app cannot intercept `0–9` or remote keys while Roku's Live TV guide is showing.
  - **No in-app ECP launcher:** Roku OS has blocked apps on the TV from calling local ECP (`:8060`) since OS 12 (returns `403`), so a custom foreground Roku app cannot launch Live TV or other channels via local HTTP.

**Docs:**
- [Activating Developer Mode](https://developer.roku.com/dev/docs/developer-setup)
- [Developing SceneGraph Applications](https://developer.roku.com/docs/developer-program/core-concepts/developing-scenegraph-applications.md)
- [Getting Started with the RSG 2.0 SDK](https://developer.roku.com/dev/docs/rsg-sdk-standing-docs-getting-started-first-app)
- [onKeyEvent() Reference](https://developer.roku.com/dev/docs/onkeyevent)
- [Roku Publishing & Beta App Guidelines](https://developer.roku.com/dev/docs/channel-publishing-guide.md)

---

## 2. Built-In Roku Live TV Guide Tweaks (Try First)

Roku hides channel numbers by default because the guide sorts *"As recommended by Roku"*.

- **Restore fixed channel numbers:** Open the Live TV Guide → highlight any channel logo on the left → press **Star (`*`)** → **Sort channel list** → **By channel number**.
- **Shrink & stabilize the list:** Press **Star (`*`)** → **Manage channels** → **Manage channel lineup** (hide unwanted channels) and **Favorite channels** (star just the ones she watches).
- **Limitation:** You cannot assign custom numbers (e.g., mapping PBS to `52`); Roku controls streaming channel numbers and broadcasters control OTA numbers (like `2.1`).

**Docs:**
- [Set Up a Favorites TV Channel List / Hide Channels (Roku Support)](https://support.roku.com/en-au/article/set-up-a-favorites-tv-channel-list)

---

## 3. Controlling the TV Over LAN via HTTP: External Control Protocol (ECP)

Every Roku TV exposes a local REST API at `http://<tv-ip>:8060` with no cloud or auth required on your LAN.

### Always available on LAN
- **Queries (`GET`):**
  - `/query/device-info` — model, power mode, capability flags (`supports-find-remote`, etc.)
  - `/query/apps` — installed apps and their numeric app IDs
  - `/query/active-app` — currently active foreground app
  - `/query/media-player` — playback state, position, buffering
- **Launch & tune (`POST`, empty body):**
  - `/launch/<appId>` — open any app immediately (supports `?contentId=...&mediaType=...` deep links where the app supports them)
  - `/launch/tvinput.dtv?ch=2.1&chan=2.1&lcn=2.1` — tune Live TV directly by virtual channel number (sending all three params works reliably on current Roku OS)
  - `/install/<appId>` — open an app's Streaming Store page
  - `/input?...` — pass custom key/value params to the active app

### Requires `Settings → System → Advanced system settings → Control by mobile apps → Network access = Enabled`
*(Defaults to **Limited** since Roku OS 14.1.)*

- **Keypresses (`POST /keypress/<KEY>`, plus `keydown/` and `keyup/`):**
  - Navigation & standard: `Home`, `Up`, `Down`, `Left`, `Right`, `Select`, `Back`, `Play`, `Rev`, `Fwd`, `InstantReplay`, `Info` (Star `*`), `Backspace`, `Search`, `Enter`, `FindRemote`
  - Characters & digits: `Lit_0`–`Lit_9` (and any `Lit_<char>` for text/keyboard entry)
  - Roku TV controls: `VolumeUp`, `VolumeDown`, `VolumeMute`, `PowerOff`, `PowerOn` *(requires Fast TV Start enabled to wake over HTTP)*, `ChannelUp`, `ChannelDown`, `InputTuner`, `InputHDMI1`–`InputHDMI4`, `InputAV1`
- **Live TV & audio queries (`GET`):**
  - `/query/tv-channels` — XML lineup of tuner channels (`<number>`, `<name>`, `<type>`, `<user-hidden>`)
  - `/query/tv-active-channel` — currently tuned channel, signal info, and program title
  - `/query/audio-device` *(Roku OS 16.1+)* — current volume (`0–100`) and mute boolean
  - `/query/icon/<appId>` — app icon image

### Requires BOTH "Control by mobile apps = Enabled" AND Developer Mode
- `POST /exit-app/<appId>` (or `/exit-app/<appId>/true` to force-terminate), plus developer diagnostics (`/query/app-state`, `/query/sgnodes`, `/query/chanperf`, etc.).

### Limits & Gotchas
- **Not supported:** No direct "set volume to N" command (step up/down/mute only, though OS 16.1's `/query/audio-device` lets you read volume and step to a target), no uninstall/remove app, no reboot endpoint, and no `search` endpoint (sunset in OS 12).
- **Works from any screen:** `launch/` switches immediately whether on Home, inside an app, or in Live TV; `keypress/` acts on the active UI. No hard rate limit—space chained keypresses ~150–300 ms apart.
- **Tuner vs. app channels:** `tvinput.dtv` and `/query/tv-channels` apply to the Live TV tuner lineup. Channels inside standalone streaming apps (e.g., the PBS app) are launched via `/launch/<appId>` instead.

**Docs:**
- [Roku External Control Protocol (ECP)](https://developer.roku.com/dev/docs/external-control-api)
- [Roku Deep Linking](https://developer.roku.com/dev/docs/implementing-deep-linking)

---

## 4. Phone-as-Remote (Current Leading Option)

Since she already handles her touchscreen phone comfortably, turning her phone into a custom simplified remote avoids buying or building extra hardware altogether.

- **Form factor & UX:** Either a lightweight native mobile app or a single-page web app / **PWA (Progressive Web App)** pinned to her phone's home screen for one-tap access.
- **Layout:** Giant numbered buttons (`0–9`) plus labeled one-tap favorite channel tiles (e.g., `52 — PBS`, `4 — CBS`), Volume Up/Down/Mute, and Power—nothing extra to confuse her.
- **How it talks to the TV:** Each button fires an HTTP `POST` to Roku ECP on port `8060` (`launch/tvinput.dtv?ch=...&chan=...&lcn=...` for Live TV channels, `launch/<appId>` for standalone apps, or `keypress/Lit_N`, `VolumeUp`, etc.). It can also poll `GET /query/tv-active-channel` to display what channel is currently playing.
- **Network requirement:** The phone must be on the **same home Wi-Fi/LAN** (or connected via VPN) as the Roku TV, with **Control by mobile apps → Network access = Enabled** on the TV.
- **Browser vs. native app caveat (CORS & mixed content):**
  - A browser page served over `https://` (such as GitHub Pages) cannot call `http://<tv-ip>:8060` directly due to mixed-content blocking, and Roku's `:8060` server does not send CORS headers (so a browser can do fire-and-forget `POST` with `mode: "no-cors"` from a local `http://` page, but cannot read XML responses like `/query/tv-active-channel`).
  - **Cleanest paths:** Either build a tiny **native mobile app** (no CORS or mixed-content restrictions, talks straight to `:8060` with no extra box needed) or serve the **PWA** from a small local HTTP proxy on her LAN (e.g., a Pi/always-on machine) that forwards both `POST` commands and `GET /query/tv-active-channel`.

---

## 5. Commercial Wi-Fi / Physical-Button Remotes (Direct Local HTTP, No Phone)

Pure Wi-Fi handhelds are rare because Wi-Fi drains AA/AAA batteries quickly and adds 1–3 s wake lag per press. Commercial options pair a low-power physical remote with a small wall-powered Wi-Fi hub:

- **SofaBaton X1S (~$180) & X2 (~$360)**
  - Physical TV remote (30–45 day rechargeable battery) + plugged-in Wi-Fi hub.
  - Supports **Virtual IP Devices** that map *any* physical button to a custom local `HTTP GET/POST` URL (e.g., Roku ECP on `:8060`) with zero cloud or phone, plus built-in Roku IP support.
  - Links: [SofaBaton X2 vs X1S Comparison](https://www.sofabaton.com/support_compare/) · [SofaBaton Local HTTP / HA Guide](https://www.sofabaton.com/best-universal-remote-for-home-assistant/)
- **Shelly BLU RC Button 4 (~$20) + Shelly BLU Gateway (~$20)**
  - 4-button Bluetooth remote (multi-year coin-cell battery) → plugged-in Wi-Fi gateway that triggers local HTTP webhooks on press. Good for a 4-favorite-channel remote, not a full number pad.
  - Links: [Shelly Actions & Webhooks KB](https://kb.shelly.cloud/knowledge-base/understanding-actions-webhooks-and-rpc-commands-fo) · [Shelly Webhooks Guide](https://shelly.guide/en/integrations/webhooks/)
- **Flic Buttons (~$30–35 ea) + Flic Hub LR (~$100)**
  - Multi-year BLE buttons talking to a plugged-in Wi-Fi hub that runs local JS (`http.makeRequest`) to POST directly to Roku ECP without a phone. Individual buttons rather than a TV wand.
- **myStrom WiFi Button (~$30–40)**
  - Direct Wi-Fi (no hub), local HTTP POST, open-source ESP8266 firmware—but single button and ~1–2 s Wi-Fi wake lag.
  - Link: [myStrom Button Open Source](https://github.com/myStrom/mystrom-button)

---

## 6. Recommended Physical-Button DIY Approach (~$25 Total)

If you decide you want a dedicated physical remote instead of her phone, pair a **~$12 big-button senior universal IR remote** (giant physical `0–9`, Volume, and Power buttons; 1+ year AAA battery life; zero charging) with a **Raspberry Pi Pico W or ESP32 (~$6–10) + $1 IR receiver (`TSOP38238`)** powered directly off the TV's USB port:

- The Pico W / ESP32 stays permanently connected to Wi-Fi (zero wake lag).
- It decodes IR button presses from the senior remote—buffering multi-digit numbers like `5` `2` (e.g., 800 ms timeout or Enter)—and immediately fires the matching Roku ECP `POST` to `http://<tv-ip>:8060/...` (either `launch/tvinput.dtv?ch=...&chan=...&lcn=...` or `launch/<appId>`).
- Volume, Mute, Power, and Channel Up/Down can either pass through via IR or be mapped to ECP keypresses.
- Zero phone in the middle, dead-simple physical remote in her hand, and 100% custom fixed channel numbering.

---

## 7. Open-Source ESP32 Handheld Remote: OMOTE

If you want to build a programmable handheld remote itself instead of an IR-to-HTTP bridge:

- **OMOTE** is an open-source, 3D-printed ESP32 universal remote with physical buttons, a 2.8" capacitive touchscreen, IR, Bluetooth, and Wi-Fi, running up to ~6 months on a 2000 mAh Li-Po (firmware built with PlatformIO).
- Links: [OMOTE-Community/OMOTE-Firmware (GitHub)](https://github.com/OMOTE-Community/OMOTE-Firmware) · [OMOTE on Hackaday.io](https://hackaday.io/project/191752-omote-diy-universal-remote)
