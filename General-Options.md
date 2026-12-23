The **General** page holds who you connect to and as whom. It is the first page of "Show Options" in the [[connection dialog|Connection-Dialog]]. Settings marked *(advanced)* show only with "Show advanced settings".

## The computer and your account

**Computer** is the remote computer's name, such as `pc.example.com`, or its address. If it listens on a port other than the usual 3389, add the port after a colon: `pc.example.com:3390`. This is the one setting a connection must have. In the [[connection manager|Connection-Manager]], each connection has its own; a group can't give one to the connections in it.

**User name** is the account you sign in with:
- a work account: `DOMAIN\name` or `name@domain`;
- an account on that computer only: just the name.

**Domain** *(advanced)* is for a user name that doesn't say its domain. Leave it empty when the user name already does.

**Always ask for credentials** asks for your password at every connection, even when one is saved (in the keyring or in the connection manager). It is off by default: a saved password then signs in by itself.

> ⚠ With it off, anyone who can use your Linux account can open the session, because the saved password signs in without asking. Turn it on for a computer that matters, or don't save the password.

## Reaching the computer another way

All of these are *(advanced)*.

**Alternate address** connects to another address, while the certificate is still checked against the computer's real name. Use it when you reach the computer through something in between, such as a port forward. Leave it empty to connect directly.

**Port** comes from older connection files. A port written in "Computer" (`name:port`) wins over it.

**Load balancing info** is only for computers behind an RD Connection Broker: your administrator gives you the value. Leave it empty otherwise.

## The console session

Both of these are *(advanced)*.

**Connect to the console session** joins the session shown on the computer's own screen, as administrators do for maintenance. Off, you get a session of your own, as usual. The `/admin` switch does the same.

**Connect to the console (old key)** is how older connection files ask for the same thing.

## Starting a program instead of the desktop

Both of these are *(advanced)*, and do nothing for a RemoteApp connection (see [[RemoteApp Options|RemoteApp-Options]]).

**Program** starts this program instead of the remote desktop. Closing the program ends the session. Leave it empty to get the whole desktop.

**Start in** is the folder on the remote computer the program starts in. Leave it empty for the program's usual folder.

## The window

**Window title** *(advanced)* is the text in the session window's title bar. Leave it empty to show the computer's name.

## Reference

Every setting on this page, with its line in an `.rdp` file, the switch that sets it for one connection, and its default. [[Connection Options|Connection-Options]] explains the columns.

<!-- generated -->
| Setting | In a connection file | Switch | Default | Protocols |
|---|---|---|---|---|
| Protocol | `rustytsc protocol:s:TEXT` |  | RDP | RDP, VNC |
| Computer | `full address:s:TEXT` | `/v` | Empty | RDP, VNC |
| User name | `username:s:TEXT` | `--user` | Empty | RDP, VNC |
| Domain *(advanced)* | `domain:s:TEXT` | `--domain` | Empty | RDP |
| Always ask for credentials | `prompt for credentials:i:1` | `/prompt` | Off | RDP, VNC |
| Alternate address *(advanced)* | `alternate full address:s:TEXT` |  | Empty | RDP |
| Port *(advanced)* | `server port:i:N` |  | 3389 | RDP |
| Load balancing info *(advanced)* | `loadbalanceinfo:s:TEXT` |  | Empty | RDP |
| Connect to the console session *(advanced)* | `administrative session:i:1` | `/admin` | Off | RDP |
| Connect to the console (old key) *(advanced)* | `connect to console:i:1` |  | Off | RDP |
| View only | `vnc view only:i:1` |  | Off | VNC |
| Leave other viewers connected | `vnc shared:i:1` |  | On | VNC |
| Program *(advanced)* | `alternate shell:s:TEXT` |  | Empty | RDP |
| Start in *(advanced)* | `shell working directory:s:TEXT` |  | Empty | RDP |
| Window title *(advanced)* | `rustytsc title:s:TEXT` | `--title` | Empty | RDP, VNC |
<!-- /generated -->

---

[[All options|Connection-Options]] · [[Display Options|Display-Options]] →
