The **RD Gateway** page is for reaching a computer through an RD Gateway server, as many companies require from outside their network. Settings marked *(advanced)* show only with "Show advanced settings". [[Connection and Security|Connection-and-Security]] says more about sign-in.

rustytsc's RD Gateway support is built, but it isn't tested yet (see [[Roadmap]]).

Most settings on this page do nothing, and are greyed out, while "Use an RD Gateway server" is "Don't use an RD Gateway server" or "Detect the settings automatically".

## Using a gateway

**Use an RD Gateway server** chooses whether the connection goes through a gateway:
- "Don't use an RD Gateway server", the default, connects straight to the computer.
- "Always use this RD Gateway server" always goes through the gateway below. This is what you usually need from outside a company network.
- "Use it if a direct connection fails" tries to connect directly first, then through the gateway. Choose it to reach computers on your own network without the gateway.
- "Detect the settings automatically" uses the gateway that your company's settings name.
- "Don't use an RD Gateway server (bypass for local addresses)" never uses a gateway either; some files name it so.

**Server name** is the name of the gateway that your company gives you, such as `gateway.example.com`. All the connection's traffic passes through it. The `/g` switch sets it for one connection.

**Settings** *(advanced)* chooses between "Use the default settings", the gateway settings your company provides (the default), and "Use these settings", the settings on this page.

## Signing in to the gateway

**Logon method** is how you sign in to the gateway:
- "Allow me to select later", the default, asks you when you connect.
- "Ask for password (NTLM)" signs in with a user name and password.
- "Use my local credentials" uses the account you are signed in with here.
- "Basic" sends a user name and password in the simplest form. Use it only over an encrypted connection.
- "Cookie" uses a token that your company's sign-in page provides.
- "Smart card" is mstsc's choice. Smart card logon isn't supported yet (see [[Roadmap]]).

> ⚠ "Basic" sends the gateway your password in a simple form. It is safe only over the encrypted connection to a gateway you trust. Prefer one of the other choices.

**Use my RD Gateway credentials for the remote computer** lets you type your password once: the password you give the gateway also signs you in to the computer. It is on by default. Turn it off to sign in to the gateway and to the computer separately.

> ⚠ When it is on, the gateway's password is also sent to the computer. Both must be trusted with it. Turn it off unless you trust both.

## Brokers and Kerberos

Both of these are *(advanced)*, and off by default.

**Use the redirection server name** is for a connection broker that sends you on to another computer. On, rustytsc connects to that computer by its name. Off, it uses the address the broker gives.

**The gateway is a KDC proxy** sends Kerberos sign-ins through the gateway too, for when the Kerberos sign-in server can't be reached directly. The [[Advanced Options|Advanced-Options]] page has the other Kerberos settings.

## How to reach the gateway

All of these are *(advanced)*, and on by default. They say which ways rustytsc may use to reach the gateway.

**HTTP transport** reaches the gateway over HTTPS, as almost all gateways expect.

**WebSocket over HTTP** reaches the gateway through a WebSocket, which some gateways and proxies prefer.

**RPC transport (older gateways)** reaches very old gateways, from the Windows Server 2008 era, in their own way. Newer gateways don't need it.

**UDP transport** uses a faster UDP path through the gateway when the gateway offers one. Off, the default, everything goes over the regular connection. It is new in 1.5.0 and hasn't been tried with a real gateway yet.

## Kept from mstsc, no effect here

**Brokering type** *(advanced)* lets the gateway's broker pick which computer you land on. rustytsc doesn't support brokered gateways of that kind, so the setting does nothing. Leave it as your connection file has it.

## Reference

Every setting on this page, with its line in an `.rdp` file, the switch that sets it for one connection, and its default. [[Connection Options|Connection-Options]] explains the columns.

<!-- generated -->
| Setting | In a connection file | Switch | Default | Protocols |
|---|---|---|---|---|
| Use an RD Gateway server | `gatewayusagemethod:i:N` |  | "Don't use an RD Gateway server" | RDP |
| Server name | `gatewayhostname:s:TEXT` | `/g` | Empty | RDP |
| Logon method | `gatewaycredentialssource:i:N` |  | "Allow me to select later" | RDP |
| Settings *(advanced)* | `gatewayprofileusagemethod:i:N` |  | "Use the default settings" | RDP |
| Use my RD Gateway credentials for the remote computer | `promptcredentialonce:i:1` |  | On | RDP |
| Use the redirection server name *(advanced)* | `use redirection server name:i:1` |  | Off | RDP |
| The gateway is a KDC proxy *(advanced)* | `rdgiskdcproxy:i:1` |  | Off | RDP |
| HTTP transport *(advanced)* | `rustytsc gateway http:i:1` |  | On | RDP |
| WebSocket over HTTP *(advanced)* | `rustytsc gateway websocket:i:1` |  | On | RDP |
| RPC transport (older gateways) *(advanced)* | `rustytsc gateway rpc:i:1` |  | On | RDP |
| UDP transport *(advanced)* | `rustytsc gateway udp:i:1` |  | Off | RDP |
| Brokering type *(advanced)* | `gatewaybrokeringtype:i:1` |  | Off | RDP |
<!-- /generated -->

---

← [[Advanced Options|Advanced-Options]] · [[All options|Connection-Options]] · [[RemoteApp Options|RemoteApp-Options]] →
