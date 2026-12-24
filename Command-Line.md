Every switch of both programs. `rustytsc --help` and `rustytsc-session --help` list them too.

## The app and the session

`rustytsc [file] [/v:host] [/edit file] [switches]` is the app:
- no file opens the dialog (or the manager, if [[Preferences]] say so);
- a file or `/v:` connects at once. The file is an `.rdp` file, a `.rustytsc` file (rustytsc's own, for what isn't RDP), or another program's: a VNC viewer's `.vnc` file or a Remmina profile (`.remmina`), which connect with what rustytsc reads of them, without their passwords;
- `rustytsc vnc://host[:port]` connects to a VNC server from a link. A link can come from a web page, so it asks first, as a file from someone else does, and goes alone (no file, `/edit` or `/v:` with it); `/v:vnc://host[:port]` is your own command and doesn't ask. A `file://` link is taken as the file it names. A desktop hands both over when rustytsc opens a link or a file;
- `/edit file` opens a file in the dialog;
- `--manager` opens the connection manager;
- every other switch below goes to the session (give ours as `--name=value` there);
- `--version` prints the version.

One rustytsc runs per user:
- a later `rustytsc ...` hands its command line to the running one and exits at once;
- each file gets a dialog of its own, and a dialog already showing that file is brought forward;
- `--new-instance` runs apart.

For testing:
- `--session-binary=PATH` runs that session program;
- `--session-output=inherit` sends the sessions' output to the app's terminal instead of a log each (`~/.local/state/rustytsc/logs`).

The connections directory from the command line:
- `rustytsc --import=PATH` adds connection files (`.rdp`, `.rustytsc`, a VNC viewer's `.vnc`, Remmina's `.remmina`), folders of them (subfolders become groups) or an exported `.rtd`; `--into=Group/Sub` picks a group that already exists (else the top); a folder becomes a group of its own name. The first import creates the directory. A file rustytsc didn't save asks in the terminal before its redirections are kept (without a terminal they are dropped); `--allow=clipboard,drives,…` keeps those without asking.
- `rustytsc --list` prints the groups and connections; `rustytsc --connect="Group/Name"` connects one.
- `rustytsc --directory-password` sets, changes or removes its password.

`rustytsc-session [file.rdp] [switches]`. Switches win over the file. There are two styles:
- **mstsc's switches** are written as mstsc takes them: `/name` or `/name:value`, any case. `-name` works too.
- **Switches mstsc doesn't have** are GNU long options: `--name`, `--name=value` or `--name value`, in lower case.

Anything else is the connection file, including an absolute path such as `/home/me/work.rdp`. Everything after `--` is a file name too. `--help` lists every switch.

