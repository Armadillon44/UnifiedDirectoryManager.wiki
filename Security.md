# Security

## Directory binds

- **LDAPS certificate validation is ON by default.** If a DC's certificate isn't trusted or doesn't match
  the host/IP you connect to, you can enable **"Ignore cert errors (insecure)"** in the connection dialog —
  this bypasses MITM protection, so use it only on a trusted network.
- **Non-LDAPS connections use Kerberos/NTLM with signing and sealing** — the channel is encrypted and signed.
- Binds always use the **domain FQDN + the credentials you enter**, never the machine's own domain context
  or the signed-in Windows identity.

## Credentials & secrets

- Credentials are stored (optionally) in the **Windows Credential Manager** under
  `UnifiedDirectoryManager:<domain>` — per Windows user, encrypted at rest by the OS. View them with
  `control /name Microsoft.CredentialManager`.
- **Passwords are never written to the log.** The log records usernames, servers, DNs, and the before/after
  of attribute changes — a local audit trail under your profile.
- **Secrets passed to PowerShell go via stdin, never the command line.** This applies to the Entra Connect
  delta sync (any supplied password) and to the Exchange Online access token. Inputs are escaped to prevent
  script injection.
- **CSV export neutralizes spreadsheet formula-injection** (`= + - @`) in exported values. The bulk-create
  password export contains plaintext passwords by design — it warns you, and you store it securely.

## Cloud (Entra ID)

- Sign-in is an **interactive browser** flow (public client, PKCE, **no client secret** stored in the app).
- The Exchange Online token is **borrowed** from that same sign-in (scope
  `https://outlook.office365.com/.default`) — no separate credential.
- Grant only the delegated permissions you use; for ExOL specifically, **`Exchange.Manage`** with admin
  consent plus an Exchange **Recipient Management** RBAC role (see [Exchange Online](Exchange-Online)).

## Dependency hygiene

Dependencies are scanned with `dotnet list package --vulnerable` (clean at release). The app ships
self-contained, so the bundled .NET runtime version is fixed per release — rebuild/republish to pick up
runtime security updates.
