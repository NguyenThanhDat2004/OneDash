<div align="center">

<img src="https://github.com/user-attachments/assets/026417b7-2f71-4ea7-a203-c2b3b82096f9"
     width="120"
     alt="OneDash — Native macOS Menu Bar Utility App Icon"
     style="border-radius: 22px;" />

# OneDash — Native macOS Menu Bar Utility

**A lightweight, open-source macOS menu bar app with a Liquid Glass interface — combining a real-time system monitor (CPU/RAM/Disk), window manager, keyboard cleaning lock, quick mirror, and clipboard history.**

<p align="center">
  <img src="https://img.shields.io/badge/version-v1.1.2-0A84FF?style=for-the-badge" alt="OneDash Version v1.1.2" />
  <img src="https://img.shields.io/badge/macOS-14.0+-000000?style=for-the-badge&logo=apple&logoColor=white" alt="macOS 14.0+" />
  <img src="https://img.shields.io/badge/Swift-6-F05138?style=for-the-badge&logo=swift&logoColor=white" alt="Swift 6" />
  <img src="https://img.shields.io/badge/UI-SwiftUI%20%2B%20AppKit-0A84FF?style=for-the-badge" alt="SwiftUI + AppKit" />
  <img src="https://img.shields.io/badge/License-MIT-34C759?style=for-the-badge" alt="MIT License" />
  <a href="https://ko-fi.com/A0A72B59US"><img src="https://img.shields.io/badge/Ko--fi-FF5E5B?style=for-the-badge&logo=ko-fi&logoColor=white" alt="Support OneDash on Ko-fi" /></a>
</p>

