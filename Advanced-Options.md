The **Advanced** page holds how rustytsc checks the remote computer's identity, and the settings for signing in with Kerberos. Settings marked *(advanced)* show only with "Show advanced settings". [[Connection and Security|Connection-and-Security]] says more about certificates and sign-in.

## Checking the computer's identity

When you connect, the remote computer shows a certificate that proves who it is. These settings say what happens when that proof doesn't hold.

**If server authentication fails** chooses what rustytsc does when it can't check the computer's identity:
- "Warn me", the default, asks you first and shows the certificate. You decide whether to connect.
- "Do not connect" refuses to connect unless the identity checks out.
- "Connect and don't warn me" connects without asking.

> ⚠ "Connect and don't warn me" connects to whatever answers, even an impostor. That impostor then receives your password and sees everything you do. Keep "Warn me", or choose "Do not connect".

When this setting comes from an `.rdp` file rustytsc didn't save, it is applied, but it can't turn the check off: "Connect and don't warn me" becomes "Warn me".

**Accept these certificates** *(advanced)* lists certificates that rustytsc accepts without asking. Use it for a computer with a self-signed certificate that you have checked. Write each certificate as `sha256:` followed by its fingerprint, and separate them with commas. It is empty by default. The `--cert-fingerprint` switch sets it for one connection.

> ⚠ A certificate listed here is trusted without asking. List only fingerprints that you have checked with the computer's owner.

This setting is dropped from an `.rdp` file rustytsc didn't save.

## Signing in with Kerberos

rustytsc signs in with Kerberos when you connect to a computer by its host name. Usually this needs no settings: rustytsc uses this computer's own Kerberos settings. Use these settings only when your administrator tells you to. All of them are *(advanced)*, and all are empty by default.

Using Kerberos with a real domain, and the KDC proxy, are still to be tested (see [[Roadmap]]).

### Reaching the sign-in server

**KDC proxy** is for a network where the Kerberos sign-in server (the KDC) can't be reached from here. Give the HTTPS proxy that your administrator provides. Leave it empty otherwise.

**Realm** is the Kerberos realm that your account belongs to. It is usually your domain in capitals, such as `EXAMPLE.COM`. Leave it empty to use this computer's Kerberos settings.

**KDC URL** is the Kerberos sign-in server to ask, as a URL, such as `https://kdc.example.com/KdcProxy`. Leave it empty to use this computer's Kerberos settings.

### Tickets and keys

**Credential cache** is where your Kerberos tickets are kept, such as `FILE:/tmp/krb5cc_1000`. Set it if you signed in with `kinit` and the tickets are not in the usual place. Leave it empty for this computer's usual place.

**Keytab** is a file that signs you in without a password, as services do. Leave it empty to sign in with a password.

> ⚠ A keytab signs in without a password. Anyone who can read the file can sign in as you. Keep the file private.

**FAST armor cache** is a ticket cache that protects the Kerberos sign-in itself (FAST). Set it only if your domain requires FAST. Leave it empty otherwise.

Realm, KDC URL, Credential cache, Keytab and FAST armor cache are dropped from an `.rdp` file rustytsc didn't save: they could weaken security or touch files on this computer.

### How long a ticket lasts

Leave these empty to use your domain's usual values.

**Ticket lifetime** is how long a new Kerberos ticket lasts, such as `10h`.

**Ticket start time** is when a new ticket starts being valid, if not right away.

**Renewable lifetime** is how long a ticket can keep being renewed without signing in again, such as `7d`.

## Reference

Every setting on this page, with its line in an `.rdp` file, the switch that sets it for one connection, and its default. [[Connection Options|Connection-Options]] explains the columns.

<!-- generated -->
| Setting | In a connection file | Switch | Default | Protocols |
|---|---|---|---|---|
| If server authentication fails | `authentication level:i:N` |  | "Warn me" | RDP |
| Accept these certificates *(advanced)* | `rustytsc certificate fingerprints:s:TEXT` | `--cert-fingerprint` | Empty | RDP, VNC |
| KDC proxy *(advanced)* | `kdcproxyname:s:TEXT` |  | Empty | RDP |
| Realm *(advanced)* | `rustytsc kerberos realm:s:TEXT` |  | Empty | RDP |
| KDC URL *(advanced)* | `rustytsc kerberos kdc:s:TEXT` |  | Empty | RDP |
| Credential cache *(advanced)* | `rustytsc kerberos cache:s:PATH` |  | Empty | RDP |
| Keytab *(advanced)* | `rustytsc kerberos keytab:s:PATH` |  | Empty | RDP |
| FAST armor cache *(advanced)* | `rustytsc kerberos armor:s:PATH` |  | Empty | RDP |
| Ticket lifetime *(advanced)* | `rustytsc kerberos lifetime:s:TEXT` |  | Empty | RDP |
| Ticket start time *(advanced)* | `rustytsc kerberos start time:s:TEXT` |  | Empty | RDP |
| Renewable lifetime *(advanced)* | `rustytsc kerberos renewable lifetime:s:TEXT` |  | Empty | RDP |
<!-- /generated -->

---

← [[Experience Options|Experience-Options]] · [[All options|Connection-Options]] · [[RD Gateway Options|RD-Gateway-Options]] →
