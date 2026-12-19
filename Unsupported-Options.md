Keys of `.rdp` files that rustytsc doesn't act on, and why. A file can still hold them: rustytsc keeps them when it saves it, for mstsc.

## Not in the dialog

| Key | Why |
|---|---|
| `password` | Never stored in a file (the keyring or the connections directory holds it) |
| `pcb` | Hyper-V console connections aren't supported |
| `wvd endpoint pool` | Azure Virtual Desktop isn't supported |
| `geo` | Azure Virtual Desktop isn't supported |
| `armpath` | Azure Virtual Desktop isn't supported |
| `aadtenantid` | Azure Virtual Desktop isn't supported |
| `diagnosticserviceurl` | Azure Virtual Desktop isn't supported |
| `hubdiscoverygeourl` | Azure Virtual Desktop isn't supported |
| `activityhint` | Azure Virtual Desktop isn't supported |
| `endpointfedauth` | Azure Virtual Desktop isn't supported |
| `resourceprovider` | Azure Virtual Desktop isn't supported |
| `arm` | Azure Virtual Desktop isn't supported |
| `enablesuperpan` | FreeRDP reads it but no client here pans |
| `superpanaccelerationfactor` | FreeRDP reads it but no client here pans |
| `workspaceid` | FreeRDP's spelling of workspace id; RD Web feeds aren't supported yet |

## In the dialog, with no effect here

These show in the dialog with "no effect here" and the reason in their tooltip.

| Setting | Page | Key | Why |
|---|---|---|---|
| Maximize to the current displays | [Display](Display-Options) | `maximizetocurrentdisplays` | The compositor decides where windows go |
| One monitor when windowed | [Display](Display-Options) | `singlemoninwindowedmode` | A window always shows one monitor's worth here |
| Playback device | [Local Resources](Local-Resources-Options) | `audiooutputdevice` | Plays on the default output; choose it in the desktop's sound settings |
| Recording device | [Local Resources](Local-Resources-Options) | `audioinputdevice` | Records from the default input; choose it in the desktop's sound settings |
| DirectX | [Local Resources](Local-Resources-Options) | `redirectdirectx` | No DirectX on Linux |
| Workspace reconnect | [Experience](Experience-Options) | `enableworkspacereconnect` | RD Web workspaces aren't supported yet |
| Brokering type | [RD Gateway](RD-Gateway-Options) | `gatewaybrokeringtype` | Azure Virtual Desktop isn't supported |
| Inject mouse moves | [RemoteApp](RemoteApp-Options) | `remoteappmousemoveinject` | Not in FreeRDP |
| The computer is Entra ID joined | [Security](Security-Options) | `targetisaadjoined` | FreeRDP decides from the sign-in |
| Always a new session process | [Security](Security-Options) | `disableconnectionsharing` | Every connection is its own process here |

[[All options|Connection-Options]]