[Download Latest Release](https://github.com/NguyenThanhDat2004/One_Dash_for_MacOS/releases/latest) •
[Features](#-features) •
[Installation](#-installation) •
[Permissions](#-permissions) •
[Architecture](#-architecture--tech-stack) •
[FAQ](#-faq) •
[Support](#-support)

</div>

---

## ✨ Features

### 📊 Real-Time System Monitor (Mach / BSD)
Live macOS system telemetry powered by low-level Mach/BSD APIs with minimal CPU overhead:
- **CPU Usage** — Accurate tick sampling with 32-bit wraparound protection.
- **Memory (RAM)** — Live active memory tracking.
- **Disk Storage** — Periodically refreshed storage utilization with fallback capacity checks.

### 🎥 Quick Mirror (Menu Bar Camera Preview)
- One-click instant camera preview directly from the macOS menu bar — ideal for quick checks before meetings.

### ⌨️ Clean Mode — Keyboard Cleaning Lock (`CGEventTap`)
- Hardware-level physical keyboard lock (`CGEventTap` via Objective-C) so you can safely clean or wipe down your MacBook keyboard without triggering accidental keystrokes, while keeping virtual keyboards usable.
- Automatically resets modifier flags on unlock and displays an animated lock overlay; click the OneDash menu bar icon to unlock.

### 🪟 macOS Window Manager
Snap the frontmost window cleanly with pixel-snapped precision without leaving your workflow:

| Layout | Description |
| :--- | :--- |
| **Left Half** | Snap active window to the left half of the screen |
| **Center** | Center the active window |
| **Maximize** | Expand the active window to fill the visible workspace |
| **Right Half** | Snap active window to the right half of the screen |

### 📋 Smart Clipboard History *(In Research / Planned)*
- Planned continuous background polling (**200ms**) for instant capture of **text** and **images** (up to **20 items**).
- Built-in **Levenshtein similarity deduplication** to prevent near-duplicate text clutter.
- Instant popup preview that auto-dismisses when closing the panel or switching apps, with one-click copy and **Clear All** support *(currently in the research phase and not yet implemented)*.

### 🫧 Native Liquid Glass UI
- Built on a custom borderless, transparent `NSPanel` (`GlassPanelController`) instead of a standard `NSPopover`, with lightweight canvas-based animations.
- Adapts automatically with native `.glassEffect(.clear)` on **macOS 26+** and a clean transparent presentation on **macOS 14–15**.
- Closes automatically on outside click or `Esc`.

---

## 🎨 Interface Preview

```text
╭──────────────────────────────────────╮
│  ◉ OneDash                           │
│    System Tools                      │
├──────────────────────────────────────┤
│  ╭────────────────────────────────╮  │
│  │  System Monitor                │  │
│  │  CPU 24%   RAM 58%   DISK 71%  │  │
│  │  ████░░░   ██████░   ███████░  │  │
│  ╰────────────────────────────────╯  │
│  ╭────────────────────────────────╮  │
│  │  🎥 Quick Mirror            ▶  │  │
│  │     Click to Start             │  │
│  ╰────────────────────────────────╯  │
│  ╭────────────────────────────────╮  │
│  │  ⌨️ Clean Mode            [○ ] │  │
│  │     Lock keyboard              │  │
│  ╰────────────────────────────────╯  │
│  ╭────────────────────────────────╮  │
│  │  Window Management             │  │
│  │  [ ◧ ]   [ ⊡ ]   [ ■ ]   [ ◨ ] │  │
│  ╰────────────────────────────────╯  │
│  ╭────────────────────────────────╮  │
│  │  📋 Clipboard History  (12)  › │  │
│  ╰────────────────────────────────╯  │
├──────────────────────────────────────┤
│  Quit                         v1.1.2 │
╰──────────────────────────────────────╯
```

---

## 🚀 Installation

### Option 1: Direct Download (Recommended)
1. Download `OneDash-v1.1.2.dmg` from the [GitHub Releases](https://github.com/NguyenThanhDat2004/One_Dash_for_MacOS/releases/latest) page.
2. Open the `.dmg` file and drag **OneDash.app** into `/Applications`.
3. If macOS Gatekeeper blocks the unsigned binary on first launch, clear the quarantine flag:
   ```bash
   xattr -dr com.apple.quarantine /Applications/OneDash.app
   open /Applications/OneDash.app
   ```

### Option 2: Build from Source
Requires **Xcode 15+** and **macOS 14.0+**.

```bash
git clone [https://github.com/NguyenThanhDat2004/One_Dash_for_MacOS.git](https://github.com/NguyenThanhDat2004/One_Dash_for_MacOS.git)
cd One_Dash_for_MacOS

# Open in Xcode
open OneDash.xcodeproj

# Or build Release via CLI
xcodebuild -project OneDash.xcodeproj -scheme OneDash -configuration Release build
```

---

## 🔐 Permissions

OneDash requests only the macOS permissions required by the features you use:

| Permission | Used For | How to Enable |
| :--- | :--- | :--- |
| **Accessibility** | Window Management & Keyboard Lock (`CGEventTap`) | **System Settings → Privacy & Security → Accessibility** → Enable **OneDash** |
| **Camera** | Quick Mirror | **System Settings → Privacy & Security → Camera** → Enable **OneDash** |

---

## 🛠️ Architecture & Tech Stack

| Layer | Technology | Role |
| :--- | :--- | :--- |
| **Language** | Swift 6, Objective-C | High-performance native macOS logic & low-level hardware hooks |
| **UI & Windowing** | SwiftUI, AppKit (`NSPanel`, `NSHostingView`) | Borderless Liquid Glass menu bar panel & fluid animations |
| **Reactive State** | MVVM + Combine (`@MainActor`) | Lifecycle-aware system telemetry & memory-safe bindings |
| **System Layer** | XNU (Mach / BSD), CoreGraphics, Accessibility API | CPU/RAM/Disk metrics, keyboard event interception, window frames |

---

## ❓ FAQ

**How do I lock my MacBook keyboard to clean it?**  
Enable **Clean Mode** in OneDash from the menu bar. It uses a hardware-level `CGEventTap` to temporarily block physical keystrokes while you wipe the keyboard; click the OneDash menu bar icon to unlock.

**Does OneDash run on Apple Silicon and Intel Macs?**  
OneDash is built natively with Swift 6 and supports **macOS 14.0+**. You can download the latest `.dmg` or build it directly from source in Xcode.

**Why does macOS say the app is damaged or from an unidentified developer?**  
Because the current release binary is unsigned. Running `xattr -dr com.apple.quarantine /Applications/OneDash.app` clears the quarantine flag safely after downloading from GitHub Releases.

---

## 🤝 Contributing

Contributions, bug reports, and feature ideas are welcome:

1. Fork the repository.
2. Create a branch: `git checkout -b feat/your-feature`
3. Commit your changes: `git commit -m "feat: describe your change"`
4. Push to your fork and open a Pull Request.

Found a bug? Please [open an issue](https://github.com/NguyenThanhDat2004/One_Dash_for_MacOS/issues) with your macOS version, chip (Apple Silicon / Intel), and steps to reproduce.

---

## ☕ Support

If you find **OneDash** useful, consider supporting its development:

<a href="https://ko-fi.com/A0A72B59US" target="_blank"><img height="36" style="border:0px;height:36px;" src="https://storage.ko-fi.com/cdn/kofi6.png?v=6" border="0" alt="Buy Me a Coffee at ko-fi.com" /></a>

---

## 📜 License

Released under the [MIT License](LICENSE).  
Copyright © 2026 **Nguyễn Thành Đạt**.
