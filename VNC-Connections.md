rustytsc connects to VNC servers too, from version 1.1.0. For now a VNC connection is made from the command line or a connection file; the connection dialog and the manager don't offer VNC yet (see the [[Roadmap]]).

## Connecting

```sh
rustytsc-session /v:vnc://host          # port 5900
rustytsc-session /v:vnc://host:5901     # another port
rustytsc-session desk.rustytsc          # a file whose address begins with vnc://
```

- The number after the colon is a port, not a display number: display `:1` is port 5901.
- In a file, write `full address:s:vnc://host:5901`, or keep a plain address and add `rustytsc protocol:s:vnc`.
- The other switches work as for RDP: `/f`, `/w:` and `/h:`, `/multimon`, `/span`, `/public`, `/prompt`. [[Command Line|Command-Line]] lists them.

## What works

- **The picture** in a window or full screen, drawn on the GPU, or on the CPU with `--renderer=shm`.
- **Size:** where the server can change its desktop's size (TigerVNC does), the desktop follows the window. Where it can't, the picture is scaled to the window.
- **Several monitors** with `/multimon`: where the server takes a layout, it gets one screen for each of your monitors. Where its screens are fixed, each of them is shown on one of your monitors. `/span` stretches one picture over all of them.
- **Keyboard:** each key arrives as what it types in your layout, dead keys and AltGr included.
- **Clipboard:** text, both ways.
- **Passwords** are kept in the keyring if you say so, for the server and its port. `rustytsc-session /v:vnc://host --forget` removes one.

VNC has no sound, drives, printers or other redirection: those settings do nothing in a VNC connection.

## Sign-in and encryption

rustytsc takes the strongest way to sign in that the server offers:

| The server offers | The session is | What you see |
|---|---|---|
| TLS with a certificate (VeNCrypt's X509 types) | Encrypted, and the server is checked | A certificate that can't be verified is shown first, as for RDP |
| RSA-AES (RealVNC) | Encrypted. With its variant that protects the sign-in alone, not encrypted | The server's key and its fingerprints, to accept or refuse |
| TLS without a certificate (TigerVNC's default, QEMU) | Encrypted, but the server isn't checked | A warning above the password: someone who takes the server's place could read and change everything |
| VNC authentication, or Apple's sign-in | Not encrypted | "Not encrypted" in the window's title and above the password |

- A server that asks for no sign-in at all is refused, unless your own file says `vnc allow none:i:1`.
- `--cert-fingerprint=sha256:...` names the certificate or key to accept, and then nobody is asked.
- [[Connection and Security|Connection-and-Security]] says how certificates are remembered.

## Settings in the file

These have no rows in the dialog yet. Write them in the file, or give one with `--set`, for example `--set "vnc view only:i:1"`.

| Line | What it does | Default |
|---|---|---|
| `rustytsc protocol:s:vnc` | The connection is a VNC one, whatever its address looks like | RDP |
| `vnc view only:i:1` | Only look: nothing you type, click or copy is sent. The title begins with "View only" | Off |
| `vnc shared:i:0` | Ask to be the only viewer. What happens to the others is the server's setting | Shared |
| `vnc allow none:i:1` | Connect to a server that asks for no sign-in. Only read from a file of your own | Off |
| `vnc quality:i:0` to `9` | Let the server send photo-like parts as JPEG, at this quality | The exact picture |
| `vnc local cursor:i:0` | The server draws its pointer into the picture | Your pointer takes the remote shape |
| `redirectclipboard:i:0` | Keep the two clipboards apart | Shared |

A file from someone else asks before it connects, as an `.rdp` file does. The only thing it can ask for is the clipboard. `rustytsc-session --check file` shows what a file would do without connecting.

## Not there yet

- VNC in the connection dialog and the manager.
- Files, pictures and formatted text in the clipboard.
- SPICE connections.
