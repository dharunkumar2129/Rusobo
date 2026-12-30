<div align="center">
  <img src="docs/assets/rusobo-logo.png" alt="Rusobo Browser Logo" width="110" />
  <h1>Rusobo — Low-RAM Windows Browser</h1>
  <p><strong>A lightweight, fast, dark-glass web browser for Windows 10 &amp; 11 engineered for predictable memory usage and minimal background bloat.</strong></p>

  <p>
    <a href="https://github.com/dharunkumar2129/Rusobo/releases/latest">
      <img src="https://img.shields.io/github/v/release/dharunkumar2129/Rusobo?style=for-the-badge&color=161A21&labelColor=0D0F13" alt="Latest Release" />
    </a>
    <img src="https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011%20(x64)-0D0F13?style=for-the-badge&logo=windows&logoColor=F2F4F8" alt="Windows 10/11" />
    <img src="https://img.shields.io/badge/Shell-Native%20Win32%20%2F%20OpenGL-161A21?style=for-the-badge" alt="Native Win32 Shell" />
    <img src="https://img.shields.io/badge/Engine-WebView2%20Evergreen-0D0F13?style=for-the-badge" alt="WebView2" />
  </p>

  <p>
    <a href="https://github.com/dharunkumar2129/Rusobo/releases/latest"><strong>⬇ Download Installer (x64)</strong></a> •
    <a href="#features">Features</a> •
    <a href="#comparison">Why Rusobo?</a> •
    <a href="#system-requirements">Requirements</a> •
    <a href="#faq">FAQ</a>
  </p>
</div>

---

<div align="center">
  <img src="docs/assets/screenshot-ntp.png" alt="Rusobo Dark-Glass New Tab Page" width="90%" />
  <br />
  <sub><em>Minimal dark-glass chrome, live clock New Tab Page, and compact native RAM | Cache footer.</em></sub>
</div>

---

## Why Rusobo?

Modern Chromium browsers keep dozens of background tabs, frames, and scripts alive at the same time—often consuming gigabytes of RAM on 8 GB and 16 GB Windows laptops. **Rusobo** takes a different approach:

* **Native Desktop Shell (~2.3 MB binary):** Tabs, navigation chrome, settings, onboarding, and the bottom footer are rendered natively using Win32 and OpenGL rather than a heavy web-framework wrapper.
* **Predictable Multi-Tab Memory:** Instead of letting idle tabs pile up indefinitely, Rusobo prioritizes the active tab and automatically suspends or discards inactive background tabs after a configurable grace period (`20s`, `60s`, `180s`, or `Off`).
* **Active Playback Protection:** Tabs actively playing audio or video stay protected while you watch or listen.
* **Safe Cache-Only Maintenance:** Background disk-cache cleanup trims stale thumbnails and media fragments without clearing your cookies or logging you out of Gmail, Google, or web apps.
* **Honest Performance:** Full modern web compatibility (YouTube, web apps, DRM, hardware-accelerated video) via Microsoft Edge WebView2 Evergreen—without artificial memory caps that crash active pages.

---

## Features

| Category | What You Get |
| :--- | :--- |
| **Memory Management** | Background tab suspension & discard timers, active-audio protection, clean per-tab resource teardown on close |
| **Native Shell UI** | Minimal Win32/OpenGL chrome, rounded pill tabs, crisp DPI scaling (`100%`, `125%`, `150%`), custom dark caption buttons |
| **Themes & Personalization** | `Automatic`, `Dark`, `Light`, and `AMOLED` color modes, selectable accent swatches, and lightweight built-in wallpaper moods |
| **Clean New Tab Page** | Live clock, greeting & date, centered search pill, quick-access shortcuts, and instant wallpaper switcher |
| **First-Run Onboarding** | 3-step setup wizard (*Welcome → Pick Your Mood → Make It Yours*) to configure search engine, idle timer, and privacy toggles |
| **Fixed Native Footer** | Compact, non-extending bottom bar showing only live **RAM** and **Cache** usage—no noisy debug clutter |
| **Modern Web Support** | Full HTML5, ESNext, WebGL, DRM playback, and GPU-accelerated video decoding via WebView2 |

---

## Comparison

> *Note: Active single-tab streaming (e.g., HD video on YouTube) still uses full web-engine memory on any modern browser. Rusobo focuses on reducing **shell overhead** and **idle multi-tab bloat**.*

| Capability | Standard Chromium Browsers | Electron / Web-Shell Wrappers | **Rusobo** |
| :--- | :---: | :---: | :---: |
| **Browser UI / Chrome Overhead** | Heavy | Very Heavy | **Minimal (Native Win32 / OpenGL)** |
| **Idle Background Tab Growth** | Keeps many renderers resident | High | **Strict suspension & idle discard** |
| **Active Audio/Video Protection** | Supported | Varies | **Protected automatically** |
| **Automated Cache-Only Cleanup** | Manual | Usually manual | **Built-in (keeps logins intact)** |
| **Live Footer RAM & Cache Meter** | Not built-in | Rarely native | **Built-in native fixed bar** |
| **No .NET / Node.js Runtime Needed** | Yes | No | **Yes** |

---

## Download & Installation

1. Go to the **[Latest Release](https://github.com/dharunkumar2129/Rusobo/releases/latest)** page.
2. Download **`RusoboSetup-x64.exe`**.
3. Run the installer and follow the setup wizard:
   * Automatically checks if **Microsoft Edge WebView2 Runtime** and **Visual C++ x64 Runtime** are already installed, and only installs them if missing.
   * Creates Start Menu and optional Desktop shortcuts.
4. Launch **Rusobo** and complete the quick 3-step onboarding flow.

### Verify Release Integrity (SHA-256)
After downloading, verify the installer in PowerShell:

```powershell
Get-FileHash .\RusoboSetup-x64.exe -Algorithm SHA256
