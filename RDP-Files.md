rustytsc reads and writes standard `.rdp` files, the same files mstsc uses.

- **`.rdp` files:** reads and writes standard files (UTF-16 or UTF-8) and keeps settings it doesn't know.
- **Every setting in one catalog** (`rdpfile::catalog`): each `.rdp` key mstsc and FreeRDP read, with its default, page, label and switch, plus `rustytsc ...` keys for what `.rdp` files have no key for: proxy, TLS versions and security level, Kerberos, keyboard layout and type, GFX codecs, frames in flight, timeouts and keepalive, the gateway's transports, the client name, and the session's own options. A file from elsewhere can't set the ones that could weaken security or touch local files (a proxy, accepted certificates, protocols, Kerberos files, logs): they're dropped, as are its redirections unless you allow them. A test keeps the catalog complete against FreeRDP's own parser and checks each default against FreeRDP's.
- **Editing in place:** the connection dialog's Open, Save and Save As edit the file itself, so every setting it doesn't show is kept. Editing a signed file drops its signature, as mstsc does.
- **Files from elsewhere** ask before they connect, and **signed files** are checked as mstsc checks them: see [[Connection and Security|Connection-and-Security]].
- **Switches** can override any setting for one connection: see [[Command Line|Command-Line]], "The connection file".
- **Into the manager:** `.rdp` files and folders of them import into the connection manager, and any connection saves back out as an `.rdp` file: see [[Connection Manager|Connection-Manager]].
