mstsc's "Remote Desktop Connection" dialog, with every setting rustytsc knows.

<p>
  <img src="https://raw.githubusercontent.com/HLalumiere/rustytsc/main/docs/images/dialog.png" width="40%" alt="The connection dialog">
  <img src="https://raw.githubusercontent.com/HLalumiere/rustytsc/main/docs/images/dialog-display.png" width="56%" alt="Show Options, on the Display page">
</p>

## The compact dialog

- **"Protocol":** how the remote computer is reached, "RDP" or "VNC", in a box of its own left of "Computer".
  - "Show Options" then shows the settings the chosen protocol has. A page with nothing for it is hidden: for VNC, RD Gateway, RemoteApp and Network.
  - Changing it loses nothing: the other protocol's settings are kept, and are there again when you go back.
  - See [[VNC Connections|VNC-Connections]] for VNC's own settings.
- **"Computer":** the remote computer, with a port if it isn't the protocol's usual one (`host:port`; 3389 for RDP, 5900 for VNC).
  - `vnc://host` typed here chooses VNC in "Protocol" and leaves the computer's name.
  - The clock button at its end ("Recent computers") lists the last ten computers, each with its user name. Picking one fills "Computer"; a VNC one is listed as `vnc://host` and chooses VNC too.
  - The list is kept in `~/.config/rustytsc/recent`. Connecting from the dialog, `rustytsc file.rdp` and `rustytsc /v:host` all add to it. A computer from a link, or from a file rustytsc didn't save, is added once it is connected.
- **"User name":** until you type in it, it shows the user you last used on that computer.
- **"Connect"**, or Enter in either field, connects. With no computer, the dialog says "Enter the name of the remote computer."
- **"Show Options"** opens every setting ("Hide Options" closes them).
- **"Connections…"** opens the [[connection manager|Connection-Manager]] in the dialog's place. The dialog comes back when you close the manager. If you opened a second dialog meanwhile and chose "Connections…" there too, only the first comes back.

The compact dialog has a fixed size, as mstsc's does. With the options open, the window can be resized: it grows so the page list shows whole, within the screen. Once you size it by hand, it keeps that size.

## Show Options

The settings are on eleven pages, listed down the side:
- mstsc's own: General, Display, Local Resources, Experience and Advanced;
- then RD Gateway, RemoteApp, Security, Network, Graphics and Diagnostics.

[[Connection Options|Connection-Options]] describes every setting, page by page.

The pages are those of the protocol chosen in "Protocol", beside "Computer". A group's editor in the [[connection manager|Connection-Manager]] has no "Computer": there "Protocol" is a row of the General page, under "Logon settings".

<p>
  <img src="https://raw.githubusercontent.com/HLalumiere/rustytsc/main/docs/images/dialog-search.png" width="49%" alt="Search all settings: every audio setting, each with its page and section">
  <img src="https://raw.githubusercontent.com/HLalumiere/rustytsc/main/docs/images/dialog-drives.png" width="49%" alt="The Drives picker: All drives, Drives I connect later, Add Folder">
</p>

**Finding a setting:**
- **"Search all settings"** looks through every setting, advanced ones included: its name, its help, its `.rdp` key, its switch and its choices. Every word you type must match. Each result says where the setting lives ("Page › Section").
- **"Show advanced settings"** shows the less common settings. Pages with none left to show are hidden.

**Each setting:**
- Its help is under its name. Hover the name for more: what each choice does, and the risk, for a setting that affects security.
- **⚠** marks a setting that can weaken security. Its tooltip says how.
- **Greyed out:** the setting has no effect with the others as they are. The tooltip says what it needs ("Only when …").
- **The undo arrow:** shows while the value differs from the default, and puts the default back.

**Pickers:** the "Choose…" buttons on three rows list what this computer has. Each picker ends with "Cancel" and "Apply".
- **Drives:**
  - "All drives": your home folder and removable media;
  - "Drives I connect later": removable media plugged in while connected;
  - your own folders, added with "Add Folder…".
