Keys of `.rdp` files that rustytsc doesn't act on, and why. A file can still hold them: rustytsc keeps them when it saves it, for mstsc.

## Not in the dialog

| Key | Why |
|---|---|
| `password` | Never stored in a file (the keyring or the connections directory holds it) |
| `pcb` | Hyper-V console connections aren't supported |
| `wvd endpoint pool` | Cloud-brokered desktops aren't supported |
| `geo` | Cloud-brokered desktops aren't supported |
| `armpath` | Cloud-brokered desktops aren't supported |
| `aadtenantid` | Cloud-brokered desktops aren't supported |
| `diagnosticserviceurl` | Cloud-brokered desktops aren't supported |
| `hubdiscoverygeourl` | Cloud-brokered desktops aren't supported |
| `activityhint` | Cloud-brokered desktops aren't supported |
| `endpointfedauth` | Cloud-brokered desktops aren't supported |
| `resourceprovider` | Cloud-brokered desktops aren't supported |
| `arm` | Cloud-brokered desktops aren't supported |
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
| No Ctrl+Alt+Del before signing in | [Local Resources](Local-Resources-Options) | `disable ctrl+alt+del` | FreeRDP always tells the computer that Ctrl+Alt+Del isn't needed |
| Serial ports | [Local Resources](Local-Resources-Options) | `redirectcomports` | Serial ports can't be shared yet |
| Point of Service devices | [Local Resources](Local-Resources-Options) | `redirectposdevices` | Point of Service devices can't be shared yet |
| DirectX | [Local Resources](Local-Resources-Options) | `redirectdirectx` | No DirectX on Linux |
| Cursor shadow and blinking | [Experience](Experience-Options) | `disable cursor setting` | FreeRDP doesn't pass it on |
| Bitmap cache size | [Experience](Experience-Options) | `bitmapcachesize` | FreeRDP sizes its caches itself |
| Workspace reconnect | [Experience](Experience-Options) | `enableworkspacereconnect` | RD Web workspaces aren't supported yet |
| Settings | [RD Gateway](RD-Gateway-Options) | `gatewayprofileusagemethod` | The settings on this page are always used |
| Use the redirection server name | [RD Gateway](RD-Gateway-Options) | `use redirection server name` | FreeRDP follows the broker's choice |
| Brokering type | [RD Gateway](RD-Gateway-Options) | `gatewaybrokeringtype` | Cloud-brokered desktops aren't supported |
| Expand variables in the arguments on the server | [RemoteApp](RemoteApp-Options) | `remoteapplicationexpandcmdline` | The program gets its arguments as written |
| Expand variables in the working folder on the server | [RemoteApp](RemoteApp-Options) | `remoteapplicationexpandworkingdir` | The program gets its working folder as written |
| Inject mouse moves | [RemoteApp](RemoteApp-Options) | `remoteappmousemoveinject` | Not in FreeRDP |
| The computer is Entra ID joined | [Security](Security-Options) | `targetisaadjoined` | FreeRDP decides from the sign-in |
| Always a new session process | [Security](Security-Options) | `disableconnectionsharing` | Every connection is its own process here |

[[All options|Connection-Options]]
