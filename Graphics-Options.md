The **Graphics** page sets how rustytsc draws the remote desktop and which picture formats it accepts from the remote computer. These settings are for tuning and for troubleshooting: most people never need to change them. Every setting here is *(advanced)*, so the page shows only with "Show advanced settings". [[Graphics and Performance|Graphics-and-Performance]] says how the drawing works.

## How the picture is drawn

**Renderer** chooses what draws the picture:
- "GPU (EGL/GLES), CPU if that fails", the default: the graphics card draws it. This is smoother and lighter on the processor. If the graphics card can't be used, the processor draws instead.
- "CPU (shared memory)": the processor draws it. Try this if the picture flickers or shows wrong colours.

The `--renderer` switch sets it for one connection.

**H.264 decoder** chooses what decodes H.264 video from the remote computer:
- "Automatic: NVDEC, VA-API, then software", the default: the first of these that works.
- "NVDEC (NVIDIA)": NVIDIA graphics cards.
- "VA-API": Intel or AMD graphics.
- "Software": the processor. This is the slowest, but it always works.

Decoding on the graphics card uses more memory: about 110 MB in a 2560×1440 session. "Software" saves that memory and uses the processor instead. This setting is greyed out unless "Graphics pipeline (GFX)" and "H.264 (AVC420)" are on. The `--decoder` switch sets it for one connection.

## The graphics pipeline and H.264 video

**Graphics pipeline (GFX)** lets the remote computer use its modern ways of sending the picture, such as video compression. It is on by default, and H.264 needs it. Turn it off only for a remote computer that misbehaves with it: the older picture formats are used instead.

**H.264 (AVC420)** lets the remote computer send the screen as video, which is smooth and uses little bandwidth. Off, it sends pictures instead. It is on by default, and greyed out while the graphics pipeline is off.

**Full colour H.264 (AVC444)** keeps full colour detail in the video, so small and coloured text stays sharp. Off, the video is lighter, with slightly softer colour edges. It is on by default, and greyed out unless "H.264 (AVC420)" is on.

**AVC444 version 2** allows the newer, more efficient form of full-colour video. It is on by default, and greyed out unless "Full colour H.264 (AVC444)" is on.

## Other picture formats

All of these are on by default, except "NSCodec (without GFX)".

**Progressive (RemoteFX)** sends pictures blurry first, and they sharpen as more arrives. A slow connection then feels quicker. Off, pictures come complete. It is greyed out while the graphics pipeline is off.

**Progressive version 2** allows the newer form of progressive pictures. It is greyed out unless "Progressive (RemoteFX)" is on.

**RemoteFX** allows the older RemoteFX format, used mainly when the graphics pipeline is off. Some old remote computers look better with it.

**Planar** allows a lossless format for pictures with few colours, such as text and icons.

**NSCodec (without GFX)** allows an older format, used only when the graphics pipeline is off. It is off by default, and greyed out while the graphics pipeline is on.

## Memory, processor and pacing

These are greyed out while the graphics pipeline is off, except "Pause drawing while minimized".

**Small GFX cache** keeps fewer pictures for redrawing, about 64 MB at most, for computers short of memory. The remote computer then sends more pictures again. Off, the default, up to about 100 MB of pictures are kept, so less is sent again and redrawing is quicker.

**Thin client mode** asks the remote computer to send the simplest pictures, to spare this computer's processor. It is off by default.

**Frames in flight** is how many screen updates the remote computer may send before this computer has shown them. The default is 2. A lower number keeps the picture more up to date on a slow computer. 0 means no limit.

**Pause drawing while minimized** tells the remote computer to stop sending the picture while it isn't on screen: the window is minimized or hidden, or its tab isn't shown. This saves bandwidth. It is on by default. When it is off, or the remote computer doesn't support it, rustytsc still slows it down to about two pictures a second until the picture is on screen again.

## Reference

Every setting on this page, with its line in an `.rdp` file, the switch that sets it for one connection, and its default. [[Connection Options|Connection-Options]] explains the columns.

<!-- generated -->
| Setting | In a connection file | Switch | Default | Protocols |
|---|---|---|---|---|
| Renderer *(advanced)* | `rustytsc renderer:s:TEXT` | `--renderer` | "GPU (EGL/GLES), CPU if that fails" | RDP, VNC |
| H.264 decoder *(advanced)* | `rustytsc decoder:s:TEXT` | `--decoder` | "Automatic: NVDEC, VA-API, then software" | RDP |
| Sharper colour in H.264 video *(advanced)* | `rustytsc guided colour:i:1` |  | Off | RDP, VNC |
| Graphics pipeline (GFX) *(advanced)* | `rustytsc graphics pipeline:i:1` |  | On | RDP |
| H.264 (AVC420) *(advanced)* | `rustytsc h264:i:1` |  | On | RDP |
| Full colour H.264 (AVC444) *(advanced)* | `rustytsc avc444:i:1` |  | On | RDP |
| AVC444 version 2 *(advanced)* | `rustytsc avc444v2:i:1` |  | On | RDP |
| Progressive (RemoteFX) *(advanced)* | `rustytsc progressive:i:1` |  | On | RDP |
| Progressive version 2 *(advanced)* | `rustytsc progressive v2:i:1` |  | On | RDP |
| RemoteFX *(advanced)* | `rustytsc remotefx:i:1` |  | On | RDP |
| Planar *(advanced)* | `rustytsc planar:i:1` |  | On | RDP |
| NSCodec (without GFX) *(advanced)* | `rustytsc nscodec:i:1` |  | Off | RDP |
| Small GFX cache *(advanced)* | `rustytsc small cache:i:1` |  | Off | RDP |
| Thin client mode *(advanced)* | `rustytsc thin client:i:1` |  | Off | RDP |
| Frames in flight *(advanced)* | `rustytsc frame acknowledge:i:N` |  | 2 | RDP |
| Pause drawing while minimized *(advanced)* | `rustytsc suppress output:i:1` |  | On | RDP |
<!-- /generated -->

---

← [[Network Options|Network-Options]] · [[All options|Connection-Options]] · [[Diagnostics Options|Diagnostics-Options]] →
