The **Network** page sets how rustytsc talks to the network: UDP or TCP only, how long it waits, how it notices a lost connection, a proxy, and the name the remote computer sees for yours. Every setting here is *(advanced)*, so the page shows only with "Show advanced settings". [[Connection and Security|Connection-and-Security]] says more about the UDP transport and reconnecting.

## UDP or TCP only

**TCP only** keeps everything on the regular TCP connection. Off, the default, the session moves the picture, sound and other channels to a faster UDP path when the remote computer offers one, as mstsc does. Turn it on if a firewall blocks UDP. UDP is never used through a gateway or a proxy. The `--tcp-only` switch does the same for one connection.

## Waiting for the computer

**Connect timeout** is how long rustytsc waits for the remote computer to answer before it gives up, in milliseconds. The default is 15000 (15 seconds). Raise it for slow or distant networks.

**Acknowledgement timeout** is how long data may go unanswered before the connection counts as lost, in milliseconds. The default is 9000 (9 seconds). Raise it on networks with long pauses.

## Noticing a lost connection

**TCP keepalive** checks an idle connection now and then. A dead connection is then noticed, and the checks keep the connection open through routers that drop quiet ones. It is on by default.

The next three settings tune these checks. They are greyed out while "TCP keepalive" is off.
- **Keepalive delay** is how long the connection may sit idle before the first check, in seconds. The default is 5. Make it shorter if a router drops quiet connections.
- **Keepalive interval** is the time between checks once they have started, in seconds. The default is 2.
- **Keepalive retries** is how many checks may go unanswered before the connection counts as lost. The default is 3. A higher number rides out longer breaks in the network.

A dropped connection reconnects by itself while "Reconnect if the connection is dropped" is on (see [[Experience Options|Experience-Options]]).

## Going through a proxy

**Proxy** connects through a proxy server instead of directly:
- "No proxy", the default: connect directly.
- "HTTP": go through a web proxy, as some company networks require.
- "SOCKS5": go through a SOCKS proxy, such as an SSH tunnel.

The next three settings are greyed out while "Proxy" is "No proxy". Your network's settings or your administrator give their values.
- **Proxy server** is the proxy's name or address, such as `proxy.example.com`.
- **Proxy port** is the proxy's port, such as 3128 for a web proxy or 1080 for SOCKS.
- **Proxy user name** is your user name for the proxy, if it asks you to sign in. Leave it empty if it doesn't.

From an `.rdp` file rustytsc didn't save, all four proxy settings are dropped, because a proxy someone else chose could weaken security. Set the proxy yourself, in the dialog or in the [[connection manager|Connection-Manager]].

## How the remote computer names yours

**Client name** is the name the remote computer sees for this computer, for example in its list of sessions and for printers. It can be 15 characters at most. Leave it empty, the default, to use this computer's own name.

## Reference

Every setting on this page, with its line in an `.rdp` file, the switch that sets it for one connection, and its default. [[Connection Options|Connection-Options]] explains the columns.

<!-- generated -->
| Setting | In a connection file | Switch | Default | Protocols |
|---|---|---|---|---|
| TCP only *(advanced)* | `rustytsc tcp only:i:1` | `--tcp-only` | Off | RDP |
| Connect timeout *(advanced)* | `rustytsc connect timeout:i:N` |  | 15000 ms | RDP |
| Acknowledgement timeout *(advanced)* | `rustytsc ack timeout:i:N` |  | 9000 ms | RDP |
| TCP keepalive *(advanced)* | `rustytsc keepalive:i:1` |  | On | RDP |
| Keepalive delay *(advanced)* | `rustytsc keepalive delay:i:N` |  | 5 s | RDP |
| Keepalive interval *(advanced)* | `rustytsc keepalive interval:i:N` |  | 2 s | RDP |
| Keepalive retries *(advanced)* | `rustytsc keepalive retries:i:N` |  | 3 | RDP |
| Proxy *(advanced)* | `rustytsc proxy type:i:N` |  | "No proxy" | RDP |
| Proxy server *(advanced)* | `rustytsc proxy host:s:TEXT` |  | Empty | RDP |
| Proxy port *(advanced)* | `rustytsc proxy port:i:N` |  | 0 | RDP |
| Proxy user name *(advanced)* | `rustytsc proxy user:s:TEXT` |  | Empty | RDP |
| Client name *(advanced)* | `rustytsc client name:s:TEXT` |  | Empty | RDP |
<!-- /generated -->

---

← [[Security Options|Security-Options]] · [[All options|Connection-Options]] · [[Graphics Options|Graphics-Options]] →
