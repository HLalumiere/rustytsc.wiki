rustytsc is a Wayland-native Remote Desktop (RDP) client for Linux, made to match (and exceed!) Windows' `mstsc.exe`. This wiki is its manual. The [README](https://github.com/HLalumiere/rustytsc#readme) gives the overview.

Everything here was tested live against a Windows 11 host on WSLg, unless it says otherwise.

## Start
- **[[Installing]]:** the packages for Ubuntu, Fedora and Flatpak.
- **[[Getting Started|Getting-Started]]:** the first connection, from the dialog or the manager.

## The app
`rustytsc` is the app you start from your desktop's menu.
- **[[Connection Dialog|Connection-Dialog]]:** mstsc's dialog, with every setting.
- **[[Connection Manager|Connection-Manager]]:** your connections in groups, in an encrypted directory.
- **[[Tabs and Windows|Tabs-and-Windows]]:** sessions in the manager's tabs or in windows of their own.
- **[[Preferences]]:** what the app opens with, the notification area, the directory's password.

## Sessions
Each connection runs in a `rustytsc-session` process of its own.
- **[[Display and Full Screen|Display-and-Full-Screen]]:** windows, full screen, several monitors, scaling.
- **[[Graphics and Performance|Graphics-and-Performance]]:** drawing on the GPU, H.264 video.
- **[[Input and Keyboard|Input-and-Keyboard]]:** keyboard, mouse, cursors and shortcuts.
- **[[Redirection]]:** clipboard, sound, microphone, drives, printers, cameras, USB devices.
- **[[RemoteApp]]:** remote programs in windows of their own.

## Connections
- **[[Connection and Security|Connection-and-Security]]:** sign-in, certificates, untrusted files, saved credentials.
- **[[Connection Options|Connection-Options]]:** every setting of a connection, page by page as in the dialog.
- **[[RDP Files|RDP-Files]]:** the `.rdp` format and how rustytsc reads it.
- **[[VNC Connections|VNC-Connections]]:** connecting to VNC servers, from the command line for now.
- **[[Command Line|Command-Line]]:** every switch of both programs.

## Help
- **[[Troubleshooting]]:** logs, debug switches, and how to report a bug.
- **[[Roadmap]]:** where it stands and what is left.

## Project
- **[[Development]]:** building, testing and packaging.
- **[[Credits]]:** the projects rustytsc is built on.
