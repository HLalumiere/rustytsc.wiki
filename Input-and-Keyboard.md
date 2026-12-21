Keyboard, mouse and cursors, and the shortcuts rustytsc keeps for itself.

- **Keyboard input** follows the **remote** session's language and layout, as mstsc does. Lock keys are synchronized, and input methods fall back to Unicode.
- **Mouse:** all five buttons, plus high-resolution and horizontal wheels.
- **Server cursors**, including hidden cursors. When Windows offers it, they come on the mouse cursor channel (MS-RDPEMSC, which FreeRDP has no client for), so they can travel over UDP with the rest of the session. `RUSTYTSC_MOUSE_CURSOR_CHANNEL=0` keeps them on the main channel.
- **Classic text cursors** (Windows' I-beam made of inverted pixels) show as a solid black I-beam with a white edge, visible on any background, where FreeRDP draws a dotted line.
- **One design for every desktop:** WSLg's quirks are worked around only where they can't be the same everywhere (the app id it matches, RemoteApp cursor scaling and menus, the window shadow), recognised by its Wayland socket; the rest (dropping hidden popups, hiding the pointer with one transparent pixel, waiting for the screens to settle) is what every desktop gets.
- Checked on GNOME 51 (WSLg can't do these):
  - **Shortcut capture** (`keyboardhook`: Alt+Tab and the Windows key go to the remote session, in full screen and, with `keyboardhook:i:1`, in the app's tabs and windows);
  - **Relative mouse mode** (Ctrl+Alt+M) for games and 3D programs.

## Keyboard shortcuts

| Keys | What they do |
|---|---|
| Ctrl+Alt+Enter | Toggle fullscreen |
| Ctrl+Alt+Shift+F12 | Show or hide the statistics overlay |
| Ctrl+Alt+PgUp / PgDn | Windowed multi-monitor: show the previous or next remote monitor |
| Ctrl+Alt+M | Lock the pointer for relative mouse input, and release it |

They work in tabs and the app's windows too, except Ctrl+Alt+M. The app's windows and the tab bar also have buttons for full screen, statistics, monitors and Ctrl+Alt+Del.

Statistics takes Shift too: on a Linux desktop, Ctrl+Alt+F1 to F12 switch to a text console, so Statistics is Ctrl+Alt+Shift+F12.