## mstsc's switches
| Switch | What it does |
|---|---|
| `/v:host[:port]` | The remote computer, instead of (or overriding) the file's address. `/v:vnc://host[:port]` connects to a VNC server ([[VNC Connections|VNC-Connections]]) |
| `/g:gateway[:port]` | Connect through this RD Gateway, at this port if it isn't 443 (not tested yet) |
| `/f` | Start fullscreen |
| `/w:width /h:height` | Window and desktop size, both together, 200 to 8192 |
| `/multimon` | Multi-monitor fullscreen: one remote monitor per local one (or `selectedmonitors` from the file) |
| `/span` | One remote desktop stretched over all the monitors |
| `/l` | List the local monitors with the IDs `selectedmonitors` uses, then exit |
| `/admin` | Connect to the console (admin) session |
| `/public` | Don't save trust or credentials, and don't use saved credentials (a public computer); `public mode:i:1` in a file does the same |
| `/prompt` | Ask for credentials even when the file names a user or they are saved |
| `/restrictedAdmin` | Restricted Admin mode (your credentials aren't sent to the server) |
| `/remoteGuard` | Remote Credential Guard |
| `/?` | Show the usage |

mstsc's `/shadow`, `/control` and `/noConsentPrompt` aren't available. mstsc first asks the server over RPC for a shadowing invitation, and FreeRDP has no client for that. `/edit file.rdp` is the launcher's (`rustytsc`), as in mstsc; `/migrate` belongs to mstsc's old file format.

## The connection file
| Switch | What it does |
|---|---|
| `--trust-file` | Apply the file as written, redirections included (only for files you made) |
| `--allow=clipboard,drives,...` | Keep these redirections from an untrusted file: `clipboard`, `printers`, `drives`, `smartcards`, `webauthn`, `ports`, `pos`, `pnp`, `usb`, `cameras`, `microphone`, `location` |
| `--connect-untrusted` | Connect an untrusted file without asking first (scripts, the live test runner); its redirections stay off unless `--allow`ed |
| `--set=KEY:TYPE:VALUE` | Override one setting of the file, written as an `.rdp` line, for example `--set "audiomode:i:2"` or `--set "autoreconnection enabled:i:0"`. Repeatable. Works without a file too, and isn't restricted (you typed it). rustytsc's own settings for a session (`rustytsc …`) too |
| `--location=LAT,LON[,ALT]` | Share this position with the remote (location redirection on): degrees, and metres above sea level, for example `--location=48.8584,2.2945,35`. A position from the system (GeoClue) isn't read yet |
| `--check` | Print what the file and switches would do (computer, gateway, publisher, what the file asks for and what is allowed; for a VNC connection, its own settings too), then exit without connecting |

## Sign-in
| Switch | What it does |
|---|---|
| `--user=NAME` | The account, instead of the file's. `DOMAIN\NAME` and `NAME@DOMAIN` work too |
| `--domain=DOMAIN` | The account's domain |
| `--forget` | Remove the credentials saved in the keyring for the computer (and its gateway, if any), then exit. The computer is the one `--set` names, if it does |
| `--cert-fingerprint=sha256:HEX` | Accept this server certificate without asking. Repeatable. With it, a certificate that would otherwise need a question is refused instead (certificates your system already trusts still pass). Colons in the hex are optional |

## Connection, sound and picture
| Switch | What it does |
|---|---|
| `--fullscreen` | Start fullscreen (as `/f`) |
| `--tcp-only` | Decline the server's reliable UDP tunnel and keep everything on TCP |
| `--audio-latency=MS` | The most remote audio held back, 20 to 1000 ms (default 150): the buffer starts there and adapts below it to the network |
| `--audio-delay=MS` | Hold remote sound at least this long after it arrives, 0 to 1000 ms (default 0), to line it up with video that comes later |
| `--audio-backend=native\|freerdp` | Play remote audio through our player (default) or FreeRDP's own PulseAudio backend (to compare) |
| `--renderer=gpu\|shm` | Draw with the GPU (default) or on the CPU (FreeRDP's own drawing) |
| `--decoder=auto\|cuda\|vaapi\|software` | The H.264 decoder (default `auto`: the first of NVDEC, VA-API and software that works) |

## Window
| Switch | What it does |
|---|---|
| `--title=TEXT` | The window title, instead of "host - Remote Desktop Connection" |
| `--app=PROGRAM`, `--app-args=TEXT` | Start this program as a RemoteApp (a path such as `notepad`, or `\|\|alias` for a published one) instead of the desktop (see [[RemoteApp]]) |
| `--stats` | Open the statistics overlay (Ctrl+Alt+Shift+F12) as soon as the session connects |

## Diagnostics
| Switch | What it does |
|---|---|
| `--debug=TOPICS` | Log details, comma-separated, repeatable (or the `RUSTYTSC_DEBUG` variable, which also reaches sessions the manager starts). `clip`: the clipboard's format lists, paste requests and data sizes. `audio`: record the first 10 s of each audio stream to WAV files in the temporary directory, as sent and as played (`rustytsc-audio-<pid>-<n>-{in,out}.wav`), and log when playback starts, runs dry or overflows. `stats`: while the overlay is open, copy its figures to the log every 5 s (`scripts/compare-transport.sh` uses it), and from sign-in on write a `perf:` line every 5 s (server updates, pictures shown, how long input waits to be sent, and each stage of classic drawing, average and worst; in a tab, frames sent and their read-back time; `scripts/compare-tab.sh` uses it). `window`: window configures and the connection bar. `frames`: after a reconnect or a graphics reset, what the server draws in each of the next 40 frames (each operation with its colour) and when the held picture is released; with RemoteApp, every frame of the session. `rail`: every RemoteApp window order and channel message, the commands sent, and the pointer: entering and leaving each RemoteApp window, and motion over menus and other popups with the remote point it maps to. `cursor`: each pointer shape the server sends (its size, colour depth, and the shape drawn in characters) and shapes shown that weren't kept. `host`: in a tab or a window of the app, every message from the app but pointer motion, buffer returns and clipboard data. `vnc`: a VNC connection's sign-in, how it is encrypted, the server's desktop and screens, what the connection can do as the server says so, and the clipboard's traffic |
| `--log-level=LEVEL` | FreeRDP's log level: `trace`, `debug`, `info`, `warn`, `error`, `fatal`, `off` (FreeRDP's `WLOG_LEVEL` still works too) |
| `--log-filter=FILTER` | FreeRDP's log filter, e.g. `com.freerdp.channels.drdynvc.client:DEBUG` (or `WLOG_FILTER`) |
| `--log-file=PATH` | Write our log and FreeRDP's to this file (appended, readable only by you) instead of the terminal. Questions still come up in the terminal |
| `--list-devices` | List the monitors and USB devices the dialog's pickers offer, then exit |
| `--version` | Print the version and the FreeRDP version, then exit |
| `--help` | Show the usage |

The app and the live test runner also use switches kept out of `--help`:
- `--prompt-fd=N`: the app's socket, which the session's questions go to.
- `--host-fd=N`: the app shows the session in a tab or a window of its own, over that socket (shared-memory pictures, input, cursor, clipboard); `--host-tab` says it starts in a tab.
- `--capabilities` prints what this machine offers (GPU, decoders, compositor protocols, monitors), one line each, then exits.
- `--credentials-fd=N`: the first sign-in reads the account and password from that pipe.
- `--test-fd=IN,OUT` are the test panel's pipes.
- `--test-drop=tcp:20` cuts the connection to the server 20 s after it is up (`udp:20`: the UDP tunnel; `silent:20`: nothing comes from the server any more, and nothing says why), to test auto-reconnect. It's honoured only with `--test-fd`.
