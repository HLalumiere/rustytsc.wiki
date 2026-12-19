How rustytsc draws: on the GPU through OpenGL ES, with H.264 decoded in hardware where it can be.

- **GPU presentation** through EGL/GLES, with one context shared by every window. There is a CPU (shm) fallback.
- **Classic drawing at full speed:** with the graphics pipeline off and the connection speed on auto-detect, rustytsc reports a LAN to the server. A server that doesn't measure the link at sign-in otherwise assumes a slow one and sends a few updates a second, in bursts. A speed you choose is kept.
- **Graphics pipeline on the GPU** (MS-RDPEGFX):
  - surfaces, the cache, fills and copies are GPU textures and blits;
  - Planar, ClearCodec, RemoteFX and Progressive are decoded on the CPU;
  - H.264 AVC420, AVC444 and AVC444v2 are decoded by NVDEC (NVIDIA) or VA-API (Intel, AMD), with a software fallback, and converted to RGB in a shader.
- **Fullscreen video** takes about 12% of one CPU core (it took 47% with FreeRDP's own CPU pipeline). Typing, dragging windows and scrolling take 9 to 16%, and an idle session 0.2%. `scripts/profile-session.sh FILE.rdp` profiles a release session through these scenarios.
- **Memory:** FreeRDP's planar decoders are kept at the size of the pictures they get, not of the desktop (123 MB less for a session at 2560×1440, now about 410 MB). Hardware video decoding takes about 110 MB of that; the H.264 decoder setting (`--decoder=software`) trades it for CPU. The app frees a session's picture buffers and textures when it ends, in a window or a tab.
- **Frame pacing:** a frame is acknowledged to the server only once it is on screen, so the server sends no faster than we can show.
