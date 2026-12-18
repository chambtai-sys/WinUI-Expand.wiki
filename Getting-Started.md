# Getting Started

## Requirements

- Windows 10 version 1809 (build 17763) or later, or Windows 11
- x64 or ARM64

WinUI 3 is not Windows 11-only: through the Windows App SDK it supports Windows 10 1809+, and that is the floor for every project here. The apps are unpackaged and self-contained, so they run on Windows 10 without MSIX or a separately installed runtime.

## Install

### Option 1 — Installer (recommended)

Download `WinUIExpand-win-x64.zip` (or `win-arm64`) from the [latest release](https://github.com/chambtai-sys/WinUI-Expand/releases/latest), extract it, and run `WinUIExpand.Installer.exe`. It installs per-user — no admin rights needed.

### Option 2 — PowerShell

```powershell
irm https://raw.githubusercontent.com/chambtai-sys/WinUI-Expand/main/scripts/install.ps1 | iex
```

### Option 3 — Build from source

Requires the [.NET 10 SDK](https://dotnet.microsoft.com/download).

```powershell
git clone https://github.com/chambtai-sys/WinUI-Expand.git
cd WinUI-Expand
.\scripts\build.ps1            # smoke tests + publish + zip
```

Or open `WinUIExpand.slnx` in Visual Studio and run **WinUIExpand.Settings** or **WinUIExpand.Installer**.

## First scan

1. Open **WinUI Expand Settings**.
2. Run a scan from the Dashboard — it inventories installed apps and detects each app's UI technology.
3. Each app gets a WinUI-readiness score and a recommended expansion route.
4. Export the Markdown report to share or track migration work.
5. Set theme/material preferences (Mica on Windows 11, Acrylic on Windows 10).

## How an app expands

1. **Already WinUI** — keep it updated with the Windows App SDK. ✅
2. **WPF / WinForms / Win32** — host new WinUI surfaces with XAML Islands, replace screens gradually, then flip the shell.
3. **UWP** — migrate page by page to WinUI 3.
4. **Electron / Qt / Flutter / web** — apply a Fluent theme pack now, move native windows (settings, dialogs) to a WinUI companion over time.
5. **Unity / Java / closed-source** — a WinUI launcher, settings or overlay around the app you can't change.