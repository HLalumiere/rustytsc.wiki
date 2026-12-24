How rustytsc draws: on the GPU through OpenGL ES, with H.264 decoded in hardware where it can be.

- **GPU presentation** through EGL/GLES, with one context shared by every window. There is a CPU (shm) fallback.
- **Classic drawing at full speed:** with the graphics pipeline off and the connection speed on auto-detect, rustytsc reports a LAN to the server. A server that doesn't measure the link at sign-in otherwise assumes a slow one and sends a few updates a second, in bursts. A speed you choose is kept.
- **Graphics pipeline on the GPU** (MS-RDPEGFX):
  - surfaces, the cache, fills and copies are GPU textures and blits;
  - Planar, ClearCodec, RemoteFX and Progressive are decoded on the CPU;
  - H.264 AVC420, AVC444 and AVC444v2 are decoded by NVDEC (NVIDIA) or VA-API (Intel, AMD), with a software fallback, and converted to RGB in a shader.
  - "Sharper colour in H.264 video" (Codecs, with the advanced settings shown; off by default): AVC420 carries one colour for every four pixels, and with this on each pixel takes its colour from the neighbours that are as bright as it is, so coloured text and thin coloured lines keep less of a fringe. On a made picture it is about 2 dB nearer the picture that was sent, with over a third fewer pixels far off, and costs nothing that shows on a GPU. It is the same for a VNC server's H.264, also without a GPU, where it costs a fifth of a processor core for video. Not yet looked at on Windows' own video or on a moving picture, which is why it is off.
