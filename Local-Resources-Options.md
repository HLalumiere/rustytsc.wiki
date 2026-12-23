The **Local Resources** page sets what the remote computer can use from yours: sound, the microphone, the keyboard's shortcuts, the clipboard, printers, drives, cameras and other devices. Settings marked *(advanced)* show only with "Show advanced settings". [[Redirection]] says more about how each one works.

![The Local Resources page of the connection dialog](https://raw.githubusercontent.com/HLalumiere/rustytsc/main/docs/images/dialog-local.png)

From a file rustytsc didn't save, every kind of sharing on this page stays off unless you allow it in the "Connect to …?" question. The question names each one, such as "Clipboard", "Drives" or "Microphone". See [[Connection and Security|Connection-and-Security]].

## Sound

**Remote audio playback** chooses where you hear the remote computer's sound:
- "Play on this computer", the default: the sound plays here.
- "Play on remote computer": it plays on the remote computer's own speakers.
- "Do not play": there is no sound.

A VNC connection has sound only where its server sends it, which a virtual machine's display does (QEMU, Proxmox): see [[VNC Connections|VNC-Connections]]. "Play on this computer" asks for it; the other two don't.

The next four settings are *(advanced)*, and apply only when the sound plays on this computer. "Audio buffer" and "Sound delay" are for VNC too; the other two are RDP's.

**Audio quality** is "Adjust to the connection" by default: better sound on a fast connection, lighter on a slow one. "High" always gives the best sound, and uses more bandwidth. "Medium" is in between. The remote computer picks the format from this setting; on a fast network Windows sends AAC at 44.1 kHz stereo, 96 kbit/s, in each mode. The session's log says which format it sends.

**Audio buffer** is the most sound held back, so that short network breaks don't cut it. It is 150 ms by default, and can be from 20 to 1000 ms. The session starts there, then holds only as much as the connection needs: on a steady network it comes down to about 40 ms within a few seconds, and catches up without changing the pitch. A break in the sound makes it hold more again. Raise it if the sound still crackles or drops out.

**Sound delay** holds the sound back at least this long after it arrives, from 0 (the default) to 1000 ms. Windows doesn't keep the sound in step with video played on the remote desktop, and sends it sooner than the pictures. If people's lips move after you hear them, raise this until the two match.

**Audio output** chooses the program that plays the sound. "rustytsc's player", the default, plays it itself, through PipeWire directly where it runs (the least delay) or else through PulseAudio. "FreeRDP's PulseAudio output" is FreeRDP's own player: try it if the sound misbehaves.

## The microphone

**Remote audio recording** sends your microphone to the remote computer when it is "Record from this computer". Programs there can then hear you, for calls and dictation. The default is "Do not record".

> ⚠ With "Record from this computer", programs on the remote computer can listen to your microphone.

## The keyboard

**Apply Windows key combinations** decides where shortcuts such as Alt+Tab and the Windows key go:
- "On this computer": they act here, on your Linux desktop.
- "On the remote computer": they go to the remote computer.
- "Only when using the full screen", the default: they go to the remote computer in full screen, and act here in a window.

**No Ctrl+Alt+Del before signing in** *(advanced)* is on by default: the remote sign-in screen comes up without Ctrl+Alt+Del. Off, you press Ctrl+Alt+Del when the remote computer asks. In a session, Ctrl+Alt+End sends it.

The rest of these are *(advanced)*, and almost everyone can leave them as they are. By default, your typing follows the remote session's language and layout, as with mstsc.

**Keyboard layout** tells the remote computer which layout you type on, as a Windows layout number: for example 0x409 for US English, or 0x40C for French. At 0, the default, the remote account keeps its own layout.

**Keyboard type** is the kind of keyboard the remote computer is told about. Keep "IBM enhanced (101/102 keys)", the default, for an ordinary keyboard. The other choices are "Japanese" and "Korean".

**Keyboard subtype** is a number that some special keyboards need. Keep 0, the default, unless your keyboard's maker says otherwise.

**Function keys** is how many function keys (F1, F2, …) your keyboard has. The default is 12. It rarely matters.

**Unicode input** is on by default. Characters that no key makes, such as those from an emoji picker or an input method, then reach the remote computer. Off, only real key presses are sent.

## Printers

**Printers** is on by default. Your printers here then appear on the remote computer, and its programs can print to them. Your default printer is marked as the default there too. Off, the remote computer sees only its own printers.

**Never redirect printers (old key)** *(advanced)* comes from older connection files. On, printers are never shared, whatever "Printers" says. It is off by default.

## The clipboard

**Clipboard** is on by default. You can then copy on one computer and paste on the other, in both directions: text, pictures and files. Off, each computer keeps its own clipboard.

In the Flatpak, files copied on the remote computer are copied here before they paste, so a large one takes a moment: a notification pops up while it copies. File managers read the clipboard as soon as you switch to them, so the copy often starts before you paste.

> ⚠ With the clipboard shared, programs on the remote computer can read whatever you copy here, passwords included. They can also put text and files on your clipboard.

**Never redirect the clipboard (old key)** *(advanced)* comes from older connection files. On, the clipboard is never shared, whatever "Clipboard" says. It is off by default.

## Smart cards and security keys

**Smart cards** is on by default. A smart card in a reader here can then sign you in, and sign things, on the remote computer.

> ⚠ While your smart card is in the reader and unlocked, the remote computer can use it to sign as you.

**Security keys (WebAuthn)** is on by default. Websites and programs on the remote computer can then use your security key or passkey here to sign you in.

> ⚠ The remote computer can ask your security key or passkey to sign you in to sites. Check what you approve.

## Sharing your drives

**Drives** chooses the folders the remote computer can open. They show there under "This PC". By default, nothing is shared. "Choose…" opens a list:
- "All drives": your home folder and removable media. It never shares the whole file system (`/`).
- "Drives I connect later": removable media you plug in while connected.
- "Add Folder…": any other folder.

A Windows drive letter in a file from Windows is skipped, and a Linux folder is shared if it exists. The session lists what it shares.

> ⚠ Programs on the remote computer, and any administrator signed in to it, can read, change and delete the files in the shared folders.

**All drives (old key)** *(advanced)* comes from older connection files. On, it shares every drive. Off, the default, only the drives chosen in "Drives" are shared.

> ⚠ With it on, programs on the remote computer can read, change and delete files on every drive here.

## Cameras

**Cameras** chooses the cameras that programs on the remote computer can use, for example for video calls. "Choose…" picks them. By default, the remote computer sees no camera from here.

For now, it is all cameras or none: FreeRDP can't share single cameras. A list that names or leaves out some cameras shares none, and the session says so.

> ⚠ Programs on the remote computer can turn on the chosen cameras and watch them.

Both of these are *(advanced)*.

**Encode camera video** is on by default: camera video is compressed before it is sent, which uses much less bandwidth. Off, it is sent uncompressed: sharper, but very heavy.

**Camera video quality** applies when "Encode camera video" is on. "High compression", the default, sends the lightest video, with a softer picture. "High quality" sends the sharpest video, and uses the most bandwidth. "Medium" is in between.

## USB and other devices

**USB devices** chooses USB devices to hand over to the remote computer, which then uses them as if they were plugged into it. "Choose…" picks them. While a device is handed over, this computer can't use it. By default, none are.

Choosing all devices hands over those plugged in now and later, but keeps keyboards, mice, sound devices, storage, hubs, smart cards and cameras on this computer. Two things must be ready first:
- your Linux user needs write access to the device (a udev rule);
- Windows blocks USB sharing by default: on the remote computer, the policy "Do not allow supported Plug and Play device redirection" must be Disabled.

> ⚠ A device handed over is fully under the remote computer's control. It could, for example, read the files on a USB stick, or type as a keyboard.

**Plug and Play devices** *(advanced)* chooses media players, phones and similar devices the remote computer can use. "Choose…" picks them. By default, none are shared.

**Serial ports** shares this computer's serial (COM) ports, for older devices and adapters. It is off by default.

**Point of Service devices** *(advanced)* shares barcode scanners, receipt printers and cash drawers. It is off by default.

## Location

**Location** tells programs on the remote computer where you are, for maps and other programs that use a location. It is off by default.

> ⚠ With it on, programs on the remote computer learn where you are.

**Position to send** *(advanced)* is the position to report when "Location" is on. Write it as latitude,longitude, with an altitude after a third comma if you like: for example `45.5,-73.6`. Leave it empty to report none. A file rustytsc didn't save can't set it.

## Kept from mstsc, no effect here

These are *(advanced)*, and kept in the file for mstsc. They do nothing in rustytsc:
- **Playback device** and **Recording device**: sound always plays on your default output, and records from your default microphone. Choose those in your desktop's sound settings.
- **DirectX**: Linux has no DirectX.

## Reference

Every setting on this page, with its line in an `.rdp` file, the switch that sets it for one connection, and its default. [[Connection Options|Connection-Options]] explains the columns.

<!-- generated -->
| Setting | In a connection file | Switch | Default | Protocols |
|---|---|---|---|---|
| Remote audio playback | `audiomode:i:N` |  | "Play on this computer" | RDP, VNC |
| Remote audio recording | `audiocapturemode:i:N` |  | "Do not record" | RDP |
| Audio quality *(advanced)* | `audioqualitymode:i:N` |  | "Adjust to the connection" | RDP |
| Playback device *(advanced)* | `audiooutputdevice:s:TEXT` |  | Empty | RDP |
| Recording device *(advanced)* | `audioinputdevice:s:TEXT` |  | Empty | RDP |
| Audio buffer *(advanced)* | `rustytsc audio latency:i:N` | `--audio-latency` | 150 ms | RDP, VNC |
| Sound delay *(advanced)* | `rustytsc audio delay:i:N` | `--audio-delay` | 0 ms | RDP, VNC |
| Audio output *(advanced)* | `rustytsc audio backend:s:TEXT` | `--audio-backend` | "rustytsc's player" | RDP |
| Apply Windows key combinations | `keyboardhook:i:N` |  | "Only when using the full screen" | RDP, VNC |
| No Ctrl+Alt+Del before signing in *(advanced)* | `disable ctrl+alt+del:i:1` |  | On | RDP |
| Keyboard layout *(advanced)* | `rustytsc keyboard layout:i:N` |  | 0 | RDP |
| Keyboard type *(advanced)* | `rustytsc keyboard type:i:N` |  | "IBM enhanced (101/102 keys)" | RDP |
| Keyboard subtype *(advanced)* | `rustytsc keyboard subtype:i:N` |  | 0 | RDP |
| Function keys *(advanced)* | `rustytsc keyboard function keys:i:N` |  | 12 | RDP |
| Unicode input *(advanced)* | `rustytsc unicode input:i:1` |  | On | RDP |
| Printers | `redirectprinters:i:1` |  | On | RDP |
| Never redirect printers (old key) *(advanced)* | `disableprinterredirection:i:1` |  | Off | RDP |
| Clipboard | `redirectclipboard:i:1` |  | On | RDP, VNC |
| Never redirect the clipboard (old key) *(advanced)* | `disableclipboardredirection:i:1` |  | Off | RDP, VNC |
| Smart cards | `redirectsmartcards:i:1` |  | On | RDP |
| Security keys (WebAuthn) | `redirectwebauthn:i:1` |  | On | RDP |
| Drives | `drivestoredirect:s:*` |  | None | RDP |
| All drives (old key) *(advanced)* | `redirectdrives:i:1` |  | Off | RDP |
| Cameras | `camerastoredirect:s:*` |  | None | RDP |
| USB devices | `usbdevicestoredirect:s:*` |  | None | RDP |
| Plug and Play devices *(advanced)* | `devicestoredirect:s:*` |  | None | RDP |
| Serial ports | `redirectcomports:i:1` |  | Off | RDP |
| Point of Service devices *(advanced)* | `redirectposdevices:i:1` |  | Off | RDP |
| Location | `redirectlocation:i:1` |  | Off | RDP |
| Position to send *(advanced)* | `rustytsc location:s:TEXT` | `--location` | Empty | RDP |
| DirectX *(advanced)* | `redirectdirectx:i:1` |  | On | RDP |
| Encode camera video *(advanced)* | `encode redirected video capture:i:1` |  | On | RDP |
| Camera video quality *(advanced)* | `redirected video capture encoding quality:i:N` |  | "High compression" | RDP |
<!-- /generated -->

---

← [[Display Options|Display-Options]] · [[All options|Connection-Options]] · [[Experience Options|Experience-Options]] →
