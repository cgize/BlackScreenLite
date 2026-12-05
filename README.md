# Black Screen Lite (BSL)

A full-screen black overlay (across all monitors) that makes the display look switched off. Keeps the computer awake while it's open. Press **Esc twice** to exit.

Pure Win32 in Rust, `no_std`, zero dependencies: the exe is ~6 KB.

```powershell
cargo build --release
```

To also cover the Start menu and Task Manager, install it with `uiAccess` (PowerShell as administrator): `.\install.ps1`. To uninstall: `.\install.ps1 -Uninstall`.

MIT License.
