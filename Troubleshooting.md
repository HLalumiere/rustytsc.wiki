What to look at when something goes wrong, and how to report it.

## The log

Each session writes a log: `~/.local/state/rustytsc/logs`, the newest file. The newest 30 are kept.

When a connection fails, the "Remote Desktop Connection" error dialog says why. "Show Log" opens that session's log. If the connection ended with no reason given, the dialog shows the log's last lines.

## More detail

- **Debug topics:** `RUSTYTSC_DEBUG=window,frames rustytsc` (or `--debug=…` on `rustytsc-session`) adds detail to the log. The variable also reaches sessions the manager starts. The topics:
  - `clip`: the clipboard;
  - `audio`: sound, with recordings;
  - `rail`: RemoteApp;
  - `cursor`: pointer shapes;
  - `stats`: performance figures;
  - `window` and `frames`: windows and drawing;
  - `host`: tabs and the app's windows;
  - `vnc`: a VNC connection's sign-in, encryption and sizes.

  [[Command Line|Command-Line]], "Diagnostics", says what each one logs.
- **FreeRDP's own log:** `--log-level=debug`, or a filter such as `--log-filter=com.freerdp.channels.drdynvc.client:DEBUG`.
- **What this machine offers:** `rustytsc-session --capabilities` lists the GPU, the video decoders, the compositor's protocols and the monitors.
- **What a file would do:** `rustytsc-session --check work.rdp` prints the computer, the gateway, the publisher, what the file asks for and what is allowed, without connecting.
- **The monitors and USB devices** the pickers offer: `rustytsc-session --list-devices`. The monitor IDs for `selectedmonitors`: `rustytsc-session /l`.

## Known problems

- **No H.264 video on Fedora:** Fedora's `ffmpeg-free` has no H.264 decoder. Install RPM Fusion's `ffmpeg-libs`.
- **Sound comes before the picture in a video:** Windows doesn't line up sound and video played on the remote desktop. Raise **Sound delay** (Local Resources, advanced; `--audio-delay`), about 50 ms at a time, until they match.
- **Sound cuts in and out in a VMware VM with HD Audio:** the emulated card needs interrupt-driven playback. Add a WirePlumber rule with `api.alsa.disable-tsched = true` for the VM's card (see [docs/STATUS.md](https://github.com/HLalumiere/rustytsc/blob/main/docs/STATUS.md), "VMware's HD Audio card").
- **Sound drifts behind the picture on WSL:** turn off `systemd-timesyncd` (`sudo systemctl disable --now systemd-timesyncd`). See [[Redirection]].
- **USB devices don't show on the remote:**
  - your user needs write access to the device (a udev rule);
  - Windows blocks USB redirection by default: the host's policy "Do not allow supported Plug and Play device redirection" must be Disabled.
- **"Minimize to the notification area" is greyed:** your desktop has no StatusNotifierItem host (WSLg, or GNOME without the AppIndicator extension).
- **The keyring asks for its password** before rustytsc can sign in or open the directory: on WSL, the keyring is locked again after Linux restarts.
- **Alt+Tab and the Windows key stay local:** shortcut capture needs a compositor with the shortcuts-inhibit protocol, and `keyboardhook` set. See [[Input and Keyboard|Input-and-Keyboard]].

## Reporting a bug

Open a [bug report](https://github.com/HLalumiere/rustytsc/issues/new/choose). The form asks for:
- the version (`rustytsc-session --version`);
- how you installed it;
- your distribution, desktop and session type;
- your GPU;
- the remote computer;
- the log.

Look through the log before attaching it: it can hold host names, user names and addresses.

A security problem goes privately, not in an issue: see [SECURITY.md](https://github.com/HLalumiere/rustytsc/blob/main/SECURITY.md).
