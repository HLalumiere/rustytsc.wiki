rustytsc connects to VNC servers too: from the connection dialog, the connection manager, a file or the command line. A VNC connection uses the same windows, tabs, full screen and monitors as an RDP one; only what the protocol itself has differs.

## Connecting

- **In the dialog:** choose "VNC" in "Protocol", left of "Computer", or type `vnc://host` in "Computer", which chooses it for you. "Show Options" then shows the settings VNC has.
- **In the manager:** a connection's editor has the same "Protocol" box; a group's has it as a row of the General page. VNC connections have a "VNC" label in the tree. See [[Connection Manager|Connection-Manager]].
- **From the command line:**

```sh
rustytsc vnc://host            # port 5900
rustytsc vnc://host:5901       # another port
rustytsc desk.rustytsc         # a connection file
rustytsc desk.vnc              # a VNC viewer's file, or a Remmina profile
```

- The number after the colon is a port, not a display number: display `:1` is port 5901.
- A desktop that opens `vnc://` links can open them with rustytsc: its desktop entry takes them.
- **A link asks first.** `rustytsc vnc://host` is what a link on a web page or in a document starts, so it is treated as a file from someone else: "Connect to …?" shows the computer, the clipboard stays off unless you switch it on there, and the dialog's last settings aren't used. `rustytsc /v:vnc://host` is your own command: it connects with the dialog's last settings and asks nothing.
- The other switches work as for RDP: `/f`, `/w:` and `/h:`, `/multimon`, `/span`, `/public`, `/prompt`. [[Command Line|Command-Line]] lists them.

## What works

- **The picture** in a window, a tab or full screen, drawn on the GPU, or on the CPU with `--renderer=shm`. JPEG pictures are finished on the GPU: it fills in their colours and converts them.
- **H.264:** a server that sends its picture as H.264 video (wayvnc can) is decoded by the same decoders as RDP's video: VA-API or NVDEC where the GPU has them, software otherwise. It is asked for after the exact encodings; choose "H.264" under "Encoding" to ask for it first, which wayvnc needs (and start wayvnc with `--gpu`).
- **Size:** where the server can change its desktop's size (TigerVNC does), the desktop follows the window. Where it can't, the picture is scaled to the window; enlarged, it stays sharp, with no blur over the letters.
- **Several monitors** with "Use all my monitors" (`/multimon`): where the server takes a layout, it gets one screen for each of your monitors. Where its screens are fixed, each of them is shown on one of your monitors. `/span` stretches one picture over all of them.
- **A virtual machine's several screens:** QEMU shows each screen of a machine on a port of its own (`-vnc …,head=1`). Type the other ports under "Ports of the computer's other screens" (Display, with the advanced settings shown), and one session shows them as one desktop, side by side, with one pointer and one keyboard: a window can be dragged from one screen to the next. With "Use all my monitors" each screen fills one of your monitors.
  - The screens stand from left to right in the order of their ports, the address's own first.
  - The pointer is sent the way a machine with one tablet reads it, as a place in the whole desktop. It then moves in steps of as many pixels as there are screens (two, with two).
  - A machine set up with a tablet for each screen (`-device usb-tablet,display=video0,head=1` for the second, and a system told to keep each tablet to its screen) gets the pointer exactly with "A pointer device for each screen".
  - The other screens sign in with the first one's password, with nobody asked; a screen with another password asks for it, naming its port.
  - The clipboard and the sound are the first screen's connection's. The screens keep the sizes the machine's system gives them.
  - Checked against QEMU 8.2, down to the device the machine's system reads; not yet with a desktop on two screens.
- **Pace:** a server that can send its updates as they come (TigerVNC can) does, with no request for each, so a slow link doesn't add its delay to every frame. It is held to what your screen shows, and sends nothing while the window is minimized or its tab isn't shown. Other servers are asked for each update when the one before is on screen.
- **Quality:** with "Picture quality" on "Automatic" (the default), every picture is exact while it arrives in time. On a slow connection the photo-like parts come as JPEG, of a lower quality the slower it is, and better again when there is time for it. Text stays sharp where the server keeps it so (TigerVNC does). "Exact" and a JPEG quality of your own stay as chosen.
- **A still picture is exact:** what came as JPEG is asked for again once nothing has moved for half a second, and shown as the server has it: no blocks or smeared letters stay on a picture you are reading. It comes a part at a time, each as much as the connection carries in a fifth of a second, so a key or a click doesn't wait behind it; when something moves again, the rest waits. "Make a still picture exact" (Experience, with the advanced settings shown) turns it off, which saves data on a metered connection. A picture sent as H.264 is left as it came.
- **A connection that drops:** when nothing comes from the server for three seconds, it is asked for a sign of life (where it can give one: TigerVNC can); after six more of nothing the connection is taken as dead. With "Reconnect if the connection is dropped" on (the default), the session then connects again by itself: at once, then every three seconds, up to "Reconnect attempts" times (20). A notice over the desktop shows each attempt, and closing the window stops it. It signs in again without asking: a session keeps no password itself, the desktop keyring holds it for as long as the session runs (see [[Connection and Security|Connection-and-Security]]). The desktop is the one you left. What you type while it is away is not sent later. A session the server itself ends (you logged out there, the server was stopped, another viewer took your place) is not brought back.
  - A server that takes the connection and says nothing is given up after 30 seconds; one that stops during the sign-in, after 3 minutes (time for someone there to accept you).
  - Reconnection attempts are counted anew only once the session is back with a picture and has lasted three seconds.
