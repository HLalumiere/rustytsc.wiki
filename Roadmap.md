Where rustytsc stands, and what is left to do.

## Status

Early development, version **0.86.3** (about 86 % of the whole project by the 2026-12-18 count). **M0 to M3 are done; M4 (redirection), M5 (enterprise) and M6 (the app: P1 to P6 done) are in progress.** The minor version is the share done, recounted and tagged at each finished milestone (see [Versions](https://github.com/HLalumiere/rustytsc/blob/main/docs/PLAN.md#versions)).
- **Today:** you can connect to a Windows host in a window or fullscreen, on one or several monitors, with GPU rendering and H.264 video, keyboard, mouse and cursors. Sound, the microphone, the clipboard (text, HTML, RTF, images and files), drives, printers, cameras and USB devices are redirected. Remote programs can run in windows of their own (RemoteApp). `rustytsc` is the app: mstsc's dialog with every setting, an encrypted connections directory, and a connection manager whose connections open in tabs or in windows of their own.
- **Still needed:** a few pieces of the app, smart cards, the RD Gateway and enterprise sign-in; some features are built but still need a check on a Linux desktop without WSL (see below).

| Milestone | Scope | Status |
|---|---|---|
| **M0: Foundation** | Cargo workspace, vendored FreeRDP build, `freerdp-sys` bindings, safe `freerdp` wrapper, `.rdp` parser/writer, monitor layout logic | ✅ Done |
| **M1: First pixels** | Wayland window, NLA logon, EGL/GLES rendering (shm fallback), keyboard and mouse, server cursors, text clipboard, certificate and credential prompts, mstsc-style CLI | ✅ Done |
| **M2: mstsc fullscreen** | One fullscreen surface per monitor, `multimon`/`span`/`selectedmonitors`, HiDPI and fractional scaling, hotplug through DISPLAYCONTROL, shortcut capture, connection bar with statistics overlay, `/l` | ✅ Done. Left: a bare-metal check of HiDPI, fractional scaling and shortcut capture |
| **M3: Acceleration** | GPU graphics pipeline, H.264 color conversion and decoding on the GPU, frame pacing, relative mouse | ✅ Done. Left: zero-copy H.264 and relative mouse, on bare metal |
| **M4: Redirection** | Audio playback and microphone, rich clipboard and file copy, drives, printers, smart cards, USB, cameras, touch and pen | 🚧 Left: smart cards, serial ports, touch and pen, a native PipeWire output, location from GeoClue |
| **M5: Enterprise** | RD Gateway, Kerberos/KDC proxy, Entra ID (AAD) sign-in, RemoteApp, signed `.rdp` files, libsecret credential storage, auto-reconnect | 🚧 Left: RD Gateway (built, untested), Kerberos against a real KDC and the KDC proxy, smart card logon, Entra ID, transparency for RemoteApp's layered popups |
| **M6: App and packaging** | GTK4 connection dialog with mstsc's tabs, Save As `.rdp`, connections directory and manager, sessions in tabs, Flatpak, deb/rpm, CI | 🚧 Left: relative mouse in a tab (bare metal); publishing on Flathub |

Details: [docs/PLAN.md](https://github.com/HLalumiere/rustytsc/blob/main/docs/PLAN.md) (design), [docs/STATUS.md](https://github.com/HLalumiere/rustytsc/blob/main/docs/STATUS.md) (where it stands and what is left; finished work in [docs/archive](https://github.com/HLalumiere/rustytsc/tree/main/docs/archive)), and [docs/LIVE-TESTS.md](https://github.com/HLalumiere/rustytsc/blob/main/docs/LIVE-TESTS.md) (the live test suite, with results in [docs/live-results](https://github.com/HLalumiere/rustytsc/tree/main/docs/live-results)).

## Needs a check on a Linux desktop (not WSL)
- Pixel-exact output on HiDPI and fractionally scaled screens.
- Shortcut capture and relative mouse mode (built, see [[Input and Keyboard|Input-and-Keyboard]]).
- RemoteApp windows showing the remote program's icon (built, see [[RemoteApp]]).
- Zero-copy H.264: decoded frames stay on the GPU ([#2](https://github.com/HLalumiere/rustytsc/issues/2)).
- Location from the system's position (GeoClue; a fixed position works today).

## Planned
- **Audio:** a native PipeWire output (playback goes through PulseAudio today, which PipeWire desktops also serve), and a choice of audio formats by link speed.
- **Devices:** smart cards and serial ports.
- **The mouse cursor channel** (MS-RDPEMSC): our own client plugin, since FreeRDP has only the server side.
- **Touch and pen**, with pressure and tilt.
- **RD Gateway:** HTTP, WebSocket and RPC, with its own credentials. The `/g:` switch exists but isn't tested yet.
- **Sign-in:** Kerberos KDC proxy, smart card logon and Entra ID (AAD).
- **RemoteApp:** transparency for layered popups, such as Windows 11's Snap Layouts bar.
- **The app:** relative mouse in a tab. Tabs and windows of the app get their picture through a GPU read-back; handing it over on the GPU instead (dmabuf) needs bare metal (WSLg's GPU driver takes no dmabuf). See docs/PLAN.md, "The app".
- **Releases:** the packages are attached to each [release](https://github.com/HLalumiere/rustytsc/releases) and built by CI on every push (see [[Development]]). The Flatpak also comes from rustytsc's own Flatpak repository, which `flatpak update` keeps current (see [[Installing]]); it isn't on Flathub.

## Not possible on Linux
- Placing RemoteApp windows at exact screen positions: Wayland compositors decide where windows go.
- Capturing system shortcuts on compositors without the shortcuts-inhibit protocol.
- Teams/AV redirection, which is proprietary.
