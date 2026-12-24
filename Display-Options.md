The **Display** page sets how big the remote desktop is, which monitors it uses, how sharp and how colourful it looks, and the bar it shows in full screen. Settings marked *(advanced)* show only with "Show advanced settings". [[Display and Full Screen|Display-and-Full-Screen]] says more about how this looks in practice.

## Full screen or a window

**Size** chooses between full screen (the default, as in mstsc) and a window. In a window, **Width** and **Height** give the remote desktop's size in pixels. Left empty, the window opens at 1280×800, or smaller on a small screen.

The `/f` switch starts in full screen; `/w:1280 /h:800` starts in a window of that size.

**Size preset (old key)** *(advanced)* comes from very old connection files, which gave the size as a number from 0 (640×480) to 4 (1600×1200). "Size" wins over it.

## Several monitors

**Use all my monitors for the remote session** gives the remote computer one monitor for each of yours, in full screen. Screens that show the same picture count as one monitor. Windows then sees separate screens, as you have them: a program maximizes onto one screen, and the taskbar sits on the main one.

**Monitors to use** picks which of your monitors it uses, with "Choose…". None ticked means all of them. `rustytsc-session /l` lists the monitors with the numbers an `.rdp` file uses.

**Span the monitors** *(advanced)* joins your monitors into one wide remote screen instead. Windows then sees a single large monitor, and a maximized program fills all of yours.

In a window, a session with several remote monitors shows one at a time: Ctrl+Alt+PgUp and Ctrl+Alt+PgDn switch between them (see [[Tabs and Windows|Tabs-and-Windows]]).

## When the window changes size

**Resize the remote desktop with the window** is on by default. The remote desktop then takes the window's new size, in your screen's real pixels, without reconnecting, so text stays sharp.

**Scale the remote desktop to the window** keeps the remote desktop at its size and shrinks or stretches the picture to fit the window instead. Turning it on turns off resizing. Off, a remote desktop larger than the window shows in part.

In a tab or a session window, the scaling button or menu switches between these at any time.

## Scale

Both of these are *(advanced)*, and best left at 0.

**Scale** is how large Windows draws text and icons, in percent: 100 is normal, 200 twice as big. At 0, the default, each remote monitor gets the scale of the monitor it shows on, so remote text is the same size as yours.

**Device scale** is a second scale some older programs use: 100, 140 or 180. At 0, it follows your display's scale.

## Colours

**Colour depth** is how many colours the remote desktop uses. Keep "Highest Quality (32 bit)", the default: the modern graphics pipeline, with its smoother picture and H.264 video, needs it. The other choices use less bandwidth, for very slow connections, but colours look banded.

## The connection bar

These apply in full screen only.

**Display the connection bar when I use the full screen** shows mstsc's bar at the top of the screen: the computer's name, and buttons to pin, minimize, restore and close. It is on by default. Off, leave full screen with Ctrl+Alt+Enter.

**Pin the connection bar** keeps the bar shown. Off, it slides away and comes back when the pointer reaches the top of the screen.

**Show statistics on connect** *(advanced)* opens the statistics overlay as soon as the session connects: frame rate, bandwidth, codec and more. Ctrl+Alt+Shift+F12 shows and hides it at any time.

## Kept from mstsc, no effect here

**Maximize to the current displays** and **One monitor when windowed** *(advanced)* are mstsc's, and kept in the file for it. They do nothing in rustytsc:
- your desktop's compositor decides where windows go and what maximizing fills;
- a window here always shows one remote monitor at a time.

## Reference

Every setting on this page, with its line in an `.rdp` file, the switch that sets it for one connection, and its default. [[Connection Options|Connection-Options]] explains the columns.

<!-- generated -->
| Setting | In a connection file | Switch | Default | Protocols |
|---|---|---|---|---|
| Size | `screen mode id:i:N` | `/f` | Full screen | RDP, VNC |
| Width | `desktopwidth:i:N` | `/w` | 0 | RDP, VNC |
| Height | `desktopheight:i:N` | `/h` | 0 | RDP, VNC |
| Size preset (old key) *(advanced)* | `desktop size id:i:N` |  | 0 | RDP |
| Use all my monitors for the remote session | `use multimon:i:1` | `/multimon` | Off | RDP, VNC |
| Monitors to use | `selectedmonitors:s:TEXT` |  | All monitors | RDP, VNC |
| Span the monitors *(advanced)* | `span monitors:i:1` | `/span` | Off | RDP, VNC |
| Ports of the computer's other screens *(advanced)* | `vnc heads:s:TEXT` |  | Empty | VNC |
| A pointer device for each screen *(advanced)* | `vnc heads tablets:i:1` |  | Off | VNC |
| Resize the remote desktop with the window | `dynamic resolution:i:1` |  | On | RDP, VNC |
| Scale the remote desktop to the window | `smart sizing:i:1` |  | Off | RDP, VNC |
| Scale *(advanced)* | `desktopscalefactor:i:N` |  | 0 % | RDP |
| Device scale *(advanced)* | `devicescalefactor:i:N` |  | 0 % | RDP |
| Maximize to the current displays *(advanced)* | `maximizetocurrentdisplays:i:1` |  | Off | RDP |
| One monitor when windowed *(advanced)* | `singlemoninwindowedmode:i:1` |  | Off | RDP |
| Colour depth | `session bpp:i:N` |  | "Highest Quality (32 bit)" | RDP |
| Display the connection bar when I use the full screen | `displayconnectionbar:i:1` |  | On | RDP, VNC |
| Pin the connection bar | `pinconnectionbar:i:1` |  | On | RDP, VNC |
| Show statistics on connect *(advanced)* | `rustytsc statistics:i:1` | `--stats` | Off | RDP, VNC |
<!-- /generated -->

---

← [[General Options|General-Options]] · [[All options|Connection-Options]] · [[Local Resources Options|Local-Resources-Options]] →
