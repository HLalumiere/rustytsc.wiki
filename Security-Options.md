The **Security** page sets how you sign in and how the connection is protected. Every setting on it is *(advanced)*: it shows only with "Show advanced settings". The defaults suit most computers, and most people never need to change them. [[Connection and Security|Connection-and-Security]] says more about sign-in and certificates, and [[Advanced Options|Advanced-Options]] has the certificate check and the Kerberos settings.

Most settings on this page are dropped from an `.rdp` file rustytsc didn't save, because they could weaken security: "Network Level Authentication (CredSSP)", "Security layer", "Authentication packages", and everything under Protocols.

## Signing in

**Network Level Authentication (CredSSP)** has you sign in before the remote session starts. It is on by default; it is safer, and most computers require it. Off, you sign in on the remote computer's own sign-in screen.

> ⚠ Off, the computer shows its sign-in screen to anyone who connects, and its identity is checked less. Keep it on.

**Security layer** chooses how rustytsc and the computer agree on the protection:
- "Negotiate", the default, agrees with the computer on the safest protection both support.
- "Don't negotiate" starts straight away with the strongest protection turned on under Protocols. It is for computers that mishandle the negotiation.

> ⚠ "Don't negotiate" skips the check that both sides agree on the protection. Use it for old computers only, and keep "Negotiate" otherwise.

**Authentication packages** chooses which sign-in methods may be used, such as `kerberos`, or `!ntlm` to refuse the older NTLM. Leave it empty to allow the usual ones. rustytsc uses Kerberos when you connect by host name.

> ⚠ NTLM lets an impostor capture a form of your password, which it can then try to crack. `!ntlm` refuses it.

## Keeping your password off the remote computer

Both of these are off by default. Off, you sign in normally.

**Restricted Admin mode** keeps your password here: you sign in as an administrator without the remote computer receiving your password. Things that need your password on the remote computer, such as network shares, won't work. The `/restrictedAdmin` switch turns it on for one connection.

**Remote Credential Guard** also keeps your password here, but the remote computer can still reach network resources as you. The `/remoteGuard` switch turns it on for one connection.

## On a shared computer

**Public computer** remembers nothing on this computer: no passwords, no certificate answers, no recent computers. Turn it on when you use a shared or public computer. It is off by default. The `/public` switch turns it on for one connection.

> ⚠ Off, passwords and certificate decisions are kept on this computer. Turn it on when other people use this computer.

## Microsoft Entra ID

**Microsoft Entra ID sign-in** is for signing in with a Microsoft Entra ID (work or school) account, through Microsoft's sign-in page. It is off by default: you sign in with a user name and password. rustytsc doesn't support Entra ID sign-in yet (see [[Roadmap]]).

## Protocols

These settings choose which kinds of protection rustytsc offers the computer. Change them only to reach an old computer that fails otherwise.

**NLA** offers Network Level Authentication: you sign in before the session starts. It is on by default, and safer.

> ⚠ Off, the computer shows its sign-in screen to anyone who connects, and its identity is checked less. Keep it on.

**TLS** offers TLS encryption, the usual protection. It is on by default.

> ⚠ Off, the usual encryption isn't offered, and only weaker kinds are left. Keep it on.

**Standard RDP security (legacy)** offers the old RDP encryption, for very old computers that have nothing better. It is off by default, so connections use TLS or NLA.

> ⚠ On, the old encryption can be broken, and someone between you and the computer could force the connection down to it. Keep it off.

**Extended NLA** lets the remote computer say right away whether you may sign in, before the session starts. It is on by default.

**RDSTLS** lets an RD Connection Broker sign you in with credentials that it provides. It is off by default.

### TLS versions and strength

These three do nothing, and are greyed out, while "TLS" is off.

**Oldest TLS version** is the oldest TLS version accepted:
- "TLS 1.0" and "TLS 1.1" accept even very old encryption, for old computers.
- "TLS 1.2", the default, accepts only modern encryption, as most computers have.
- "TLS 1.3" accepts only the newest encryption.

> ⚠ TLS 1.0 and 1.1 have known weaknesses. Accept them only for an old computer that has nothing newer, and keep "TLS 1.2" otherwise.

**Newest TLS version** is the newest TLS version offered. "The newest both sides have", the default, uses the best encryption both computers support. Choose an older version only for a computer that fails with newer ones.

**TLS security level** is how strict rustytsc is about encryption keys and methods, from 0 to 5. The default is 2. At 0 it accepts anything; 1 or 2 refuse weak keys and methods, and higher levels refuse more. Lower it only to reach an old computer that fails otherwise.

> ⚠ 0 accepts weak keys and methods that someone between you and the computer could break. Keep 2 or higher.

## Kept from mstsc, no effect here

Both of these are mstsc's, and kept in the file for it. They do nothing in rustytsc:
- **The computer is Entra ID joined**: FreeRDP, which rustytsc is built on, decides this from the sign-in.
- **Always a new session process**: every connection already runs in its own process here.

## Reference

Every setting on this page, with its line in an `.rdp` file, the switch that sets it for one connection, and its default. [[Connection Options|Connection-Options]] explains the columns.

<!-- generated -->
| Setting | In a connection file | Switch | Default | Protocols |
|---|---|---|---|---|
| Encryption | `vnc security:i:N` |  | "Use it when the server has it" | VNC |
| Connect to a server that asks for no sign-in | `vnc allow none:i:1` |  | Off | VNC |
| Network Level Authentication (CredSSP) *(advanced)* | `enablecredsspsupport:i:1` |  | On | RDP |
| Security layer *(advanced)* | `negotiate security layer:i:N` |  | "Negotiate" | RDP |
| Microsoft Entra ID sign-in *(advanced)* | `enablerdsaadauth:i:1` |  | Off | RDP |
| The computer is Entra ID joined *(advanced)* | `targetisaadjoined:i:1` |  | Off | RDP |
| Restricted Admin mode *(advanced)* | `restricted administrative mode:i:1` | `/restrictedAdmin` | Off | RDP |
| Remote Credential Guard *(advanced)* | `redirectedauthentication:i:1` | `/remoteGuard` | Off | RDP |
| Public computer *(advanced)* | `public mode:i:1` | `/public` | Off | RDP |
| Always a new session process *(advanced)* | `disableconnectionsharing:i:1` |  | Off | RDP |
| Authentication packages *(advanced)* | `rustytsc authentication packages:s:TEXT` |  | Empty | RDP |
| NLA *(advanced)* | `rustytsc nla:i:1` |  | On | RDP |
| TLS *(advanced)* | `rustytsc tls:i:1` |  | On | RDP |
| Standard RDP security (legacy) *(advanced)* | `rustytsc rdp security:i:1` |  | Off | RDP |
| Extended NLA *(advanced)* | `rustytsc extended nla:i:1` |  | On | RDP |
| RDSTLS *(advanced)* | `rustytsc rdstls:i:1` |  | Off | RDP |
| Oldest TLS version *(advanced)* | `rustytsc tls min version:i:N` |  | "TLS 1.2" | RDP |
| Newest TLS version *(advanced)* | `rustytsc tls max version:i:N` |  | "The newest both sides have" | RDP |
| TLS security level *(advanced)* | `rustytsc tls security level:i:N` |  | 2 | RDP |
<!-- /generated -->

---

← [[RemoteApp Options|RemoteApp-Options]] · [[All options|Connection-Options]] · [[Network Options|Network-Options]] →
