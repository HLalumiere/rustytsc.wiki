Your first connection, then a place to keep the others.

## Connect once

1. Start **rustytsc Remote Desktop** from your desktop's menu, or type `rustytsc` in a terminal. The [[connection dialog|Connection-Dialog]] opens.
2. Type the remote computer's name in "Computer" and your account in "User name" (`DOMAIN\name` or `name@domain` work too), then press "Connect".
3. The "Enter your credentials" dialog asks for the password. Tick "Remember me" to keep it in your desktop keyring: next time, rustytsc signs in without asking.
4. The first time, the "Unverified certificate" dialog shows the computer's certificate. Check its SHA-256 if you can, then answer "Yes". Tick "Don't ask me again for connections to this computer" to trust it from now on.
5. The remote desktop opens in a window of its own. Ctrl+Alt+Enter switches to full screen and back.

The dialog keeps the last ten computers you connected to, each with its user name: the clock button at the end of "Computer" lists them. "Show Options" holds every setting mstsc has, and more.

## Keep your connections

The [[connection manager|Connection-Manager]] keeps your connections in groups, in an encrypted directory. To start it:
- press "Connections…" in the dialog, or run `rustytsc --manager`;
- add a connection with "+" › "New Connection", or keep the dialog's current one with ☰ › "Save to Directory";
- or bring your `.rdp` files: ☰ › "Import a Folder…" turns a folder of them into a group, its subfolders into groups inside it.

The directory is encrypted with a key kept in your desktop keyring (GNOME Keyring, KWallet, KeePassXC or any other Secret Service). Without a keyring, rustytsc asks for a password instead.

In the manager, a double-click connects in a tab. Right-click › "Connect in Own Window" opens a window instead.

To have plain `rustytsc` open the manager rather than the dialog, set ☰ › "Preferences…" › "Start with" to "Connection manager".

To connect to a VNC server instead, type `vnc://host` in "Computer", or choose "VNC" in "Show Options" › "Protocol": see [[VNC Connections|VNC-Connections]].

## Open `.rdp` files

Double-click an `.rdp` file in your file manager, or run `rustytsc work.rdp`: it connects at once.

A file rustytsc didn't save itself asks first, as mstsc does. The "Connect to …?" dialog shows where the file connects. Its redirections (drives, USB devices, the clipboard, and so on) stay off unless you switch them on there. See [[Connection and Security|Connection-and-Security]].

## Next

- [[Tabs and Windows|Tabs-and-Windows]]: what you can do with a running session.
- [[Display and Full Screen|Display-and-Full-Screen]]: several monitors, scaling.
- [[Redirection]]: sharing drives, printers, sound and USB devices.
- [[Troubleshooting]]: when it doesn't connect.
