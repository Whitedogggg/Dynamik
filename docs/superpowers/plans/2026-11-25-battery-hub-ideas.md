# Ideas from battery-hub — evaluation and plan

> Executed natively (/ff-global). Checkbox steps. Waiting for the user to pick which parts to build.

**Request (2026-11-25):** "https://github.com/battery-hub/battery-hub ní xem repo github này rồi lọc ra
xem những tính năng nào mà mình áp dụng được cho app này không nhé, nhớ lập plan."

**Source read:** battery-hub (MIT, Electron/JS + a small C# helper): README, `src/main/system-batteries.ps1`,
`src/main/batteries/SystemBatteries.cs`, `src/renderer/estimate.js`, `src/main/notifier.js`. Ideas
only; no code is copied (different language and app).

## What already exists in the notch
- Bluetooth battery from Windows' device manager (`DEVPKEY {104EA319-…} 2`), **headsets only**:
  `platform/media.rs:505` `bluetooth_watch`, filtered at `:533` (`BluetoothMajorClass::AudioVideo`).
- Headset pop-ups: connected (with %), disconnected, low at 20 % once (`main.rs:128`, `ui/popup.rs:62`).
- PC battery: `platform/system.rs:71` (`GetSystemPowerStatus`), Battery widget, low/critical/full pop-ups.

## Verdict per battery-hub feature

| battery-hub feature | Fit | Why |
|---|---|---|
| Battery of **every paired Bluetooth device** (mouse, keyboard, earbuds, pen) | ✅ Yes | Same Windows key we already read; only the headset filter changes |
| **Xbox controller** battery (`XInputGetBatteryInformation`) | ✅ Yes | One Windows call; reports Empty/Low/Medium/Full, not % |
| **Low-battery alert per device**, once per crossing, re-armed only 5 % above the level | ✅ Yes | Generalises the headset rule (`HEADSET_LOW`) to all devices |
| **Time left** for the PC battery | ✅ Yes | Windows gives it (`SYSTEM_POWER_STATUS.BatteryLifeTime`); no history needed |
| Battery **history chart / drain rate** (24 h, 7 d) | 🟡 Later | Needs a history file and a chart; worth it only after the device list exists |
| **"Asleep or off"** instead of an old reading | ✅ Yes (with the device list) | Windows' "connected" flag (`{83DA6326-…} 15`) is already read for headsets |
| **Check for updates** (GitHub Releases) | ✅ Yes | One request to GitHub's API; a pop-up when a newer `v*` release exists |
| **SHA256SUMS.txt** + releases built by **GitHub Actions** | ✅ Yes | Repo tooling, not app code; we already publish the SHA-256 by hand |
| **Reduce motion** setting | ✅ Yes | Accessibility: spring, page slide and pop-in animations can be turned off |
| Vendor protocols (Logitech HID++, Razer, SteelSeries, HyperX…) | ❌ No | Needs a HID library (new dependency) and per-device byte layouts; large and fragile |
| Calibration scan for unknown devices | ❌ No | Only makes sense with raw HID reading |
| One tray icon per device | ❌ No | The notch itself is the display |
| Light theme | ❌ No | The notch is black by design |
| "Run check" diagnostics + pre-filled GitHub issue | 🟡 Later | Useful for support; not needed for one user |
| winget package | 🟡 Later | Needs a manifest PR to microsoft/winget-pkgs; do after Actions builds releases |

## Proposed scope (recommended order)

### Part A — Devices: every Bluetooth device + Xbox controllers
**Files:** `platform/media.rs` (`bluetooth_watch` → all classes, kind from the class of device),
`main.rs` + `ui/popup.rs` (connect / disconnect / low pop-ups for any device, not just headsets),
`ui/pages/widgets.rs` (a **Devices** widget: up to 3 devices with an icon by kind and %, "Off" when
not connected), `logic/data.rs` + `ui/pages/settings.rs` (settings: device alerts on/off, low level
15/20/30 % shared with the PC battery), Xbox via `windows-sys` feature
`Win32_UI_Input_XboxController` (a feature of a crate already used, no new package).
- [ ] Test: class-of-device → kind (mouse, keyboard, headset, controller, other); low alert fires once
      per crossing and re-arms only 5 % above the level; XInput levels map to 10 / 40 / 70 / 100 %.
- [ ] Pop-ups unchanged for headsets (same text), now also for mice and keyboards.
- [ ] Screenshot `--page 6 --demo` with a Devices widget; EN + VI.

### Part B — PC battery time left
**Files:** `platform/system.rs` (`battery()` also returns `BatteryLifeTime` when known), Battery widget
and the low-battery pop-up ("2 h 10 min left").
- [ ] Test: seconds → "2 h 10 min"; unknown (`u32::MAX`) shows nothing.

### Part C — Check for updates
**Files:** `net/online.rs` (`latest_release() -> Option<(String, String)>` from
`api.github.com/repos/PhamDoanTrungDuong/Dynamik/releases/latest`), Settings › Data ("Check for
updates" + "Check once a day" switch), a pop-up "Version X is out" that opens the release page.
README privacy table gets a GitHub row.
- [ ] Test: version compare (`0.6.0` < `0.6.1` < `0.10.0`), tag parsing (`v0.7.0`), bad JSON → None.

### Part D — Reduce motion
**Files:** `logic/data.rs` (`reduce_motion`), `main.rs` (`Spring`, page slide), `ui/popup.rs`
(`pop_in`, sweep), `ui/draw.rs` (mascot blink stays). Settings › General switch; follows Windows'
"Animation effects" setting the first time.
- [ ] Screenshots unchanged with it off; with it on, pages switch without sliding.

### Part E — Releases from GitHub Actions + SHA256SUMS.txt
**Files:** `.github/workflows/ci.yml` (build + `cargo test --release` on push),
`.github/workflows/release.yml` (on tag `v*`: build, package the zip as today, write `SHA256SUMS.txt`,
create the release), README "Verifying a download" in four languages.
- [ ] A test tag on a branch produces a draft release with the zip and checksum.

## Impact notes
- **Privacy:** Part C adds one outgoing request to GitHub (only when checking); everything else stays
  on the PC. Bluetooth device names are shown, never stored or sent.
- **Data:** new settings keys only (golden test updated); no change to existing files.
- **Not verified until tried for real:** which of the user's own devices report a battery to
  Windows (many mice on 2.4 GHz dongles don't — they need vendor protocols, out of scope); an Xbox
  controller; the Actions workflow on GitHub's runners.
