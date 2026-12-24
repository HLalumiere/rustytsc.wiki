Where a running session shows, and what you can do with it.

Each connection runs in a `rustytsc-session` process of its own, as with mstsc. The app (`rustytsc`) shows it in a tab of the [[connection manager|Connection-Manager]] or in a window of its own, and answers its questions (credentials, certificates, files from elsewhere). If one session fails, the others go on.

## Where a connection opens

| Started from | Opens in |
|---|---|
| The manager: double-click, Enter or "Connect" | A tab |
| The manager: right-click › "Connect in Own Window" | A window |
| The editor's "Connect" | A window |
| The connection dialog | A window |
| An `.rdp` file you open, `rustytsc FILE`, `/v:` or `--connect` | A window, or a manager tab if [[Preferences]] › "Open connections from files in" says "A manager tab" |
| A full screen or RemoteApp connection | The session's own windows, always |

A session can move between a tab and a window at any time, without reconnecting.

## Tabs

- A tab connects in a window's mode, whatever the connection's screen settings. Resizing the manager resizes the remote desktop.
- The tab's title is the connection's name. With several remote monitors, it says which one it shows: "Name (monitor 2 of 3)".
- Choosing a tab selects its connection in the tree. Selecting a connection without a tab shows its details instead; the tabs keep running.
- The keyboard, mouse, wheel, the remote cursor and the clipboard work as in a window. The clipboard carries text, HTML, pictures and files both ways. A session in a tab behind another one is offered what you copy here once you show it.
- **The buttons at the end of the tab bar** act on the tab shown:
  - **"Move to its own window"**: the session goes on in a window the tab's size;
  - **"How the remote desktop fits the tab"**: "Resize the Remote Desktop" (the default), "Smart Sizing", or "Smart Sizing, Keep Aspect Ratio". See [[Display and Full Screen|Display-and-Full-Screen]];
  - **"Full screen (Ctrl+Alt+Enter)"**: the session's own full screen, with its connection bar. Leaving it comes back to the tab;
  - **"Previous remote monitor (Ctrl+Alt+PgUp)"** and **"Next remote monitor (Ctrl+Alt+PgDn)"**, with several remote monitors;
  - **"Send Ctrl+Alt+Del"**;
  - **Statistics** (the bars icon, Ctrl+Alt+Shift+F12): the statistics overlay.
- **A tab's ✕** disconnects its session.

**Closing the manager with tabs open** asks "Close the Connection Manager?":
- **"Move to Windows"** (the default): the sessions go on in windows of their own;
- **"Disconnect"**: their sessions end;
- **"Cancel"**.

If the app itself goes away (it crashed, or was killed), its sessions go on in windows of their own.

## Session windows

![A session window with its menu open](https://raw.githubusercontent.com/HLalumiere/rustytsc/main/docs/images/session-menu.png)

- A session window has your desktop's title bar, with minimize, maximize and close. Its title is "Name - rustytsc", or "Name (monitor 2 of 3) - rustytsc".
- It opens at the connection's size (`/w` and `/h`, or the Display page's), else 1280×800, and never larger than 90% of the screen.
- **The menu (☰, "Session menu"):**
  - **"Move to Tab"**: into the manager, which opens if needed;
  - **"Full Screen"** (Ctrl+Alt+Enter): the session's own full screen, with its connection bar. Leaving it comes back to the window;
  - **"Statistics"** (Ctrl+Alt+Shift+F12);
  - **"Resize the Remote Desktop"**, **"Smart Sizing"**, **"Smart Sizing, Keep Aspect Ratio"**;
  - **"Next Monitor"** (Ctrl+Alt+PgDn) and **"Previous Monitor"** (Ctrl+Alt+PgUp), with several remote monitors: the window shows one remote monitor at a time, and takes its size;
  - **"Send Ctrl+Alt+Del"**;
  - **"Disconnect"**.
- Closing the window disconnects its session.
- The statistics stay shown when you go to full screen and back.

A session started with `rustytsc-session` alone (not through the app) draws its own window, with the same shortcuts.

## Full screen

Full screen is the session's own, as in mstsc, whether you came from a tab or a window:
- one full-screen window on each monitor the connection uses;
- mstsc's connection bar at the top: "user @ server", pin, minimize, restore and close. It slides away when unpinned, and can be dragged sideways.

See [[Display and Full Screen|Display-and-Full-Screen]].