- **Fullscreen video** takes about 12% of one CPU core (it took 47% with FreeRDP's own CPU pipeline). Typing, dragging windows and scrolling take 9 to 16%, and an idle session 0.2%. `scripts/profile-session.sh FILE.rdp` profiles a release session through these scenarios.
- **Memory:** FreeRDP's planar decoders are kept at the size of the pictures they get, not of the desktop (123 MB less for a session at 2560×1440, now about 410 MB). Hardware video decoding takes about 110 MB of that; the H.264 decoder setting (`--decoder=software`) trades it for CPU. The app frees a session's picture buffers and textures when it ends, in a window or a tab.
- **Frame pacing:** a frame is acknowledged to the server only once it is on screen, so the server sends no faster than we can show.
- **VNC** is drawn the same way: every rectangle is a GPU operation, and JPEG and H.264 pictures are converted on the GPU. How it compares with other viewers is measured below.

## VNC, measured beside other viewers

`scripts/compare-vnc.sh` runs the same desktop, the same film and the same keys through rustytsc and three other viewers, one after the other and with nobody at the keyboard. The server is TigerVNC's Xvnc on the same machine, 1280×720. Each viewer runs with the settings it starts with. A small program reads the screen itself: the film has its frame number drawn in a corner, and a window on the remote desktop changes colour at every key, so every viewer is measured the same way.

What the figures say:

- **Less processor time for the same pictures.** Asked for the JPEG pictures TigerVNC's viewer asks for, rustytsc takes 18 % of one core for a film over the whole desktop, and TigerVNC's viewer 30 % (6 ms against 10 ms a frame). With its own setting, exact pictures, it takes 20 %; remote-viewer takes 61 % for the same exact pictures.
- **Scrolling text** takes 10 % of a core, against 21 % to 37 % for the others.
- **On a slow link the picture keeps moving.** Through 10 Mbit/s the film shows at 20 frames a second and a key's answer is on screen in about 120 ms. TigerVNC's viewer shows 7.5 frames a second and answers in about 280 ms; remote-viewer and Remmina show one or two frames a second and take about a second. This is "Picture quality" on "Automatic" at work: the quality follows the link.
- **Less work left to the desktop.** rustytsc hands over only what changed: the compositor takes 1.5 % of a core beside it, and 7 % beside the two GTK viewers.

Where rustytsc is no better:

- On a quiet desktop every viewer answers a key in 9 to 12 ms and takes 0.2 to 0.3 % of a core.
- With a JPEG quality of your own (not "Automatic") the slow link decides, not the viewer: the two show the same. TigerVNC's viewer starts at quality 8 and goes to 6 by itself on a link under 16 Mbit/s, which is why its row below shows 7.5 frames a second where rustytsc held to 8 shows 5. At the same quality they are level: 8.0 frames a second for rustytsc and 7.5 for TigerVNC's viewer at 6, 5.2 and 5.0 at 8.
- With exact pictures on a fast link, 5 to 9 of the film's 600 frames never showed (as with remote-viewer, which gets the same pictures); with JPEG none is missed.

#### A film over the whole desktop (1280×720, 30 frames a second)

| Viewer | Frames a second | Frames never shown | Longest standstill | Processor, viewer | For each frame | Processor, compositor | Sent by the server | From a key to its picture: half within / 9 of 10 within |
|---|---|---|---|---|---|---|---|---|
| No viewer (the film on the screen itself) | 30.1 | 0 | 49 ms | 1.0 % | 0.3 ms | 1.5 % | n/a | 10 / 17 ms |
| rustytsc | 29.8 | 5 | 41 ms | 20.4 % | 6.9 ms | 1.7 % | 209.7 Mbit/s | 40 / 64 ms |
| rustytsc, asked for JPEG 8 | 30.0 | 0 | 50 ms | 18.1 % | 6.0 ms | 2.4 % | 62.8 Mbit/s | 23 / 30 ms |
| TigerVNC's vncviewer | 30.1 | 0 | 50 ms | 30.2 % | 10.1 ms | 2.3 % | 67.3 Mbit/s | 26 / 44 ms |
| remote-viewer (gtk-vnc) | 29.7 | 7 | 49 ms | 60.8 % | 20.5 ms | 7.4 % | 209.4 Mbit/s | 46 / 66 ms |
| Remmina (libvncclient) | 30.1 | 0 | 50 ms | 24.4 % | 8.1 ms | 6.9 % | 372.8 Mbit/s | 35 / 49 ms |

#### Text scrolling by (exact, 30 frames a second)

| Viewer | Frames a second | Frames never shown | Longest standstill | Processor, viewer | For each frame | Processor, compositor | Sent by the server | From a key to its picture: half within / 9 of 10 within |
|---|---|---|---|---|---|---|---|---|
| No viewer (the film on the screen itself) | 30.0 | 0 | 35 ms | 1.0 % | 0.3 ms | 1.4 % | n/a | n/a |
| rustytsc | 30.0 | 0 | 37 ms | 9.8 % | 3.3 ms | 1.5 % | 28.2 Mbit/s | n/a |
| rustytsc, asked for JPEG 8 | 30.0 | 0 | 50 ms | 17.4 % | 5.8 ms | 2.5 % | 87.1 Mbit/s | n/a |
| TigerVNC's vncviewer | 30.1 | 0 | 49 ms | 27.4 % | 9.1 ms | 2.3 % | 87.8 Mbit/s | n/a |
| remote-viewer (gtk-vnc) | 30.0 | 0 | 49 ms | 36.6 % | 12.2 ms | 7.6 % | 28.2 Mbit/s | n/a |
| Remmina (libvncclient) | 30.0 | 0 | 49 ms | 21.4 % | 7.2 ms | 7.0 % | 130.3 Mbit/s | n/a |

#### The film through a link of 10 Mbit/s

| Viewer | Frames a second | Frames never shown | Longest standstill | Processor, viewer | For each frame | Processor, compositor | Sent by the server | From a key to its picture: half within / 9 of 10 within |
|---|---|---|---|---|---|---|---|---|
| rustytsc | 19.9 | 201 | 79 ms | 9.3 % | 4.7 ms | 1.2 % | 10.0 Mbit/s | 121 / 146 ms |
| rustytsc, asked for JPEG 8 | 5.2 | 496 | 291 ms | 4.1 % | 7.8 ms | 0.4 % | 10.1 Mbit/s | 385 / 472 ms |
| TigerVNC's vncviewer | 7.5 | 467 | 202 ms | 6.5 % | 8.6 ms | 0.5 % | 10.1 Mbit/s | 277 / 374 ms |
| remote-viewer (gtk-vnc) | 1.6 | 579 | 933 ms | 10.3 % | 64.7 ms | 2.4 % | 11.0 Mbit/s | 912 / 2302 ms |
| Remmina (libvncclient) | 0.9 | 594 | 1833 ms | 4.8 % | 50.5 ms | 1.4 % | 10.2 Mbit/s | 1252 / 2540 ms (2 of 8 lost) |

#### A quiet desktop, a key a second

| Viewer | Processor, viewer | Processor, compositor | From a key to its picture: half within / 9 of 10 within / the slowest |
|---|---|---|---|
| No viewer (the film on the screen itself) | 0.0 % | 0.1 % | 1 / 1 / 3 ms |
| rustytsc | 0.3 % | 0.1 % | 11 / 12 / 13 ms |
| rustytsc, asked for JPEG 8 | 0.3 % | 0.1 % | 11 / 12 / 13 ms |
| TigerVNC's vncviewer | 0.2 % | 0.1 % | 9 / 11 / 18 ms |
| remote-viewer (gtk-vnc) | 0.3 % | 0.2 % | 12 / 12 / 13 ms |
| Remmina (libvncclient) | 0.3 % | 0.2 % | 12 / 12 / 12 ms |

In the tables: "frames never shown" are frames of the film that were never on the screen; "longest standstill" is the longest time the film stood still; the processor time is a share of one core, the viewer's own processes and, beside it, the compositor's; "from a key to its picture" is the time from the key's press to the first frame on the screen with its answer.

Measured 2026-12-23, 20 s a run. A desktop PC with an 8-core processor, in WSL2. rustytsc 1.2.11; Xtigervnc 1.13.1+dfsg-2build2; TigerVNC's vncviewer 1.13.1+dfsg-2build2, remote-viewer 11.0-3build2 with gtk-vnc 1.3.1-1build2, Remmina 1.4.43+dfsg-0ubuntu0.24.04.2 with libvncclient 0.9.14+dfsg-1ubuntu0.2, Xwayland 2:23.2.6-1ubuntu0.8, sway 1.9-1build2.

### A picture that stands still

JPEG makes a moving picture light, and leaves marks: a little noise around every edge, smears around letters. They don't matter while the picture moves. They do on a picture you read. `scripts/compare-vnc.sh --still` plays a film that stops on its last frame (a fractal with a panel of text), and compares what each viewer then shows with the picture the server has, pixel by pixel.

What the figures say:

- **rustytsc shows the server's picture, to the last bit**, one to three seconds after the film stopped (six through 10 Mbit/s from a server that packs less well). What came as JPEG is asked for again without JPEG, a part at a time. That was 0.9 MB here, about a hundredth of what the film took on the fast link.
- **TigerVNC's viewer keeps what it got.** From TigerVNC's own server that is nearly exact: the server sends a still picture once more by itself, as JPEG of its best quality, and four pixels of ten stay off by up to 4 of 255, which nobody sees. From x11vnc, which sends nothing again, seven pixels of ten stay off, by up to 35 on the fast link and 61 on the slow one, for as long as the picture stands.
- **remote-viewer and Remmina are exact too**, because they never take JPEG: they are the two that show one or two frames a second on the slow link above. The repair gives the still picture of the exact viewers with the moving picture of the JPEG ones.

The picture six seconds after the film stopped (the share of the pixels that aren't the server's / the mean distance of a colour / the greatest, of 255):

| Viewer | Xvnc | Xvnc through 10 Mbit/s | x11vnc | x11vnc through 10 Mbit/s |
|---|---|---|---|---|
| rustytsc | exact | exact | exact | exact |
| rustytsc, asked for JPEG 8 | exact | exact | exact | exact |
| the same with "Make a still picture exact" off | 39.5 % / 0.20 / 4 | 42.2 % / 0.21 / 4 | 68.0 % / 1.19 / 34 | 67.7 % / 1.17 / 40 |
| TigerVNC's vncviewer | 41.3 % / 0.21 / 4 | 45.3 % / 0.23 / 4 | 70.4 % / 1.18 / 35 | 73.6 % / 2.22 / 61 |
| remote-viewer (gtk-vnc) | exact | exact | exact | exact |
| Remmina (libvncclient) | exact | exact | exact | exact |

And how soon rustytsc's picture is exact (asked for JPEG 8; with "Automatic" the fast link's picture is exact all along):

