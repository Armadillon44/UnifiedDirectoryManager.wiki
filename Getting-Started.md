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

- The **left** pane is the directory tree (domain ▸ OUs/containers), lazy-loaded on expand. Signed in to
  Entra ID, it also carries an **Entra ID (cloud)** root and an **Exchange Online** root.
- **Favourites** *(New in 2.3.0.)* — right-click an OU and choose **Pin to Favourites** and it joins a
  **Favourites** row at the very top of the tree, above the domain root, so reaching it is one click instead
  of a drill-down. A **saved search** is pinned from somewhere else — the **Pin** button in the **Advanced
  Search** dialog, beside the saved-search drop-down — because a saved search has no tree row of its own to
  right-click until it *is* pinned. The row exists **only while something is pinned** for the domain you're
  connected to, so you won't see it on a first run.
- The **center** pane lists objects with Users / Computers / Groups / All filters, a quick-filter box,
  header-click sorting, and a **Columns ▾** chooser.
- The **edit pane** docks right (default) or bottom; tabs adapt to the selected object type.

See [Users, Computers & Groups](Users-Computers-and-Groups) for the full tour, and
[Navigation & Favourites](Navigation-and-Favourites) for the tree's roots and pinning.

## Where your data lives

Being a self-contained exe only bundles the .NET runtime — it doesn't change where data goes:

| Data | Location |
|---|---|
| Settings — window layout, column choices, and **pinned favourites** | `%APPDATA%\UnifiedDirectoryManager\settings.json` |
| New-user templates | `%APPDATA%\UnifiedDirectoryManager\Templates\` |
| Saved searches | `%APPDATA%\UnifiedDirectoryManager\Searches\` |
| Scenarios | `%APPDATA%\UnifiedDirectoryManager\Scenarios\` |
| Logs (rolling daily, 30-day retention) | `%APPDATA%\UnifiedDirectoryManager\Logs\` |
| Operation logs — scenario runs, and the pre-delete group record *when you leave its checkbox ticked* | `%APPDATA%\UnifiedDirectoryManager\OperationLogs\`, or the folder you set in Settings |
| Entra sign-in record (so you aren't prompted every launch) | `%APPDATA%\UnifiedDirectoryManager\graph-auth.bin` |
| Saved credentials — the domain bind | Windows Credential Manager, `UnifiedDirectoryManager:<domain>` |
| Saved credentials — the Entra Connect sync account (**Settings ▸ Entra Connect**) | Windows Credential Manager, `UnifiedDirectoryManager:entra-sync:<server>` |

**2.3.0 adds no new file or folder here.** Favourites live inside `settings.json`, under `favorites`, keyed by
the domain they belong to — one list per domain, because a distinguished name only means something in the
domain it came from. A pinned saved search stores only the search's **name**; the search itself stays in the
`Searches` folder, which is why editing a saved search changes what its favourite does.

Open logs from **File ▸ View Log File…** or **File ▸ Open Logs Folder**. View saved credentials with
`control /name Microsoft.CredentialManager`. Signing out of Entra ID deletes `graph-auth.bin`.

## Saved settings

Window size, edit-pane dock side, tree/pane sizes, and the **last successful connection** (domain, the DC
actually bound to, fall-backs, LDAPS, username — never the password) are saved and restored on next launch,
pre-filling the connection dialog.
