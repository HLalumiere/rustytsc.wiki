Where rustytsc stands, and what is left to do.

## Status

The latest release is **1.5.0**; the first, 1.0.0, came out 2026-12-21. **M0 to M3 are done; M4 (redirection), M5 (enterprise) and M6 (the app: P1 to P6 done) go on in later versions.** Versions follow semantic versioning: fixes raise the patch number, new features the minor one (see [Versions](https://github.com/HLalumiere/rustytsc/blob/main/docs/PLAN.md#versions)).
- **Today:** you can connect to a Windows host in a window or fullscreen, on one or several monitors, with GPU rendering and H.264 video, keyboard, mouse and cursors. Sound, the microphone, the clipboard (text, HTML, RTF, images and files), drives, printers, cameras and USB devices are redirected. Remote programs can run in windows of their own (RemoteApp). `rustytsc` is the app: mstsc's dialog with every setting, an encrypted connections directory, and a connection manager whose connections open in tabs or in windows of their own.
- **Still needed:** a few pieces of the app, smart cards, the RD Gateway and enterprise sign-in; some features are built but still need a check on a Linux desktop without WSL (see below).

| Milestone | Scope | Status |
|---|---|---|
| **M0: Foundation** | Cargo workspace, vendored FreeRDP build, `freerdp-sys` bindings, safe `freerdp` wrapper, `.rdp` parser/writer, monitor layout logic | ✅ Done |
| **M1: First pixels** | Wayland window, NLA logon, EGL/GLES rendering (shm fallback), keyboard and mouse, server cursors, text clipboard, certificate and credential prompts, mstsc-style CLI | ✅ Done |
| **M2: mstsc fullscreen** | One fullscreen surface per monitor, `multimon`/`span`/`selectedmonitors`, HiDPI and fractional scaling, hotplug through DISPLAYCONTROL, shortcut capture, connection bar with statistics overlay, `/l` | ✅ Done. Left: a bare-metal check of HiDPI and fractional scaling (shortcut capture checked on GNOME 51, 2026-12-19) |
| **M3: Acceleration** | GPU graphics pipeline, H.264 color conversion and decoding on the GPU, frame pacing, relative mouse | ✅ Done. Left: zero-copy H.264, on bare metal (relative mouse checked on GNOME 51, 2026-12-19) |
| **M4: Redirection** | Audio playback and microphone, rich clipboard and file copy, drives, printers, smart cards, USB, cameras, touch and pen | 🚧 Left: smart cards, serial ports, touch and pen, location from GeoClue |
| **M5: Enterprise** | RD Gateway, Kerberos/KDC proxy, Entra ID (AAD) sign-in, RemoteApp, signed `.rdp` files, libsecret credential storage, auto-reconnect | 🚧 Left: RD Gateway (built, untested), Kerberos against a real KDC and the KDC proxy, smart card logon, Entra ID |
| **M6: App and packaging** | GTK4 connection dialog with mstsc's tabs, Save As `.rdp`, connections directory and manager, sessions in tabs, Flatpak, deb/rpm, CI | 🚧 Left: relative mouse in a tab (bare metal); publishing on Flathub |

Details: [docs/PLAN.md](https://github.com/HLalumiere/rustytsc/blob/main/docs/PLAN.md) (design), [docs/STATUS.md](https://github.com/HLalumiere/rustytsc/blob/main/docs/STATUS.md) (where it stands and what is left; finished work in [docs/archive](https://github.com/HLalumiere/rustytsc/tree/main/docs/archive)), and [docs/LIVE-TESTS.md](https://github.com/HLalumiere/rustytsc/blob/main/docs/LIVE-TESTS.md) (the live test suite, with results in [docs/live-results](https://github.com/HLalumiere/rustytsc/tree/main/docs/live-results)).

## Needs a check on a Linux desktop (not WSL)
- Pixel-exact output on HiDPI and fractionally scaled screens.
- RemoteApp windows showing the remote program's icon (built, see [[RemoteApp]]).
- Zero-copy H.264: decoded frames stay on the GPU ([#2](https://github.com/HLalumiere/rustytsc/issues/2)).
- Location from the system's position (GeoClue; a fixed position works today).

## Planned
- **Devices:** smart cards and serial ports.
- **Touch and pen**, with pressure and tilt.
- **RD Gateway:** HTTP, WebSocket and RPC, with its own credentials. The `/g:` switch exists but isn't tested yet.
- **Sign-in:** Kerberos KDC proxy, smart card logon and Entra ID (AAD).
- **The app:** relative mouse in a tab. Tabs and windows of the app get their picture through a GPU read-back; handing it over on the GPU instead (dmabuf) needs bare metal (WSLg's GPU driver takes no dmabuf). See docs/PLAN.md, "The app".
- **Releases:** the packages are attached to each [release](https://github.com/HLalumiere/rustytsc/releases) and built by CI on every merge to main (see [[Development]]). The Flatpak also comes from rustytsc's own Flatpak repository, which `flatpak update` keeps current (see [[Installing]]); it isn't on Flathub.

## After 1.0
- **Keyboard and mouse over UDP** on Windows 11 and Windows Server 2022 (23H2 and later), so a lost packet holds up typing less; then **UDP through an RD Gateway** on by default, once it is tested with a real one.
- **VNC, then SPICE:** connections to VNC servers and to virtual machines (libvirt, Proxmox), with the same dialog, manager, tabs and full screen as RDP; only the protocols' own features differ. VNC connections are there ([[VNC Connections|VNC-Connections]]): from the command line or a file since 1.1.0, and in the dialog, the manager and the directory, with imports from VNC viewers' files and Remmina profiles, since 1.2.0. VNC is tested on every change against TigerVNC and x11vnc, on GitHub too. The tests against other servers (macOS Screen Sharing, RealVNC, TightVNC, UltraVNC, GNOME Remote Desktop, QEMU and Proxmox consoles) are written and haven't been run yet. Next: what other viewers don't do; SPICE after. See [docs/PROTOCOLS-PLAN.md](https://github.com/HLalumiere/rustytsc/blob/main/docs/PROTOCOLS-PLAN.md).

## Not possible on Linux
- Placing RemoteApp windows at exact screen positions: Wayland compositors decide where windows go.
- Capturing system shortcuts on compositors without the shortcuts-inhibit protocol.
- Teams/AV redirection, which is proprietary.
