Every setting a connection can have. The same settings appear in three places:
- the pages of "Show Options" in the [[connection dialog|Connection-Dialog]];
- the lines of an `.rdp` file (see [[RDP Files|RDP-Files]]);
- the switches of the [[command line|Command-Line]], which set them for one connection.

These pages follow the dialog's pages, in its order. Each page describes its settings by the names the dialog shows.

**Finding a setting in the dialog:**
- **"Search all settings"** looks through every setting, advanced ones included. Each result says which page and section it is in.
- **"Show advanced settings"** shows the less common settings, marked *(advanced)* on these pages. The Security, Network, Graphics and Diagnostics pages hold only advanced settings, so they show only with it.

## The pages

| Page | What it covers |
|---|---|
| [[General Options|General-Options]] | The computer and your account, other ways to reach the computer, the console session, and a program to start instead of the desktop. |
| [[Display Options|Display-Options]] | Full screen or a window, monitors, resizing and scaling, colours, and the connection bar. |
| [[Local Resources Options|Local-Resources-Options]] | Sound, the keyboard, and what the remote computer may use from yours: printers, the clipboard, drives, smart cards, cameras, USB devices and more. |
| [[Experience Options|Experience-Options]] | Speed and visual effects, caching and compression, and reconnecting after the connection drops. |
| [[Advanced Options|Advanced-Options]] | What to do when the remote computer's identity can't be checked, and Kerberos sign-in. |
| [[RD Gateway Options|RD-Gateway-Options]] | Reaching the computer through an RD Gateway, signing in to it, and how it is reached. |
| [[RemoteApp Options|RemoteApp-Options]] | Running one remote program in its own window instead of the whole desktop. |
| [[Security Options|Security-Options]] | How you sign in, and which security protocols and TLS versions are allowed. |
| [[Network Options|Network-Options]] | UDP or TCP only, timeouts, noticing a lost connection, a proxy, and the name the remote computer sees for yours. |
| [[Graphics Options|Graphics-Options]] | How the picture is drawn and decoded, and which picture formats are accepted. For tuning and troubleshooting. |
| [[Diagnostics Options|Diagnostics-Options]] | Extra detail in the log, for reporting a problem. |

## The reference tables

Each page ends with a table of its settings. The columns are:
- **Setting:** the setting's name, as the dialog shows it. "(advanced)" means it shows only with "Show advanced settings".
- **In an `.rdp` file:** the line that sets it. In the line, `i` means the value is a number and `s` means it is text. `N`, `TEXT` and `PATH` stand for the value you give.
  - Keys that start with `rustytsc` are rustytsc's own. mstsc ignores them, and rustytsc keeps them when it saves the file.
- **Switch:** the command-line switch that sets it for one connection (see [[Command Line|Command-Line]]). Any setting can also be set with `--set="key:type:value"`, written as its `.rdp` line.
- **Default:** what applies when nothing sets it.

**Files rustytsc didn't save:** some settings are dropped from them, because they could weaken security or touch your files. Each page says which. [[Connection and Security|Connection-and-Security]] says more about these files.

**Groups:** in the [[connection manager|Connection-Manager]], a group can give its settings to the connections in it. The computer and a few other settings can't be given this way: each connection has its own.

**Settings rustytsc doesn't act on:** some `.rdp` keys are read and kept, but do nothing in rustytsc. [[Unsupported Options|Unsupported-Options]] lists them.

---

[[General Options|General-Options]] →
