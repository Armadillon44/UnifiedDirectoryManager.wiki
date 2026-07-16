# Troubleshooting

## Connecting

**Can't connect / tree won't populate (Entra-joined-only client).**
Enter a DC **hostname or IP** in **Primary DC** — DNS-SRV *Discover* only works if your client can reach the
domain's DNS. Confirm network line-of-sight to a domain controller (LDAP 389 / LDAPS 636).

**LDAPS certificate errors.**
The DC's certificate must be trusted and match the host/IP you connect to. On a trusted network you can
tick **"Ignore cert errors (insecure)"** in the connection dialog — this disables MITM protection, so use
it sparingly.

**Password reset / user-create leaves the account disabled.**
Setting a password uses ADSI `SetPassword`, which requires **LDAPS or a Kerberos sign/seal** channel. If the
channel doesn't permit it, the user is still created (disabled) and the result is reported.

## Exchange Online (ExOL)

**"Module could not be correctly formed. Please run Connect-ExchangeOnline again."**
Almost always a **permission/token** issue, not a code issue:
- The Entra app registration needs the **delegated `Exchange.Manage`** permission with **admin consent** —
  `Exchange.ManageV2` is **not** sufficient.
- After granting it, **sign out and back in** to Entra in the app so the token is reissued with the new scope.

**"Couldn't start PowerShell 7 (pwsh)" / module not found.**
Install **PowerShell 7** and the **`ExchangeOnlineManagement`** module on the machine
(`Install-Module ExchangeOnlineManagement`). The app finds `pwsh` on `PATH` or at
`%ProgramFiles%\PowerShell\7\pwsh.exe`. See [Exchange Online](Exchange-Online).

**Delegates show "none configured" but the portal shows some.**
Fixed in 2.0.0 — EXO v3 returns some properties as strings (`"True"`/`"False"`) and the app now compares
them correctly. If you still see this, confirm you're on 2.0.0 or later.

**A distribution-list / mail-enabled-security-group removal failed.**
The scenario step is now reported **failed** (the run still continues to later steps), and the log shows the
specific Exchange error per group. Common causes: the group is **on-prem-synced** (manage it on the AD side,
not in the cloud), EXO isn't connected/consented, or the identity couldn't be resolved. The log still records
which groups **were** removed, with the SMTP needed to re-add them.

**First ExOL action of a session is slow.**
The first mailbox look-up establishes the Exchange Online session (a few seconds); it's reused after that.

## Cloud (Entra) groups

**A cloud group won't remove.**
- **Dynamic** membership is rule-managed — edit the rule, not the membership.
- **Synced** groups are on-prem-mastered — manage them in AD.
- **Distribution lists / mail-enabled security groups** can't be changed via Graph — the app routes those to
  Exchange Online (needs the ExOL prerequisites).

## Building

**`wpftmp` `CS2001` / `CS1504` errors.**
Run `dotnet build-server shutdown`, then rebuild with `-nodeReuse:false`. Cleaning `obj/` + `bin/` also helps.

**Rebuilt but the app still runs old behavior.**
The running app **locks its DLL/exe**, so a build can't overwrite the deployed binary. **Close the app**,
rebuild, and confirm the deployed file's timestamp is fresh before testing.

## Logs

The rolling daily log is under `%APPDATA%\UnifiedDirectoryManager\Logs\` (open via **File ▸ View Log File…**
or **File ▸ Open Logs Folder**). It captures connection attempts/outcomes, every write, warnings, and
unhandled errors — the first place to look when something misbehaves. Passwords and TAPs are never logged.
