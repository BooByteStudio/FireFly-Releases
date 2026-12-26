# BooByte FireFly - Official Releases (v1.1.1)

[![Featured on BooByte VibeHub](https://boobyte.com/badge/firefly.svg)](https://boobyte.com/app/firefly)

**Real-time `0.1 ms` GPU screen-reactive Ambilight sync for Govee LAN RGBIC LEDs, WLED, OpenRGB, and USB HID peripherals on Windows 10/11 - zero HDMI sync boxes, zero monitor-top cameras, zero cloud lag, and zero kernel drivers.**

Built for pure-black OLED monitors, ultrawide 5K2K rigs, and multi-device Govee rooms by **BooByte LLC**.

- **Official Product Page & Interactive Room Aura Simulator:** https://boobyte.com/firefly
- **Watch Complete Setup & Slider Masterclass (11:12):** https://www.youtube.com/watch?v=o6N-BTLP8vE
- **Watch Launch Trailer:** https://www.youtube.com/watch?v=PV6CiyvVWaI
- **Support & Troubleshooting:** https://boobyte.com/support
- **Discover Free & Pro AI-Built Apps on BooByte VibeHub:** https://vibehub.boobyte.com

---

## Latest Release: v1.1.1 (Windows 10/11 x64)

| Package | Platform | Direct Download | SHA-256 Checksum |
| :--- | :--- | :--- | :--- |
| **Windows 1-Click Installer (Recommended)** | Windows 10/11 x64 | [BooByteFireFly-Setup-1.1.1.exe](https://github.com/BooByteStudio/FireFly-Releases/releases/download/v1.1.1/BooByteFireFly-Setup-1.1.1.exe) | `b3857264663460ed7e6a26e65f09cb3f2141d8461069c4f3c1173b5880917788` |
| **Windows Portable ZIP** | Windows 10/11 x64 | [BooByteFireFly-1.1.1-win-x64.zip](https://github.com/BooByteStudio/FireFly-Releases/releases/download/v1.1.1/BooByteFireFly-1.1.1-win-x64.zip) | `d9e9af3235b1759e0a09423d1df30b2c8e61c83e4264a5ff6758d3f6471833bc` |
| **Full Checksums** | All | [SHA256SUMS.txt](https://github.com/BooByteStudio/FireFly-Releases/releases/download/v1.1.1/SHA256SUMS.txt) | `b071e8ef59ed0d07e0e62298d42e0581d633246e5f74c95f1a50be022dc10a8d` |

### Quick 1-Line PowerShell SHA-256 Verification

```powershell
(Get-FileHash .\BooByteFireFly-Setup-1.1.1.exe -Algorithm SHA256).Hash.ToLower()
```

---

## What's New in v1.1.1

- **Built-In Windows Network & Firewall Doctor:** Live Windows Network Profile & Firewall inspection (NLM + `HNetCfg.FwPolicy2` COM) with **1-Click Fix Windows Firewall** creating scoped `Private` and `Public LocalSubnet` allow rules (`TCP 8765`, `UDP 4002`, `UDP 8766`) and zero-secret copyable Support Reports.
- **Non-Destructive Smart Auto & Mobile Coexistence:** Toggling between `Smart Auto` and `Yield` on a static desktop preserves active Govee and mobile lighting scenes without overwriting LAN lights; exiting active screen sync into `Yield` cleanly restores `lan_colorwc` pre-stream RGB/Kelvin baselines alongside Razer `0xB1` stream release.
- **Silky 60 Hz Standby Scenes & Full Mixed-Protocol Parity:** Continuous accumulated Standby Scene phase (zero color jumps when adjusting Scene Speed), zero-clip `master_brightness` standby crossfades, and exact per-fixture **Warmth Trim** and **Gain** parity across Govee LAN, WLED (`wled_offset` up to 1,500 LEDs), OpenRGB, SteelSeries Apex 3, Razer Basilisk Ultimate, and Win11 Dynamic Lighting.
- **Zero Slider Fight-Back & Debounced WGC Capture:** Eliminated mid-drag slider snap-back across Desktop Studio and Couch Remote PWA via monotonic `config_rev` + in-flight patch tracking, debounced Target Stream FPS WGC restarts, and preserved `auto_preset_by_app` manual tuning across Studio window focus switches.
- **State-Machine & Lock/Wake Hardening:** Immediate room blackout on Windows Lock / display sleep (when enabled) across all non-yielded modes, isolated single-fixture Chase Test (`/api/test/{id}` never disturbs sibling LAN or USB fixtures), clean WASAPI default-device switch recovery, and remote WebSocket revocation (`4001`) on PIN changes.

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
