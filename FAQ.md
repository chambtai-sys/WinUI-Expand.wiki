# FAQ

## Can WinUI Expand convert any app to WinUI automatically?

No — and be suspicious of anything that claims it can. Closed-source apps can't be safely turned into WinUI by force, and patching or injecting into other people's binaries breaks updates and trust. WinUI Expand gives each app a realistic, supported route instead: XAML Islands, gradual rewrite, Fluent theme pack, or a WinUI companion app.

## Does it really work on Windows 10?

Yes. WinUI 3 through the Windows App SDK supports Windows 10 version 1809 (build 17763) and later. The apps are unpackaged and self-contained — no MSIX, no separately installed runtime. On Windows 10 the material is Acrylic; on Windows 11 it's Mica.

## Why do so few Windows 10 apps use WinUI?

On Windows 10, almost nothing that ships in the box uses WinUI — Microsoft Store and the default Media Player are the familiar exceptions. Everything else is Win32, WPF, WinForms, Electron, Qt, or something older. WinUI Expand exists to close that gap, app by app.

## What are the classic-app screenshots?

Real WinUI 3 rebuilds of File Explorer, Control Panel, Registry Editor and Device Manager, using real file, registry and hardware data, compiled and captured on a Windows VM. They live in [docs/screenshots](https://github.com/chambtai-sys/WinUI-Expand/tree/main/docs/screenshots) — real captures, not concepts.

## Is it free?

Yes — MIT license. Download from the [latest release](https://github.com/chambtai-sys/WinUI-Expand/releases/latest).