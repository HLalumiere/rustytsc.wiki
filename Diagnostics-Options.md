The **Diagnostics** page adds detail to a session's log, for reporting a problem. Most people never need to change it: leave it empty unless you are tracking down a problem, or someone asks you for a detailed log. Every setting here is *(advanced)*, so the page shows only with "Show advanced settings". [[Troubleshooting]] says where the log is and how to report a bug.

## Logging

**Debug topics** writes extra detail about some parts of the session to its log. Type the topics separated by commas, such as `window,frames`:
- `clip`: the clipboard;
- `audio`: sound. It also records the first 10 seconds of each sound stream to files in the temporary folder;
- `stats`: performance figures;
- `window` and `frames`: windows and drawing;
- `rail`: RemoteApp;
- `cursor`: pointer shapes;
- `host`: tabs and the app's windows.

Leave it empty, the default, for normal logging. [[Command Line|Command-Line]], under `--debug`, says what each topic logs.

**FreeRDP log level** is how much FreeRDP, the library rustytsc connects with, writes to the log. From the most to the least: "Trace", "Debug", "Info", "Warnings", "Errors", "Fatal errors" and "Off". The default, "FreeRDP's default", writes warnings and errors. "Trace" writes everything, and the log gets very large.

> ⚠ "Trace" and "Debug" logs can hold details of your session, such as what you copied to the clipboard. Read a log before you share it, and delete it afterwards.

**FreeRDP log filter** turns up the detail for chosen parts of FreeRDP only. For example, `com.freerdp.channels.rdpsnd.*:DEBUG` adds detail about sound. Leave it empty, the default, for none.

**Log file** writes the log to this file instead of the usual place, `~/.local/state/rustytsc/logs`. The log is added to the end of the file, and only you can read the file. Leave it empty, the default, for the usual place.

Each of these has a switch of the same name for one connection: `--debug`, `--log-level`, `--log-filter` and `--log-file`.

From an `.rdp` file rustytsc didn't save, all four settings are dropped: a file from someone else can't make your session write a detailed log, or write to a file of its choice.

## Reference

Every setting on this page, with its line in an `.rdp` file, the switch that sets it for one connection, and its default. [[Connection Options|Connection-Options]] explains the columns.

<!-- generated -->
| Setting | In a connection file | Switch | Default | Protocols |
|---|---|---|---|---|
| Debug topics *(advanced)* | `rustytsc debug:s:TEXT` | `--debug` | Empty | RDP, VNC |
| FreeRDP log level *(advanced)* | `rustytsc log level:s:TEXT` | `--log-level` | "FreeRDP's default" | RDP |
| FreeRDP log filter *(advanced)* | `rustytsc log filter:s:TEXT` | `--log-filter` | Empty | RDP |
| Log file *(advanced)* | `rustytsc log file:s:PATH` | `--log-file` | Empty | RDP, VNC |
<!-- /generated -->

---

← [[Graphics Options|Graphics-Options]] · [[All options|Connection-Options]]
