# Security

## Directory binds

- **LDAPS certificate validation is ON by default.** If a DC's certificate isn't trusted or doesn't match
  the host/IP you connect to, you can enable **"Ignore cert errors (insecure)"** in the connection dialog —
  this bypasses MITM protection, so use it only on a trusted network.
- **Non-LDAPS connections use Kerberos/NTLM with signing and sealing** — the channel is encrypted and signed.
- Binds always use the **domain FQDN + the credentials you enter**, never the machine's own domain context
  or the signed-in Windows identity.

## Credentials & secrets

- Credentials are stored (optionally) in the **Windows Credential Manager**, per Windows user and encrypted at
  rest by the OS. There are **two** of them, and a clean-up that forgets the second leaves a password behind:
  the domain bind under `UnifiedDirectoryManager:<domain>`, and the **Entra Connect sync account**
  (Settings ▸ Entra Connect) under `UnifiedDirectoryManager:entra-sync:<server>` — a separate namespace on
  purpose, so a sync server named like a domain can't collide with a bind credential. View both with
  `control /name Microsoft.CredentialManager`.
- **Passwords are never written to the log.** The log records usernames, servers, DNs, and each change that
  was applied — the attribute's friendly name and the **new** value (`Set "Department" = Finance`). It is a
  record of what was written, **not** a before/after diff: the prior value isn't captured, so the log won't
  tell you what to put back. A local audit trail under your profile, and no more than that.
- **A log of a save does hold previous values** *(2.3.11.)*. It is a separate file, written only when the
  operator ticks **Save a log of these changes**, wherever they choose. It names the object, the accounts that
  saved it, and every old and new value, so treat it as you would the directory data in it. The value of any
  attribute whose name marks it as secret (*password*, *pwd*, *secret*, *credential*, which covers LAPS) is
  replaced with "(not recorded)", as in the creation record.
- **No secret ever reaches a PowerShell command line.** Two different routes, for two different reasons:
  the **Exchange Online access token** is written to the hosted `pwsh` process's **stdin** (base64 JSON, on
  the connect message); the **Entra Connect delta sync** feeds its *script* over stdin but hands any supplied
  password to the child through its **environment** (`UDM_SYNC_USER` / `UDM_SYNC_PW`), because a value
  interpolated into script text would be captured by PowerShell script-block and transcription logging
  (Event 4104) on the sync server. The script clears `UDM_SYNC_PW` before it invokes anything remotely, and
  `UseShellExecute=false` keeps the environment private to that process tree. Only the server hostname goes
  into the script text, inside a single-quoted literal that the escaper keeps un-escapable.
- **CSV export neutralizes spreadsheet formula-injection** — every export goes through one encoder, which
  prefixes an apostrophe to any value starting `=`, `+`, `-`, `@` **or a tab**, so Excel and Sheets read it as
  text. The bulk-create password export contains plaintext passwords by design — the window says so, the
  export asks you to confirm it, and you store the file securely.

## Cloud (Entra ID)

- Sign-in is an **interactive browser** flow (public client, PKCE, **no client secret** stored in the app).
- The Exchange Online token is **borrowed** from that same sign-in (scope
  `https://outlook.office365.com/.default`) — no separate credential.
- Grant only the delegated permissions you use. Creating Entra security and Microsoft 365 groups and managing
  their membership uses the **`Group.ReadWrite.All`** scope the app already requests — `Group.Create` is
  application-only and can't be requested as a delegated scope, so there is no narrower option.

## Renaming

*(2.3.10.)* Renaming changes identifying values, so it is worth knowing exactly what it writes and needs.

- **Active Directory.** One modify of the changed attributes (`givenName`, `sn`, `displayName`, and when
  asked `sAMAccountName`, `userPrincipalName`, `mail`, `proxyAddresses`, `mailNickname`), then a modify-DN
  of the object in place for its `cn`. The operator needs write access to those attributes and the right to
  rename the object in its OU. The SID and objectGUID never change, so group memberships, permissions, the
  mailbox and licences carry over.
- **Old addresses** are kept as aliases by default, so mail to them still arrives. Removing them is an explicit
  choice with a warning, because mail sent to a removed address is rejected.
- **Microsoft 365.** A group that is not synced is renamed through Graph (`Group.ReadWrite.All`, already
  requested) or Exchange Online (the roles in the table below). The checks before a rename read the tenant's
  verified domains through `Organization.Read.All`, also already requested. No new permission was added.
- **Logged.** Every rename writes one log line with the old and new value of each name and address.

## Exchange Online

The Entra permission is **`Exchange.Manage`** with admin consent (not `Exchange.ManageV2`). What that
permission lets the signed-in admin do is then decided by **Exchange RBAC**, and 2.3.0 widened what the app
writes, so the roles it needs went up with it:

| What the app is doing | Role the signed-in admin needs |
|---|---|
| **Reading** mailboxes and distribution groups | **Recipient Management** (or Exchange Administrator) |
| **Changing a distribution group** — its membership **or** its settings | additionally **Organization Management**, or **Security Group Creation and Membership** |
| **Creating** a distribution list or mail-enabled security group | the **Distribution Groups** management role |
| **Mailbox actions** — convert, forwarding, delegates | **Recipient Management** (or Exchange Administrator) — the same bar as before; these are the same cmdlets, now reachable from a second place |

**Distribution-group writes pass `-BypassSecurityGroupManagerCheck`, and that is worth understanding on a
security page.** Exchange normally lets only a group's **managers** — its `ManagedBy` owners — change it. In
practice a group's owner is very often a **role group** that no individual is a "manager of", so without the
switch every edit fails for a reason that has nothing to do with the edit. With it, **an Exchange admin who
holds the role can change a group they don't own, and the group's owners are neither consulted nor
notified**. Treat a distribution group's owner list as documentation of who is responsible for it, **not** as
an access control: the role is the access control. The switch is passed on adding a member, removing a
member, and saving group settings; it is **not** passed on creating a group.

Two consequences of that trade worth keeping in view:

- Anyone you grant **Organization Management** or **Security Group Creation and Membership** to can edit
  **any** distribution group in the tenant through this app, not only their own.
- The app's own log records every write — see [Troubleshooting](Troubleshooting) for where the log lives.
  That is a local audit trail under the operator's profile; it is not a substitute for tenant-side auditing.

**Writes** against **directory-synced** objects are refused before they are attempted — reading them is
unaffected. That limits what these roles reach in a hybrid org: Exchange Online rejects every write against a
synced object anyway, so those changes have to be made in Active Directory, under AD's own delegation. See
[Exchange Online](Exchange-Online).

The exact role required to *use* `-BypassSecurityGroupManagerCheck` is recorded in the project's plan as
**still to be validated against a live tenant**. If a group edit fails on permissions, that is the first
thing to check.

## Dependency hygiene

Dependencies are scanned with `dotnet list package --vulnerable` (clean at release). The app ships
self-contained, so the bundled .NET runtime version is fixed per release — rebuild/republish to pick up
runtime security updates.
