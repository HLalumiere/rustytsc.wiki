The **Experience** page balances how the remote desktop looks against how much the connection has to carry, and sets what happens when the connection drops. Settings marked *(advanced)* show only with "Show advanced settings". [[Graphics and Performance|Graphics-and-Performance]] says more about how rustytsc draws, and [[Connection and Security|Connection-and-Security]] about reconnecting.

## Connection speed and visual effects

**Connection speed** sets the visual effects below to suit your connection. The default is "Detect connection quality automatically": the effects then follow how fast the connection turns out to be. The other choices, from slowest to fastest:
- "Modem (56 kbps)": almost all effects off, for the slowest links.
- "Low-speed broadband (256 kbps - 2 Mbps)": most effects off.
- "Satellite (2 Mbps - 16 Mbps with high latency)": fewer effects, tuned for slow round trips.
- "High-speed broadband (2 Mbps - 10 Mbps)": most effects on.
- "WAN (10 Mbps or higher with high latency)": all effects on, tuned for slow round trips.
- "LAN (10 Mbps or higher)": all effects on.

When you choose a speed, the switches below are set to match it, and you can change them one by one. With "Detect connection quality automatically", they can't be changed.

With the graphics pipeline off and the speed on automatic, rustytsc tells the remote computer it is on a LAN, so classic drawing runs at full speed. A speed you choose is kept as you chose it.

Each of these effects is on by default. Turning it off makes the remote desktop plainer, but lighter on a slow connection.

**Desktop background** shows the remote desktop's background picture. Off, a plain colour shows instead, which redraws faster.

**Font smoothing** gives text on the remote computer smooth edges (ClearType). Off, the edges look jagged, but use a little less bandwidth.

**Desktop composition** shows transparent windows, shadows and other effects on the remote computer.

**Show window contents while dragging** draws windows while you move or resize them. Off, only an outline moves until you let go.

**Menu and window animation** makes menus and windows fade and slide as they open and close. Off, they appear at once, which feels quicker on a slow connection.

**Visual styles** draws windows and buttons with the remote computer's usual theme. Off, they have a plain classic look that redraws faster.

**Cursor shadow and blinking** *(advanced)* gives the remote pointer its shadow, and makes the text cursor blink. Off, there is no shadow and the text cursor stays steady.

## Redrawing faster

**Persistent bitmap caching** is on by default. Pictures the remote computer sent are kept on this computer, so later sessions redraw faster. Off, nothing is kept between sessions.

**Bitmap cache size** *(advanced)* is how much memory may hold pictures the remote computer already sent, in kilobytes: from 0 to 32000. The default, 1500, suits almost everyone. More can redraw faster.

## Measuring the connection

Both of these are *(advanced)*, and on by default.

**Detect network quality** measures the connection, and adjusts the visual effects to it. Off, the "Connection speed" chosen above is used as it is.

**Detect bandwidth** measures the bandwidth while connecting. This helps the remote computer choose the quality of its picture.

## Compression and video

Both of these are *(advanced)*, and on by default.

**Compression** compresses the data sent between the computers, which uses less bandwidth on a slow network. "Off" sends the data as it is, which can be quicker on a fast network.

**Efficient multimedia streaming** sends videos that play on the remote computer as video, which is smoother and lighter. Off, they are sent as a stream of redrawn pictures.

## When the connection drops

**Reconnect if the connection is dropped** is on by default. If the network drops for a short time, the session tries to reconnect by itself, and you carry on where you were. The first try comes at once, then one every 3 seconds. A notice over the desktop shows each attempt, and closing the window stops it. What you type while it is away is not sent later. Off, the session ends when the connection drops.

**Reconnect attempts** *(advanced)* is how many times it tries before it gives up: from 1 to 1000, and 20 by default. It applies when "Reconnect if the connection is dropped" is on.

## Kept from mstsc, no effect here

**Workspace reconnect** *(advanced)* reconnects all the RemoteApp programs of a workspace together, in mstsc. It does nothing in rustytsc yet, because RD Web workspaces aren't supported. It is off by default.

## Reference

Every setting on this page, with its line in an `.rdp` file, the switch that sets it for one connection, and its default. [[Connection Options|Connection-Options]] explains the columns.

<!-- generated -->
| Setting | In a connection file | Switch | Default | Protocols |
|---|---|---|---|---|
| Connection speed | `connection type:i:N` |  | Detect connection quality automatically | RDP |
| Desktop background | `disable wallpaper:i:0` |  | On | RDP |
| Font smoothing | `allow font smoothing:i:1` |  | On | RDP |
| Desktop composition | `allow desktop composition:i:1` |  | On | RDP |
| Show window contents while dragging | `disable full window drag:i:0` |  | On | RDP |
| Menu and window animation | `disable menu anims:i:0` |  | On | RDP |
| Visual styles | `disable themes:i:0` |  | On | RDP |
| Cursor shadow and blinking *(advanced)* | `disable cursor setting:i:0` |  | On | RDP |
| Persistent bitmap caching | `bitmapcachepersistenable:i:1` |  | On | RDP |
| Bitmap cache size *(advanced)* | `bitmapcachesize:i:N` |  | 1500 KB | RDP |
| Detect network quality *(advanced)* | `networkautodetect:i:1` |  | On | RDP |
| Detect bandwidth *(advanced)* | `bandwidthautodetect:i:1` |  | On | RDP |
| Compression *(advanced)* | `compression:i:N` |  | "On" | RDP |
| Efficient multimedia streaming *(advanced)* | `videoplaybackmode:i:1` |  | On | RDP |
| Picture quality | `vnc quality:i:N` |  | "Automatic" | VNC |
| Make a still picture exact *(advanced)* | `vnc repair:i:1` |  | On | VNC |
| Draw the pointer on this computer | `vnc local cursor:i:1` |  | On | VNC |
| Compression *(advanced)* | `vnc compression:i:N` |  | "The server's own" | VNC |
| Encoding *(advanced)* | `vnc encoding:s:TEXT` |  | "Automatic" | VNC |
| Reconnect if the connection is dropped | `autoreconnection enabled:i:1` |  | On | RDP, VNC |
| Reconnect attempts *(advanced)* | `autoreconnect max retries:i:N` |  | 20 | RDP, VNC |
| Workspace reconnect *(advanced)* | `enableworkspacereconnect:i:1` |  | Off | RDP |
<!-- /generated -->

---

← [[Local Resources Options|Local-Resources-Options]] · [[All options|Connection-Options]] · [[Advanced Options|Advanced-Options]] →