- **Measured beside other viewers:** less processor time than TigerVNC's viewer, remote-viewer and Remmina for a film and for scrolling text, and a picture that keeps moving on a slow link. The figures and how they were taken are on [[Graphics and Performance|Graphics-and-Performance]].
- **Statistics** (☰ › Statistics): what the picture comes as (with the JPEG quality asked for), how much, the link's speed as the updates showed it, and the round trip to the server where it can be measured (TigerVNC).
- **Keyboard:** each key arrives as what it types in your layout, dead keys and AltGr included.
- **Mouse:** the three buttons and the wheel, both ways. The "back" and "forward" buttons work where the server takes them (TigerVNC from 1.15 on; older ones take seven buttons, and neither arrives). A virtual machine whose mouse is not a tablet (QEMU, Proxmox) is told how far the pointer moved, not where it is: its pointer follows yours only roughly, until you lock yours to it with Ctrl+Alt+M (again to release it; in a session's own window, not in the app's tabs and windows yet). The session's log says when the remote computer has such a mouse.
- **Clipboard:** text, both ways. Where the server has the Extended Clipboard and takes them, pictures and formatted text (HTML, RTF) too; TigerVNC's server takes text only. Pictures have been checked against our own test server, not a real one yet.
  - Copied text over 1 MB isn't sent to a server without the Extended Clipboard; the session's output says so.
  - A paste the server doesn't answer is given up after a minute, or when the server's clipboard changes.