| After the last frame | Xvnc | Xvnc through 10 Mbit/s | x11vnc | x11vnc through 10 Mbit/s |
|---|---|---|---|---|
| 0.25 s | 48.1 % / 0.55 / 33 | 73.5 % / 1.40 / 44 | 68.8 % / 1.20 / 34 | 67.8 % / 1.17 / 40 |
| 1 s | exact | 58.5 % / 0.72 / 28 | 68.4 % / 1.20 / 34 | 67.7 % / 1.17 / 40 |
| 3 s | exact | exact | exact | 16.6 % / 0.15 / 28 |
| 6 s | exact | exact | exact | exact |

Measured 2026-12-23 on the same machine, with rustytsc 1.2.13 and the repair (in rustytsc since 1.3.0), and x11vnc 0.9.16. The repair waits half a second after the last JPEG, and longer after a try the server answered with JPEG again. "Make a still picture exact" (Experience, advanced) turns it off. A picture that came as H.264 is not asked for again.

The viewers ran on a headless sway that draws on the processor, in WSL2: the figures compare the viewers with one another on this machine, and a desktop that composes on the GPU gives other absolute numbers. TigerVNC's viewer is an X program: it ran on an Xwayland of its own, whose processor time is counted with it. Not measured: H.264 (Xvnc doesn't send it), the sharp scaling, sound, and anything a person has to judge.
