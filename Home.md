# WinUI Expand Wiki

**Bring WinUI to almost every app on Windows — including Windows 10.**

WinUI Expand scans the apps on your PC, works out what UI technology each one uses, scores how ready it is for WinUI, and gives it a realistic expansion route: **XAML Islands** inside the existing app, a **gradual rewrite**, a **Fluent theme pack** for today, or a **WinUI companion app** when the core can't move.

> **The honest limit:** no tool can safely turn a closed-source app into WinUI by force, and WinUI Expand will never patch or inject into other people's binaries. It spreads WinUI the supported way — which is also the way that survives updates.

## Pages

- [[Getting Started]] — download, install, first scan
- [[FAQ]] — Windows 10 support, what it can and can't do

## What's inside

| Component | Description |
| --- | --- |
| **WinUI Expand Settings** | WinUI 3 dashboard: scan installed apps, detected UI technology, WinUI-readiness score, recommended path, Markdown report export, theme/material preferences (Mica on Windows 11, Acrylic on Windows 10). |
| **WinUI Expand Installer** | WinUI 3 per-user installer. Checks your Windows build, installs from a local payload or the latest GitHub release, creates shortcuts, no admin rights. |
| **WinUIExpand.Core** | Pure-.NET classifier and migration planner: app inventory, UI-technology detection (WinUI, UWP, WPF, WinForms, Win32, Electron, Qt, Flutter, Unity, Java), readiness scoring, report builder. |
| **WinUIExpand.Islands** | Reusable WinUI controls (`ExpandCard`, `ExpandShell`) to host inside WPF, WinForms and Win32 apps with XAML Islands. |
| **Theme packs** | Fluent/WinUI design tokens for web & Electron (CSS, light + dark) and WPF (XAML), so apps can look like WinUI before they are WinUI. |

## Links

- [Repository](https://github.com/chambtai-sys/WinUI-Expand)
- [Latest release](https://github.com/chambtai-sys/WinUI-Expand/releases/latest) — v0.1.0, win-x64 and win-arm64
- [Real screenshots](https://github.com/chambtai-sys/WinUI-Expand/tree/main/docs/screenshots) — Settings, Installer, and classic apps (Explorer, Control Panel, Registry, Devices) rebuilt as real WinUI 3 apps, captured on a Windows VM
- License: MIT