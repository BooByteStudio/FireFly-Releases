# BooByte FireFly - Official Releases (v1.2.0)

[![Featured on BooByte VibeHub](https://boobyte.com/badge/firefly.svg)](https://boobyte.com/app/firefly)

**Real-time `0.1 ms` GPU screen-reactive Ambilight sync for Govee LAN RGBIC LEDs, WLED, OpenRGB, and USB HID peripherals on Windows 10/11 - zero HDMI sync boxes, zero monitor-top cameras, zero cloud lag, and zero kernel drivers.**

Built for pure-black OLED monitors, ultrawide 5K2K rigs, and multi-device Govee rooms by **BooByte LLC**.

- **Official Product Page & Interactive Room Aura Simulator:** https://boobyte.com/firefly
- **Unlock FireFly Pro Lifetime ($19.99):** https://boobyte.com/buy/firefly-pro
- **Watch Complete Setup & Slider Masterclass (11:12):** https://www.youtube.com/watch?v=o6N-BTLP8vE
- **Watch Launch Trailer:** https://www.youtube.com/watch?v=PV6CiyvVWaI
- **Support & Troubleshooting:** https://boobyte.com/support
- **Discover Free & Pro AI-Built Apps on BooByte VibeHub:** https://vibehub.boobyte.com

---

## Latest Release: v1.2.0 (Windows 10/11 x64)

| Package | Platform | Direct Download | SHA-256 Checksum |
| :--- | :--- | :--- | :--- |
| **Windows 1-Click Installer (Recommended)** | Windows 10/11 x64 | [BooByteFireFly-Setup-1.2.0.exe](https://github.com/BooByteStudio/FireFly-Releases/releases/download/v1.2.0/BooByteFireFly-Setup-1.2.0.exe) | `f4a40eb049a6a16949a3ad1d157394fb8e0255ae94eb0888e68d85e9d273c7e8` |
| **Windows Portable ZIP** | Windows 10/11 x64 | [BooByteFireFly-1.2.0-win-x64.zip](https://github.com/BooByteStudio/FireFly-Releases/releases/download/v1.2.0/BooByteFireFly-1.2.0-win-x64.zip) | `dd60b5912b6cd18d2cfdde3f9ee4fa499781d78e827548c7205dc772c7b02844` |
| **Full Checksums** | All | [SHA256SUMS.txt](https://github.com/BooByteStudio/FireFly-Releases/releases/download/v1.2.0/SHA256SUMS.txt) | `71c88e6bc1d66b8df4948c545f35085102e8dd70acb54c6e286e4c91a0a3e8ed` |

### Quick 1-Line PowerShell SHA-256 Verification

```powershell
(Get-FileHash .\BooByteFireFly-Setup-1.2.0.exe -Algorithm SHA256).Hash.ToLower()
```

---

## What's New in v1.2.0

- **Foreground App Auto-Profile Switching + Smooth Crossfades:** Automatically detects active foreground apps (`Gaming`, `Cinema HDR`, `IDE / Low-Glare OLED`, and `Creator D65`) and smoothly interpolates both lighting grading curves and color parameters over `profile_crossfade_seconds` (`0.0s` to `4.0s`) via cubic smoothstep with mid-flight Alt-Tab re-targeting.
- **Authentic Free Starter + FireFly Pro ($19.99 Lifetime) & Persisted 15-Minute Live Pro Preview:** Free Starter drives up to 2 Govee LAN/BLE lights forever with full core HDR/WGC screen sync, OLED Black-Floor, Network Doctor, and `aurora` Music Mode (while Scan All and Chase Test flash-test WLED, OpenRGB, USB HID, and 3+ devices). Launch a single persisted 15-minute Live Pro Preview inline from any Pro control or unlock forever offline via Ed25519 key (`FFPRO-...`) at [boobyte.com/buy/firefly-pro](https://boobyte.com/buy/firefly-pro).
- **JOAT v2.5 Sync Parity & Canonical Health Probes:** Added `GET /api/health` and `GET /api/status` live telemetry endpoints with synchronous `POST /api/config` & `POST /api/preset/{name}` status updates so JOAT `:8490` and Couch Remote `/remote` stay locked in sync without slider or badge snap-back.
- **NVIDIA D3D11 / WGC Static-Screen CPU Fix:** Eliminated repeated 3-second WGC session teardown loops on static desktops, locked sessions, and non-visual modes (`Yield` / `Music` without full preview WebSockets), reducing idle GPU/CPU overhead.
- **Windows Network & Firewall Doctor + Non-Destructive Coexistence:** Includes 1-click scoped `LocalSubnet` firewall repair (`TCP 8765`, `UDP 4002`, `UDP 8766`), `Smart Auto <-> Yield` scene preservation, and per-fixture Warmth Trim & Gain parity.

---

## Why PC & OLED Builders Switch to FireFly

- **Direct Local Govee LAN Control (UDP `4002`):** Bypasses Govee cloud latency and skips expensive `$80` to `$250` HDMI sync boxes (keeps full HDMI 2.1 / DisplayPort 2.1 bandwidth, HDR, G-Sync/FreeSync, and 165-240 Hz refresh rates untouched!).
- **2D Spatial Room Mapper:** Drag and place every Govee strip, light bar, wall glide, WLED controller, or USB peripheral around your virtual monitor so screen edges map naturally to your real room layout.
- **Built for OLED & HDR:** Crisp dark-floor control, automatic 16:9 pillarbox & 2.39:1 letterbox cropping, and Scotopic Dark-Room Bio-Shield so pure-black `#000000` scenes stay cinema-dark.
- **Built-in Phone Remote PWA (`TCP 8765` / `UDP 8766`):** Control scenes, brightness, smoothing, and presets from your phone over local Wi-Fi with zero cloud account required.
- **Zero Kernel Drivers & Lightweight:** Runs cleanly in user space with published SHA-256 hashes.
- **Honest Pricing:** Free Starter edition included; optional **$19.99 Lifetime Pro** unlock with offline Ed25519 cryptographic key verification and zero subscriptions.

---

## Legal, Licenses & Support

- **FireFly Privacy Policy:** https://boobyte.com/firefly/privacy
- **FireFly EULA:** https://boobyte.com/firefly/eula
- **Open-Source Licenses:** https://boobyte.com/licenses
- **Direct Support:** support@boobyte.com

*BooByte: programming, apps, tech news, and reviews that's scary good!*