- **Sound** from a server that sends it, which is a virtual machine's display: QEMU's, and so Proxmox's. It plays here as RDP's sound does, with the same "Audio" line in the statistics, when "Remote audio playback" is "Play on this computer" (the default). The virtual machine needs a sound card, and its display an audio backend (QEMU's `-audiodev`, named by `audiodev=` in `-vnc`). Other VNC servers have no sound to send. This is written to QEMU's source and checked against our own test server; it hasn't been tried against a QEMU yet.
- **Passwords:** the app asks for the server's password (and a user name, where the server has accounts). It is kept in the keyring if you say so, for the server and its port, or with the connection in the manager. `rustytsc-session /v:vnc://host --forget` removes the keyring's.

VNC has no microphone, drives, printers or other redirection, no RD Gateway and no RemoteApp: the dialog doesn't show those settings for a VNC connection.

## Sign-in and encryption

rustytsc takes the strongest way to sign in that the server offers:

| The server offers | The session is | What you see |
|---|---|---|
| TLS with a certificate (VeNCrypt's X509 types) | Encrypted, and the server is checked | A certificate that can't be verified is shown first, as for RDP |
| RSA-AES (RealVNC) | Encrypted. With its variant that protects the sign-in alone, not encrypted | The server's key and its fingerprints, to accept or refuse |
| TLS without a certificate (TigerVNC's default, QEMU) | Encrypted, but the server isn't checked | A warning above the password: someone who takes the server's place could read and change everything |
| VNC authentication, or Apple's sign-in | Not encrypted | A warning above the password, and "Not encrypted" where the window's title starts; a tab has a warning sign instead |

- **"Encryption"** (Security page) says what you accept: "Use it when the server has it" (the default), "Require it", or "Require it, with a server that shows who it is". With the last two, a server that can't do it isn't connected to.
- **Saved passwords:** A password saved in the keyring or in your connections directory goes to a VNC server that isn't encrypted, or doesn't show who it is, only once you accept that for this server. Choose "Don't ask me again for connections to this computer" to be asked only once, unless the server later offers less protection. Having the password remembered doesn't accept this: the next connection asks before it sends it. Passwords saved before 1.5.0 are asked about once.
- **A server that changes:** one known by its certificate or key that later shows the other kind, or neither, is asked about, with a warning. With `--cert-fingerprint` it is refused.
- A server that asks for no sign-in at all is refused, unless "Connect to a server that asks for no sign-in" is on. A file from someone else can't turn it on.
- `--cert-fingerprint=sha256:...` names the certificate or key to accept, and then nobody is asked.
- [[Connection and Security|Connection-and-Security]] says how certificates are remembered.

## Settings

Each has a row in the dialog when the protocol is VNC, with a tooltip that says more. In a file they are these lines; `--set` gives one on the command line, for example `--set "vnc view only:i:1"`.

| Row | Line | What it does | Default |
|---|---|---|---|
| "Protocol" | `rustytsc protocol:s:vnc` | The connection is a VNC one | RDP |
| "View only" | `vnc view only:i:1` | Only look: nothing you type, click or copy is sent. The title begins with "View only" | Off |
| "Leave other viewers connected" | `vnc shared:i:0` | Off: ask to be the only viewer. What happens to the others is the server's setting | On |
| "Picture quality" | `vnc quality:i:0` to `11` | `11`, "Automatic": the exact picture while it arrives in time, JPEG on a slow connection. `10`, "Exact": always the exact picture. `0` to `9`: photo-like parts come as JPEG, at this quality: less bandwidth, less detail | Automatic |
| "Make a still picture exact" (advanced) | `vnc repair:i:0` | Off: what came as JPEG stays as it came until that part of the desktop changes | On |
| "Draw the pointer on this computer" | `vnc local cursor:i:0` | Off: the server draws its pointer into the picture | On |
| "Compression" (advanced) | `vnc compression:i:0` to `9` | How hard the server packs what it sends. `10`: the server decides | The server's own |
| "Encoding" (advanced) | `vnc encoding:s:tight`, `zrle`, `hextile`, `raw` or `h264` | The way of sending the picture that is asked for first. "H.264" is video: less bandwidth for moving pictures, and not exact | Automatic |
| "Encryption" | `vnc security:i:1` or `2` | Require encryption (1), and a server that shows who it is (2) | Use it when the server has it |
| "Connect to a server that asks for no sign-in" | `vnc allow none:i:1` | Connect to a server without a password. Only from your own settings | Off |
| "Ports of the computer's other screens" (advanced) | `vnc heads:s:5901, 5902` | A virtual machine's other screens, each on a port of its own, shown with the first as one desktop. Only from your own settings | None |
| "A pointer device for each screen" (advanced) | `vnc heads tablets:i:1` | The machine has a tablet for each screen: the pointer is sent through the screen it is over | Off |
| "Clipboard" | `redirectclipboard:i:0` | Keep the two clipboards apart | Shared |
| "Remote audio playback" | `audiomode:i:1` or `2` | Don't ask the server for its sound. (Both do the same here: what the server plays on its own machine isn't ours to say) | Play on this computer |
| "Audio buffer" (advanced) | `rustytsc audio latency:i:N` | The most sound held back so that short breaks don't cut it, 20 to 1000 ms | 150 |
| "Sound delay" (advanced) | `rustytsc audio delay:i:N` | Hold the sound back at least this long, 0 to 1000 ms | 0 |
| "Reconnect if the connection is dropped" | `autoreconnection enabled:i:0` | Off: the session ends when its connection drops | On |
| "Reconnect attempts" (advanced) | `autoreconnect max retries:i:N` | How many times to try, 1 to 1000 | 20 |

The settings VNC shares with RDP (the window's size, full screen, the monitors, the keyboard's shortcuts, the connection bar) are the same rows and lines as for RDP. The [[options pages|General-Options]] list every setting with the protocols it is for.

## Files

- **`.rustytsc`** is rustytsc's own connection file for what isn't RDP: the same lines as an `.rdp` file, in a file mstsc won't try to open. "Save As…" writes one for a VNC connection, and refuses the name `.rdp` for it.
- A file from someone else asks before it connects, as an `.rdp` file does. The only thing it can ask for is the clipboard. `rustytsc-session --check file` shows what a file would do without connecting.
- **Other programs' files:** "Open…", the manager's imports, `rustytsc --import` and `rustytsc FILE` read a VNC viewer's `.vnc` file (TigerVNC's and RealVNC's, and the like) and a Remmina profile (`.remmina`, RDP or VNC).
  - They bring the computer, the user name and what rustytsc has a setting for: view only, shared, quality, compression, encoding, full screen, the clipboard; for a Remmina RDP profile, the size, the gateway, sound, the microphone, printers, smart cards, the monitors, the console and the start program too.
  - They never bring a password, and never "ignore the certificate". What was left out is said when the file opens, and written in the connection's notes when it is imported.
  - The file itself is never changed: opened in the dialog it is a new connection, saved as `.rustytsc` or `.rdp`.

## Which servers

- **Tested on every change:** TigerVNC (Xvnc) and x11vnc, with every way to sign in that TigerVNC has.
- **Built for, not tested yet:** macOS Screen Sharing (the Mac account's name and password), RealVNC Server (its RSA-AES encryption), TightVNC and UltraVNC on Windows (UltraVNC's MS-Logon too), GNOME Remote Desktop, QEMU's display and Proxmox consoles (keys by scancode, so the guest's own layout decides what a key types).
- If one of these misbehaves, a report with the log of `rustytsc-session FILE --debug=vnc` says what the server offered and what was chosen. The log holds the server's address: remove it first.
- A QEMU display without a password needs "Connect to a server that asks for no sign-in".

## Not there yet

- Files in the clipboard.
- SPICE connections.
