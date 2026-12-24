# Frameo 102K Child Lockdown Guide

**Goal:** Prevent a curious, non-technical child from poking into Settings and breaking the frame. Frameo has **no built-in parental PIN or settings lock** in any current firmware — the lock has to be imposed from outside the app.

Two approaches, easiest first.

---

## Option 1: Disable Frameo, run a dumb launcher (recommended)

The Frameo app is just an Android app. Kill it, replace the home screen with something that only shows photos. No settings menu exists anymore because the app that owns it is gone.

### Prerequisites

- USB-A to USB-C **data** cable (not charge-only)
- A computer with ADB installed (`adb` on PATH)
- The frame's Rockchip RK3326 / Android 11 build with the official ADB toggle enabled:
  - On the frame: **Settings → About → Beta program → ADB access** (toggle on)
  - Or if that menu path differs on your unit, search settings for "ADB"

### Steps

1. Plug the cable into the frame's USB-C port and the computer.
2. On the frame, accept the USB debugging authorization prompt if it appears (tap Allow).
3. Verify the device:

```bash
adb devices
# should list something like: 0123456789ABCDEF    device
```

4. Disable the Frameo app (it stays installed, just inert):

```bash
adb shell pm disable-user --user 0 com.frameo.app
```

If the package name differs on your build, find it first:

```bash
adb shell pm list packages | grep -i frameo
```

5. Install a minimal launcher. Two good options:

   - **Fully Kiosk Browser** (Play Store, free) — set as device owner or just default home app; point it at a local folder of photos or a single HTML page. It can be locked down so back/home buttons do nothing.
   - **KISS Launcher** (Play Store, free, open source) — boring, fast, no settings rabbit hole. Set as default home.

6. Set the new launcher as the default home app when Android prompts, or force it:

```bash
adb shell cmd package set-home-activity com.package.name/.MainActivity
```

7. **Critical:** disable the Adups FOTA updater or a pushed firmware update will silently restore Frameo:

```bash
adb shell pm disable-user --user 0 com.adups.fota
```

Find the exact FOTA package if that name misses:

```bash
adb shell pm list packages | grep -i fota
```

### Undo (restore normal Frameo)

```bash
adb shell pm enable com.frameo.app
adb shell pm enable com.adups.fota
adb shell am start -n com.frameo.app/.MainActivity
```

---

## Option 2: Full kiosk mode (heavier, more polished)

The community project [wesbos/photo-frame-dashboard](https://github.com/wesbos/photo-frame-dashboard) (70+ documented Frameo conversions) replaces the entire UI with a custom fullscreen kiosk app that:

- Shows only the slideshow / dashboard you design
- Swallows all touch input except whitelisted gestures
- Has no path to Settings, Wi-Fi, or power menus
- Can be built with a PIN-gated admin overlay if you ever need in

This is the right call if you want the frame to feel like an appliance — but it's a real project, not a five-minute ADB session. Option 1 gets you 90% of the protection with zero code.

---

## Why this is necessary

- Frameo's Quick Menu (single tap) exposes Settings, Power, Add Friend, brightness, sleep schedule, Wi-Fi, and a **Reset frame** button that wipes everything.
- The manual itself says "This product is not a toy. Keep out of reach of children" — they know.
- SELinux is permissive on these units and several variants ship with ADB on port 5555, no key auth. The lockdown is cosmetic; impose your own.
- There is no OAuth/PIN gate on the frame's local GUI. Friend codes control *who can send photos*, not who can touch the screen.

---

## Notes specific to the 102K

- **Rockchip RK3326 variant:** Android 11, ADB toggle in Beta menu, `su` not present by default. Option 1 works as written.
- **Allwinner A33 variant:** pre-rooted with test-keys and working `su`. You can go further (custom ROM, real kiosk as system app) but it's unnecessary for this goal.
- Both variants have FEL mode in the boot ROM — recoverable if a bad flash bricks it, but don't flash anything for this use case.

---

*Written 2026-12-24. Frameo firmware as of late 2026 has no parental controls; re-verify the ADB menu path and package names against your specific build before running.*