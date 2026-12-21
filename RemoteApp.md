Remote programs in windows of their own, beside your local ones, as mstsc's RemoteApp does.

![A remote editor and its Open dialog, each in a window of its own, beside the connection manager](https://raw.githubusercontent.com/HLalumiere/rustytsc/main/docs/images/remoteapp.png)

Tested live on WSLg and on GNOME 51 with Notepad.
- `--app=PROGRAM` (or the file's `remoteapplicationprogram`) starts the program instead of the desktop. Each remote window, including ones the session didn't open, gets a Wayland window of its own; dialogs get theirs.
- Moving, resizing from edges and corners, maximizing, minimizing to the taskbar, restoring and closing work, and clicks and typing go to whichever window you pick.
- A maximized program fits inside your desktop's own bars, such as GNOME's top bar and dock: once your desktop maximizes the window, Windows is told that monitor's free area.
- Menus and dropdowns show over their window, also past its edges, with a thin border in place of Windows' shadow.
- Remote windows have a thin blue outline and a small "user @ host" label, to tell them from local ones.
- Each window takes its icon from the remote program, where the compositor can show window icons (`xdg-toplevel-icon`, KDE Plasma 6.1 and later). WSLg can't, so there they show rustytsc's. The icons were checked arriving from the host; showing them needs a check on such a desktop.
- On a screen scaled to 200 %, the windows show sharp, at the size of local ones.
- The remote desktop covers all your screens, as with mstsc, unless `/w` and `/h` are given.
- Closing the last window logs the remote session off after 2 s, so nothing stays running on the server.
- A program that hides its last window instead (to the notification area, which rustytsc doesn't show) would leave the session with no window. After 2 s rustytsc disconnects it, without logging off, and a notification says "The remote program went to the background". Connect again to get back to it, if the remote computer keeps disconnected sessions.
