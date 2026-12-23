The **RemoteApp** page runs one remote program in windows of its own on your desktop, instead of showing the whole remote desktop. Settings marked *(advanced)* show only with "Show advanced settings". [[RemoteApp]] shows how the program's windows look and behave.

All settings on this page except the first do nothing, and are greyed out, until "Start a program instead of a desktop" is on.

## The program

**Start a program instead of a desktop** shows one program's windows instead of the whole remote desktop. The program runs in its own windows beside your local ones, as if it were installed here. It is off by default: you see the whole remote desktop.

**Program** is the program to run. Give its name as the server publishes it (`||name`), or its full path on the remote computer. Your administrator can tell you which. The `--app` switch sets it for one connection.

**Arguments** are extra words passed to the program when it starts, such as a file name or an option. Leave it empty for none. The `--app-args` switch sets it for one connection.

**Name** is a friendly name shown while the program starts. It doesn't change which program runs.

**File to open** *(advanced)* is a file on the remote computer that the program opens as it starts. Leave it empty to just start the program.

## Less common settings

All of these are *(advanced)*.

**Expand variables in the arguments on the server** fills in `%VARIABLES%` in the arguments on the remote computer. For example, `%USERPROFILE%` becomes your folder there. It is on by default. Off, they are filled in here, or not at all.

**Expand variables in the working folder on the server** does the same for the program's working folder. It is on by default.

**Program ID** is the published program's ID, from your company's list of RemoteApp programs. It is usually filled in for you.

**Skip the RemoteApp capability check** starts the program even if the remote computer doesn't say it can run single programs. It is off by default: rustytsc refuses to start the program on such a computer.

## Kept from mstsc, no effect here

**Inject mouse moves** *(advanced)* sends pointer moves over a program's windows as real mouse moves, which some programs need for hover effects. FreeRDP, which rustytsc is built on, doesn't support it, so the setting does nothing.

## Reference

Every setting on this page, with its line in an `.rdp` file, the switch that sets it for one connection, and its default. [[Connection Options|Connection-Options]] explains the columns.

<!-- generated -->
| Setting | In a connection file | Switch | Default | Protocols |
|---|---|---|---|---|
| Start a program instead of a desktop | `remoteapplicationmode:i:1` |  | Off | RDP |
| Program | `remoteapplicationprogram:s:TEXT` | `--app` | Empty | RDP |
| Arguments | `remoteapplicationcmdline:s:TEXT` | `--app-args` | Empty | RDP |
| Name | `remoteapplicationname:s:TEXT` |  | Empty | RDP |
| File to open *(advanced)* | `remoteapplicationfile:s:TEXT` |  | Empty | RDP |
| Expand variables in the arguments on the server *(advanced)* | `remoteapplicationexpandcmdline:i:1` |  | On | RDP |
| Expand variables in the working folder on the server *(advanced)* | `remoteapplicationexpandworkingdir:i:1` |  | On | RDP |
| Program ID *(advanced)* | `remoteapplicationguid:s:TEXT` |  | Empty | RDP |
| Skip the RemoteApp capability check *(advanced)* | `disableremoteappcapscheck:i:1` |  | Off | RDP |
| Inject mouse moves *(advanced)* | `remoteappmousemoveinject:i:1` |  | Off | RDP |
<!-- /generated -->

---

← [[RD Gateway Options|RD-Gateway-Options]] · [[All options|Connection-Options]] · [[Security Options|Security-Options]] →