- **USB devices:**
  - "All USB devices": every device except keyboards, mice, storage, audio and smart cards, which have redirections of their own;
  - or single devices. A device used here, such as your keyboard, stays here unless you tick it.
  - A device ticked earlier but unplugged now shows as "Not plugged in".
- **Monitors:** the monitors the remote desktop uses in full screen. None ticked means all of them. Ticking any turns on "use multimon".

## The menu (☰)

- **"Open…"** opens a connection file in the dialog, to edit or connect: an `.rdp` file or a `.rustytsc` file.
  - A VNC viewer's `.vnc` file and a Remmina profile (`.remmina`) open as a new connection with what rustytsc reads of them. A message says what was left out (their passwords, always). Their file is never changed: "Save" asks for a new name.
- **"Save"** writes the settings back to the file you opened. With no file open, it asks where, as "Save As…" does.
- **"Save As…"** saves an `.rdp` file, named after the computer by default. A connection that isn't RDP is saved as a `.rustytsc` file instead: the same lines, in a file mstsc won't try to open.
  - The dialog edits the file in place, so every setting it doesn't show is kept.
  - Editing a signed file drops its signature, as mstsc does.
  - A file rustytsc saved opens later without the "Connect to …?" question. Its path and SHA-256 are kept in `~/.config/rustytsc/saved-files`.
- **"Save to Directory"** adds the dialog's connection to the [[connection manager|Connection-Manager]].
  - It goes in at the top, named after the computer, with the user name but no password.
  - The manager then opens on it.
  - Settings from a file rustytsc didn't save keep their protections there: the connection gets accounts of its own and never signs in with the directory's saved accounts.
- **"Trust These Settings…"** (only for settings from a file rustytsc didn't save, or a `Default.rdp` written by something else): stops Connect asking about them.
  - When the dialog opens such settings, a banner under the title says why Connect asks; its **Trust…** button does the same as this menu item. It goes once the settings are trusted.
  - It always asks first, "Trust these settings?", saying what the settings ask for access to. "Trust and Allow" keeps that access on; "Trust Without Access" turns it off; "Cancel" changes nothing.
  - The answer is kept with the file (in `saved-files`) and holds when it is opened again.
  - Saved to the directory afterwards, the settings still get accounts of their own.
- **"Connection Manager"** opens the manager, as "Connections…" does.
- **"Appearance"**: "Follow the system", "Light" or "Dark", for all of rustytsc's windows. On WSL, "Follow the system" follows Windows' app mode.
- **"Preferences…"**: see [[Preferences]].

The General page also has "Connection settings", with "Save", "Save As…" and "Open…", as in mstsc.

## What "Connect" does

1. Without a file open, the settings are kept in `~/.config/rustytsc/Default.rdp` for next time. With a file open, the file is changed only when you save it.
2. The connection starts in a `rustytsc-session` process of its own, and the dialog hides. Where the session shows depends on [[Preferences]] and the settings: see [[Tabs and Windows|Tabs-and-Windows]].
3. If the connection fails before it is up, mstsc's "Remote Desktop Connection" error dialog says why. "Show Log" opens the session's log. The dialog then comes back.

Each session writes a log to `~/.local/state/rustytsc/logs`. The newest 30 are kept.

## Editing a directory entry

The manager edits its connections and groups in the same dialog, with a few differences: see [[Connection Manager|Connection-Manager]], "Settings and groups".

## The bottom line

- The version, and a link to rustytsc's page on GitHub.
- Buttons to share rustytsc on X, Bluesky, Reddit, Hacker News and Mastodon.
  - Each opens the network's own page in your browser; nothing is posted without you.
  - Mastodon asks for your server once (`mastodon.social`, or `@you@server`), kept in `~/.config/rustytsc/mastodon-server`.
