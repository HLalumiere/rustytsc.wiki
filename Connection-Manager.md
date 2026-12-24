Your connections in groups, kept in one encrypted file, with sessions in tabs.

![The connection manager: connections in groups, three sessions in tabs](https://raw.githubusercontent.com/HLalumiere/rustytsc/main/docs/images/hero.png)

Open it with "Connections…" in the [[connection dialog|Connection-Dialog]], or `rustytsc --manager`. To have plain `rustytsc` open it, set [[Preferences]] › "Start with" to "Connection manager".

## The directory

- **One encrypted file:** your groups and connections, with their saved passwords, are in `~/.local/share/rustytsc/connections.rtd`, encrypted with AES-256-GCM.
- **Opening it:**
  - the key is kept in your desktop keyring, so the directory opens without a question;
  - without a keyring, rustytsc asks for a password the first time ("A password for your connections") and each time it opens the directory;
  - you can also give it a password beside the keyring, for locking: see [[Preferences]].
- **Backups:** each save keeps the version before it, as `connections.rtd.1` to `connections.rtd.5`. These are the last five saves, not five days.
- **Changed on disk:** another rustytsc, or a sync tool, may change the file while it is open here. Saving then asks "The directory changed meanwhile":
  - **"Reload":** show the other version;
  - **"Keep Mine":** save this one, and the other becomes the newest backup;
  - **"Save a Copy…":** write this one to a copy beside it, and show the other.
- **Password changed on disk:** if the other rustytsc changed the directory's password, the question is "The directory's password changed meanwhile", with only "Reload" and "Save a Copy…" ("Keep Mine" would bring the old password back).
  - With a keyring, the copy opens only with your desktop keyring, not with the old password. ☰ › "Import…" or `rustytsc --import` brings it back without asking for a password.
  - Without a keyring, or if the keyring can't give its key ("The keyring can't open a copy"), the copy opens with the password the directory had before.
- **Other versions:** a directory that holds a connection which isn't RDP (a VNC one) can't be opened by a rustytsc from before 1.2.0. It says the file is from a newer rustytsc and leaves it alone, instead of connecting it as RDP. A directory with RDP connections only opens in either.
- **A backup it can't read** (one left by `sudo rustytsc`, say) is left as it is, with a warning in the log; saving goes on.

The directory is created by the first connection or import.

## The window

![The manager with a connection chosen: its computer, account and settings, with Connect and Edit](https://raw.githubusercontent.com/HLalumiere/rustytsc/main/docs/images/manager-details.png)

**On the left, the tree:**
- groups and connections, with each connection's protocol (a small "RDP" or "VNC" label) and computer;
- a green dot ("Connected") while a connection has a session;
- **"Search connections"** lists the matching connections, without their groups. Every word must match the name, the computer, the protocol's label, the notes or the group's path.

**On the right:**
- **"Active sessions":** every running session, those started from dialogs too, each with "Disconnect".
- **The selected connection:** its group, "Computer", "Protocol", "Account" ("password saved" or "asked when connecting"), the RD Gateway if any, and how many settings are set here or inherited (with the group each comes from). Then "Connect" and "Edit…".
- **The selected group:** how many connections it holds and how many settings it sets for them, then "Edit Group Settings…".
- **The tabs:** when the selected connection is open in a tab, the right side shows the tabs instead. See [[Tabs and Windows|Tabs-and-Windows]].

With no directory yet, "No connections yet" offers "New Connection", "Import Files…" and "Import a Folder…".

When the directory is there but couldn't be opened (its password prompt was cancelled, or the keyring lost its key), "Directory not open" offers "Open…" to try again. "+", Import and "Directory Defaults…" open it first, too.

## Adding and organizing

- **"+"** › "New Connection" or "New Group". They go into the selected group (or the selected connection's group), else at the top. A new connection opens straight in the editor.
- **Right-click** an entry for everything else:
  - on a connection: "Connect", "Connect in Own Window", "Edit…";
  - "New Connection Here", "New Group Here"; on a group, "Import Files Here…" and "Import a Folder Here…" too;
  - "Rename…", "Duplicate" (a copy named "… (copy)", with everything in it), "Save as a File…" (connections only), "Export with a Password…", "Delete…".
- **Drag and drop** moves entries:
  - drop on a group to put an entry at its end;
  - drop on a connection to put it just before that one.
  - An entry moved to another group takes that group's settings: a message says so.
- **"Delete…"** asks first, and says how many entries are inside a group. A deletion can be undone from the backups (see above) until five more saves push it out.
- **"Save as a File…"** writes the connection's settings, inherited ones included, with the user name but without the password: an `.rdp` file, or a `.rustytsc` file for a connection that isn't RDP.

From the dialog, ☰ › "Save to Directory" adds its connection at the top of the directory.

## Settings and groups

Settings are inherited down the groups: a group's settings apply to everything in it, unless a subgroup or a connection sets its own.

- **"Protocol" isn't inherited.** A connection's protocol is its own, and moving it to another group doesn't change it. A group's "Protocol" is what a new connection made in it starts with.
- A group's editor shows every protocol's settings. Each connection takes the ones its own protocol has.
- **A group's saved account** signs in the connections of the group's protocol only. A VNC connection in a group of RDP computers never sends that group's Windows password to the VNC server; it uses its own saved password, or asks.

- **"Edit…"** opens the [[connection dialog|Connection-Dialog]] on the entry. In the editor:
  - each setting's tooltip says where its value comes from: "Set here.", "Inherited from “Group”." or "Inherited from the directory's defaults.";
  - the undo arrow goes back to what the entry inherits;
  - a group has no "Computer", and its button is "Save";
  - a connection has "Save" and "Connect", which saves first, then connects in a window of its own.
- **Passwords:**
  - "Password (asked when connecting if empty)" keeps the account's password in the directory;
  - once one is saved, the row reads "Password (saved; type to replace)", and "Forget" removes it: the password is then asked when connecting, not taken from a group's saved account;
  - changing the user name to another account starts it without a password;
  - to use a group's saved account again, type that account's user name.
- **☰ › "Directory Defaults…"** edits the settings every connection starts from, at the top of the tree.

## Connecting

- **Double-click** (or Enter) connects in a tab. If the connection is already open in a tab or a window, that one comes forward.
- **Right-click › "Connect in Own Window"** connects in a window of its own, or moves the connection's tab to one.
- **Full screen and RemoteApp** connections always use the session's own windows.
- **Saved passwords:** a password saved in the directory answers the sign-in. If the server refuses it, the "Enter your credentials" dialog asks.
  - "Always ask for credentials" (on the General page), or `/prompt`, asks every time.
  - To a VNC server that isn't encrypted, or doesn't show who it is, the saved password goes only once you accept that: see [[VNC Connections|VNC-Connections]].

## Import and export

- **☰ › "Import Files…"** takes connection files and exported `.rtd` files, several at once, at the top of the tree. Right-click a group › "Import Files Here…" puts them in that group.
  - An `.rdp` or `.rustytsc` file becomes a connection named after the file.
  - A VNC viewer's `.vnc` file and a Remmina profile (`.remmina`, RDP or VNC) become connections too, named as the file names itself, a Remmina profile in its group. Their passwords are never brought over; the connection's notes say what was left out. See [[VNC Connections|VNC-Connections]].
  - A file rustytsc didn't save, and that asks for redirections, asks "Allow what this file asks for?". What you allow is kept with the connection.
  - An `.rtd` file asks for the password it was exported with ("Skip" passes it by).
  - "Cancel Import" stops with nothing imported; with more files that ask, one answer can be given for all of them.
- **☰ › "Import a Folder…"**, or "Import a Folder Here…" on a group, takes a folder of connection files (the same kinds). The folder becomes a group, and its subfolders groups inside it (up to 32 levels; links aren't followed).
- **When an import meets entries that are already there:**
  - groups of the same name join. If their settings differ, "Groups with other settings" shows how, and asks: "Keep Mine", "Use Imported" or "Don't Import";
  - for connections already there, "Some entries are already there" asks: "Keep Both" (the imported ones get a number), "Replace" or "Don't Import".
- **☰ › "Export Directory…"** writes all of it to an `.rtd` file, encrypted with a password you choose (typed twice), saved passwords included. Right-click › "Export with a Password…" exports one group or connection, with the settings it inherits. An export takes along only the inherited accounts its connections sign in with.
  - Import the file on this computer or another, with its password.

## Locking

With a directory password set in [[Preferences]]:
- **☰ › "Lock Directory"** locks it at once;
- **"Lock it after"** locks it when rustytsc's windows haven't been used for that long.

Locked, rustytsc forgets the directory's contents until its password is typed again ("Unlock…"), even where the keyring would open it. Connected sessions stay connected.

## From the command line

- `rustytsc --import=PATH` imports connection files (`.rdp`, `.rustytsc`, `.vnc`, `.remmina`), folders of them or an `.rtd` file; `--into=Group/Sub` picks the group.
- `rustytsc --list` prints the groups and connections.
- `rustytsc --connect="Group/Name"` connects one.
- `rustytsc --directory-password` sets, changes or removes the directory's password.

See [[Command Line|Command-Line]].

## Not yet in the app

- A connection's notes show in the manager and are searched, but can't be edited yet.
- The RD Gateway's own account can't be saved from the editor yet.
