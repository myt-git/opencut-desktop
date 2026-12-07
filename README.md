<div align="center">

<img src="assets/Icon.png" alt="OpenCut Desktop Logo" width="100" />

# OpenCut Desktop (Windows)

**Unofficial standalone Windows desktop build of the open-source OpenCut video editor, packaged with Tauri and Edge WebView2.**

[![Download Latest Release](https://shields.io)](../../releases/latest)
[![License: MIT](https://shields.io)](LICENSE)

</div>

---

## Preview

![OpenCut Desktop Preview](assets/preview.webp)

---

## Download & Installation
1. Go to the **[Releases](../../releases/latest)** page and download the latest `.zip` archive.
2. Extract the ZIP file to any folder.
3. Double-click **`Opencut_0.1.0_x64-setup.exe`** and follow the setup prompts.
4. Launch **OpenCut** from your **Start Menu** or Desktop shortcut.

*(To uninstall later, open **Windows Settings → Apps → Installed apps**, find **Opencut**, and click **Uninstall**.)*

---

## System Requirements
* **OS:** Windows 10 or Windows 11 (64-bit)
* **Runtime:** Microsoft Edge WebView2 Runtime (pre-installed on Windows 11 and most Windows 10 systems)

---

## Important Notes & Tips
* **SmartScreen Warning:** Because this installer is self-compiled and unsigned, Windows Defender SmartScreen may display a *"Windows protected your PC"* popup on first run—click **More info → Run anyway** to install.
* **Export Resolution:** When exporting videos (`MP4 / H.264`), make sure your project's canvas width and height are **even numbers** (e.g., `1920×1080`, `1280×720`, or `1080×1080`). Odd dimensions (such as `255×255`) will fail to encode.
* **100% Local & Private:** All video processing, media storage, and rendering run locally on your machine with no cloud uploads or accounts required.
* **Low RAM Usage:** Closing background Chromium-based browsers (Chrome/Edge) helps keep memory usage minimal during heavy timeline editing.

---

## Credits & Source
* **Packaged by:** MYT ([@remotionabuser](https://tiktok.com/@remotionabuser))
* **Upstream Source Code:** [OpenCut-app/opencut-classic](https://github.com/opencut-app/opencut-classic) (MIT License)
* **Desktop Framework:** [Tauri](https://tauri.app)
