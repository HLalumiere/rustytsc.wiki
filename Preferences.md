The app's own settings: ☰ › "Preferences…", in the connection dialog and in the manager. Changes apply at once. They are kept in `~/.config/rustytsc/app.toml`.

The settings of each connection are elsewhere: in the [[connection dialog|Connection-Dialog]], or in the [[connection manager|Connection-Manager]] for saved connections. [[Connection Options|Connection-Options]] describes them.

![Preferences, over the connection manager](https://raw.githubusercontent.com/HLalumiere/rustytsc/main/docs/images/preferences.png)

## Starting

**"Start with":** what plain `rustytsc` opens, with no file or switches.
- "Connection dialog" (the default)
- "Connection manager"

## Connections

**"Open connections from files in":** where a connection opens when it comes from a connection file you open, `rustytsc FILE`, `/v:` or `--connect`.
- "Their own window" (the default)
- "A manager tab"

Full screen and RemoteApp connections always use the session's own windows. See [[Tabs and Windows|Tabs-and-Windows]].

## Windows

**"Minimize to the notification area":** the manager and the connection dialogs go to the notification area when you minimize them. Off by default.
- Clicking the icon there brings all of them back, and the icon goes.
- Session windows always minimize as other windows do.
- It needs a notification area that takes StatusNotifierItem icons: KDE Plasma, most panels, and GNOME with the AppIndicator extension. Where there is none, as on WSLg or GNOME without the extension, the switch is greyed and its tooltip says why.

## Connections directory

**"Password":** a password for the [[connections directory|Connection-Manager]], beside the desktop keyring.
- The row says whether the directory has one: "Set", or "None: the desktop keyring opens it".
- **"Set…"** or **"Change…"** asks for it twice.
- **"Remove"** leaves only the keyring to open the directory. It shows only when the keyring can open it.
- Where there is no keyring, the directory always has a password.

**"Lock it after":** lock the directory when rustytsc's windows haven't been used for this long: "Never" (the default), 5, 10, 15 or 30 minutes, or 1 hour.
- A key, a click, a scroll or a pointer move in any of rustytsc's windows counts as use, tabs and session windows included.
- It doesn't lock while an entry is being edited.
- It needs a directory password, and is greyed without one.

Locked, the directory forgets its contents until its password is typed again, even where the keyring would open it. Connected sessions stay connected. ☰ › "Lock Directory" in the manager locks it at once.

## Appearance

☰ › "Appearance", in the dialog and the manager: "Follow the system" (the default), "Light" or "Dark", for all of rustytsc's windows. It is kept in `~/.config/rustytsc/appearance`. On WSL, "Follow the system" follows Windows' app mode.

## Files

Everything rustytsc keeps for you:

| Where | What |
|---|---|
| `~/.config/rustytsc/app.toml` | These preferences |
| `~/.config/rustytsc/appearance` | Light, dark or the system's |
| `~/.config/rustytsc/Default.rdp` | The connection dialog's last settings |
| `~/.config/rustytsc/recent` | The last ten computers, with their user names |
| `~/.config/rustytsc/saved-files` | The `.rdp` files rustytsc saved, with their SHA-256, so they open without the question |
| `~/.config/rustytsc/consent` | "Don't ask me again for connections to this computer" answers |
| `~/.config/rustytsc/mastodon-server` | Your Mastodon server, for the share button |
| `~/.local/share/rustytsc/connections.rtd` | The connections directory (encrypted), and its backups `.1` to `.5` |
| `~/.local/state/rustytsc/logs` | One log per session, the newest 30 |
| The desktop keyring | Saved credentials, and the directory's key |

`~/.config`, `~/.local/share` and `~/.local/state` stand for `$XDG_CONFIG_HOME`, `$XDG_DATA_HOME` and `$XDG_STATE_HOME` when those are set. The Flatpak sets them, so there the files are under `~/.var/app/io.github.hlalumiere.rustytsc/`: the settings in `config/rustytsc/`, for example.