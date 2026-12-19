This project stands on the work of many others. Thank you to everyone who built these.

## Protocol
- [FreeRDP](https://github.com/FreeRDP/FreeRDP) 3.33.1 (Apache-2.0), vendored in
  `vendor/FreeRDP`, including WinPR. It implements the RDP protocol, codecs and channels.

## Rust crates
| Crate | Used for | License |
|---|---|---|
| [smithay-client-toolkit](https://github.com/Smithay/client-toolkit) | Wayland windows, input, outputs, clipboard, event loop (calloop) | MIT |
| [wayland-client](https://github.com/Smithay/wayland-rs), [wayland-backend](https://github.com/Smithay/wayland-rs), [wayland-protocols](https://github.com/Smithay/wayland-rs), [wayland-egl](https://github.com/Smithay/wayland-rs) | Wayland protocol bindings, viewporter, fractional scale, EGL windows | MIT |
| [khronos-egl](https://github.com/timothee-haudebourg/khronos-egl) | EGL bindings (the session, and the app's tabs and windows) | MIT OR Apache-2.0 |
| [glow](https://github.com/grovesNL/glow) | OpenGL ES bindings (the session's drawing and read-back, the app's tabs and windows) | MIT OR Apache-2.0 OR Zlib |
| [bindgen](https://github.com/rust-lang/rust-bindgen) | Generating the FreeRDP and FFmpeg bindings | BSD-3-Clause |
| [cmake](https://github.com/rust-lang/cmake-rs), [pkg-config](https://github.com/rust-lang/pkg-config-rs) | Building and finding FreeRDP | MIT OR Apache-2.0 |
| [libc](https://github.com/rust-lang/libc) | System calls (poll, pipes, the app's sockets to each session, sealed shared memory for tabs and descriptor passing) | MIT OR Apache-2.0 |
| [libloading](https://github.com/nagisa/rust_libloading) | Loading libEGL and libsecret at run time | ISC |
| [sctk-adwaita](https://github.com/PolyMeilex/sctk-adwaita) | Window title bar and borders where the compositor draws none (GNOME, WSLg) | MIT |
| [cairo-rs](https://github.com/gtk-rs/gtk-rs-core), [pango](https://github.com/gtk-rs/gtk-rs-core), [pangocairo](https://github.com/gtk-rs/gtk-rs-core) | Drawing the connection bar and statistics overlay (text and shapes) | MIT |
| [gtk4](https://github.com/gtk-rs/gtk4-rs), [libadwaita](https://gitlab.gnome.org/World/Rust/libadwaita-rs), [gdk4-wayland](https://github.com/gtk-rs/gtk4-rs) | The app: the connection dialog, the manager, tabs and session windows, and the prompts | MIT |
| [async-channel](https://github.com/smol-rs/async-channel) | Session messages into the app's GTK main loop | MIT OR Apache-2.0 |
| [openssl](https://github.com/sfackler/rust-openssl) | Signed `.rdp` files; SHA-256 of the files the launcher saved; the connections directory's encryption (AES-256-GCM) | Apache-2.0 |
| [thiserror](https://github.com/dtolnay/thiserror) | Error types | MIT OR Apache-2.0 |
| [zeroize](https://github.com/RustCrypto/utils) | Wiping passwords from memory | MIT OR Apache-2.0 |
| [serde](https://serde.rs) and [serde_json](https://github.com/serde-rs/json) | The connections directory's contents; live test catalogue and results | MIT OR Apache-2.0 |
| [argon2](https://github.com/RustCrypto/password-hashes) | The connections directory's password (Argon2id) | MIT OR Apache-2.0 |
| [Simple Icons](https://simpleicons.org) | The X, Bluesky, Reddit, Hacker News and Mastodon logos on the share buttons (`crates/launcher/icons`) | CC0-1.0 |
| [toml](https://github.com/toml-rs/toml) | Live test catalogue; the app's preferences (`app.toml`) | MIT OR Apache-2.0 |
| [png](https://github.com/image-rs/image-png) | Clipboard images (PNG to and from Windows bitmaps) | MIT OR Apache-2.0 |

These crates pull in further crates of their own; `Cargo.lock` has the complete list.

## System libraries
Linked by FreeRDP or by this client, or installed by `scripts/setup-wsl.sh` for later
milestones:

- **Graphics and display:** Wayland, wayland-protocols, libxkbcommon, Mesa (EGL, GLES), libdrm,
  libva (VA-API)
- **Video and audio:** FFmpeg (libavcodec and libavutil, also used directly by `crates/media` for H.264 decoding; libswscale, libswresample), Opus,
  PulseAudio (libpulse-simple, also used directly by `crates/audio` for playback), PipeWire (libpipewire, loaded by `crates/audio` for playback where it runs), ALSA
- **Security:** OpenSSL, MIT Kerberos, pcsc-lite (smart cards), libfido2 and libcbor
- **Devices:** libusb, CUPS, FUSE 3 (clipboard file copy), libv4l
- **Drawing:** Cairo and Pango (connection bar and statistics overlay)
- **Keyring:** libsecret (loaded at run time, for saved credentials)
- **UI:** GTK 4, libadwaita (the app: the dialog, the manager, tabs and session windows)
- **Other:** uriparser, cJSON, json-c, zlib
- **Testing:** sway and grim, for headless multi-monitor tests
