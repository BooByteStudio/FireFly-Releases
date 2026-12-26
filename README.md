# BooByte FireFly - Official Releases (v1.1.0)

[![Featured on BooByte VibeHub](https://boobyte.com/badge/firefly.svg)](https://boobyte.com/app/firefly)

**Real-time `0.1 ms` GPU screen-reactive Ambilight sync for Govee LAN RGBIC LEDs on Windows 10/11 - zero HDMI sync boxes, zero monitor-top cameras, zero cloud lag, and zero kernel drivers.**

Built for pure-black OLED monitors, ultrawide 5K2K rigs, and multi-device Govee rooms by **BooByte LLC**.

- **Official Product Page & Interactive Room Aura Simulator:** https://boobyte.com/firefly
- **Watch Complete Setup & Slider Masterclass (11:12):** https://www.youtube.com/watch?v=o6N-BTLP8vE
- **Watch Launch Trailer:** https://www.youtube.com/watch?v=PV6CiyvVWaI
- **Support & Troubleshooting:** https://boobyte.com/support
- **Discover Free & Pro AI-Built Apps on BooByte VibeHub:** https://vibehub.boobyte.com

---

## Latest Release: v1.1.0 (Windows 10/11 x64)

| Package | Platform | Direct Download | SHA-256 Checksum |
| :--- | :--- | :--- | :--- |
| **Windows 1-Click Installer (Recommended)** | Windows 10/11 x64 | [BooByteFireFly-Setup-1.1.0.exe](https://github.com/BooByteStudio/FireFly-Releases/releases/download/v1.1.0/BooByteFireFly-Setup-1.1.0.exe) | `55ba45863aa5897309bbf7d3c330f976de94862c7c237ee1874f28b347543138` |
| **Windows Portable ZIP** | Windows 10/11 x64 | [BooByteFireFly-1.1.0-win-x64.zip](https://github.com/BooByteStudio/FireFly-Releases/releases/download/v1.1.0/BooByteFireFly-1.1.0-win-x64.zip) | `7b8ababfa08fa95e35bfc9a3df98a9fc81100fee1008e4764dee200e8e52694c` |
| **Full Checksums** | All | [SHA256SUMS.txt](https://github.com/BooByteStudio/FireFly-Releases/releases/download/v1.1.0/SHA256SUMS.txt) | Official release hashes |

---

## What's New in v1.1.0

- **Unattended Silent Installer (`/VERYSILENT` & Winget Ready):** Guarded the optional WebView2 prompt so silent installs never block, stamped `AppUserModelID` onto installed shortcuts, and added Windows Firewall rules (with clean uninstall cleanup) for Mobile Auto-Discovery `UDP 8766` alongside `UDP 4002` and `TCP 8765`.
- **OLED, 5K2K & HDR Capture Hardening:** Fixed GDI handle cleanup on exceptions, added per-monitor HDR origin detection, guarded tiny crops, and hardened black-floor / gamma grading against NaN/Inf inputs.
- **Govee LAN, WLED, Audio & Wake Reliability:** Clean UDP receiver rebind on Windows wake-resume, safe downsampling for >255 Razer and >1,500 WLED LEDs, final BLE RGB delivery on shutdown, and NaN/Inf audio PCM sanitization.
- **Desktop Autostart & LAN Security Hardening:** Fixed frozen `.exe` autostart shortcut targets (`--no-window`), cached HICON handles, blocked non-loopback clients from altering admin settings, added `/ws?pin=` authentication, and switched WebSocket broadcasts to concurrent fan-out.
- **Web Studio, Couch Remote & Mobile Companion Polish:** Lightweight `/ws?lite=1` Couch Remote streaming with PIN 401 handling, catalog `lan_colorwc` protocol respect (such as H612F), Mobile Companion WebSocket PIN auth + Aura Pulse trigger fixes, and non-disruptive USB peripheral gain adjustments.

---

## Why PC & OLED Builders Switch to FireFly

- **Direct Local Govee LAN Control (UDP `4002`):** Bypasses Govee cloud latency and skips expensive `$80` to `$250` HDMI sync boxes (keeps full HDMI 2.1 / DisplayPort 2.1 bandwidth, HDR, G-Sync/FreeSync, and 165-240 Hz refresh rates untouched!).
- **2D Spatial Room Mapper:** Drag and place every Govee strip, light bar, wall glide, or bulb around your virtual monitor so screen edges map naturally to your real room layout.
- **Built for OLED & HDR:** Crisp dark-floor control so pure-black `#000000` scenes stay cinema-dark instead of washing out your room in muddy gray glow.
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
