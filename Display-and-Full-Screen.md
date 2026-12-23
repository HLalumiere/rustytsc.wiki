How a session fills your screens: in a window, in full screen, on one monitor or several, and at any scale.

<p>
  <img src="https://raw.githubusercontent.com/HLalumiere/rustytsc/main/docs/images/window.png" width="49%" alt="A session in a window of its own">
  <img src="https://raw.githubusercontent.com/HLalumiere/rustytsc/main/docs/images/fullscreen.png" width="49%" alt="Full screen, with the connection bar">
</p>

- **Windowed** sessions with standard borders and title bar. The compositor draws them where it can; otherwise we draw them, GNOME style.
- **Fullscreen** with mstsc's connection bar:
  - "user @ server";
  - pin, minimize, restore and close;
  - it slides away when unpinned, and can be dragged sideways.
- **Ctrl+Alt+Enter** toggles fullscreen; the window comes back where the compositor places new windows.
- **Dynamic resolution:** the remote desktop follows the window's size, in device pixels, without reconnecting.
- **Smart sizing:** the desktop is scaled to the window on the GPU. Enlarged, it stays sharp: each pixel drawn is the average of the desktop's pixels under it, so letters keep their edges (exact copies at two and three times the size). Made smaller, it is smoothed (trilinear), so text stays readable.
- **Multi-monitor fullscreen like mstsc:**
  - one fullscreen window per selected monitor;
  - the layout goes to the server, so Windows sees separate screens (`use multimon`, `selectedmonitors`);
  - or one stretched desktop (`span monitors`);
  - `/l` lists the monitor IDs.
- **Windowed multi-monitor:** one remote monitor at a time, switched with Ctrl+Alt+PgUp/PgDn.
- **Monitor hotplug:** plugging in, removing or changing a monitor updates the remote layout live.
- **Statistics overlay (Ctrl+Alt+Shift+F12):** renderer, codec, decode path, queued frames, update and present rates, graphics bitrate (whatever the transport) and TCP bitrate, round-trip time, transport (TCP or TCP + UDP), audio (format, buffer, drift, underruns), desktop and window size.

## Scaling

- **Sharp on scaled screens:** the remote desktop is drawn 1:1 with your screen's pixels, at 200% or at a fractional scale such as 125%, so it is never blurred.
- **The same size as local text:** Windows gets each monitor's scale, so its text and icons look as large as your own programs'. To choose another scale, set "Scale" and "Device scale" on the Display page (advanced settings; `desktopscalefactor` and `devicescalefactor`). 0 follows this computer's.
- **Moving between screens:** a window moved to a screen with another scale keeps the remote desktop 1:1 there.
- **Fitting a tab or a window:** the session window's menu, or the tab bar's scaling button, offers three ways:
  - **"Resize the Remote Desktop"** (the default): the remote desktop takes the tab's or the window's size, without reconnecting;
  - **"Smart Sizing"**: the remote desktop keeps its size and is scaled to fit, on the GPU;
  - **"Smart Sizing, Keep Aspect Ratio"**: the same, without stretching it.
