# Getting Started

## Download & run

1. Open the [latest release](../../releases/latest) and download the executable for your CPU:
   - `UnifiedDirectoryManager-<version>-win-x64.exe` — 64-bit Intel/AMD (most PCs).
   - `UnifiedDirectoryManager-<version>-win-arm64.exe` — ARM64 (Snapdragon / Surface Pro X).
2. Put it anywhere and double-click it. It's **self-contained** — the .NET runtime is bundled, so no
   install is required. Windows SmartScreen may prompt on first run of a newly-downloaded exe.

There is **no installer needed**. The exe is portable; your data follows your Windows profile (below).

## Connecting to a domain

No domain join is required — every operation binds with the **domain FQDN + the credentials you enter**,
not the machine's own context. This works from **Entra-joined-only** clients as long as they can reach a
domain controller.

1. **Domain (FQDN)** — e.g. `corp.example.com`.
2. **Primary DC** — a DC **hostname or IP** (required on Entra-only clients). *Discover* tries DNS-SRV and
   fills this in if your client can reach the domain's DNS; it's a best-effort convenience.
3. **Fall-back DCs** — optional, one per line; tried in order after the primary.
4. **Username** — `DOMAIN\user` or `user@domain`.
5. Optional: **LDAPS** (port 636) and **Save credentials**.

Binds use Kerberos/NTLM with **signing & sealing** by default; LDAPS is available as an option. See
[Security](Security) for details.

## First run

- The **left** pane is the directory tree (domain ▸ OUs/containers), lazy-loaded on expand.
- The **center** pane lists objects with Users / Computers / Groups / All filters, a quick-filter box,
  header-click sorting, and a **Columns ▾** chooser.
- The **edit pane** docks right (default) or bottom; tabs adapt to the selected object type.

See [Users, Computers & Groups](Users-Computers-and-Groups) for the full tour.

## Where your data lives

Being a self-contained exe only bundles the .NET runtime — it doesn't change where data goes:

| Data | Location |
|---|---|
| Settings | `%APPDATA%\UnifiedDirectoryManager\settings.json` |
| New-user templates | `%APPDATA%\UnifiedDirectoryManager\Templates\` |
| Logs (rolling daily, 30-day retention) | `%APPDATA%\UnifiedDirectoryManager\Logs\` |
| Saved credentials | Windows Credential Manager, `UnifiedDirectoryManager:<domain>` |

Open logs from **File ▸ View Log File…** or **File ▸ Open Logs Folder**. View saved credentials with
`control /name Microsoft.CredentialManager`.

## Saved settings

Window size, edit-pane dock side, tree/pane sizes, and the **last successful connection** (domain, the DC
actually bound to, fall-backs, LDAPS, username — never the password) are saved and restored on next launch,
pre-filling the connection dialog.
