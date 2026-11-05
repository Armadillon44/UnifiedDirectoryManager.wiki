# Getting Started

## Download & run

Two ways, from the [latest release](../../releases/latest). Either way the .NET runtime is **bundled**,
so there are no prerequisites to install first.

**An MSI**, for a per-machine install that appears in Apps & Features *(since 2.3.2)*:

- `UnifiedDirectoryManager-x64-<version>.msi` — 64-bit Intel/AMD (most PCs).
- `UnifiedDirectoryManager-arm64-<version>.msi` — ARM64 (Snapdragon / Surface Pro X).

**A single exe**, portable, nothing installed:

- `UnifiedDirectoryManager-<version>-win-x64.exe`
- `UnifiedDirectoryManager-<version>-win-arm64.exe`

Put the exe anywhere and double-click it. Windows SmartScreen may prompt on first run of a
newly-downloaded one. Your data follows your Windows profile either way (below).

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

## Warning bars at startup

The app does not block on either connection. It opens, then tells you what is not working, in a yellow
bar under the toolbar:

- **Not connected to on-prem Active Directory** — with a **Connect…** button. Cloud work stays
  available meanwhile, which is the point of not blocking.
- **The Entra ID sign-in is missing or has expired** *(new in 2.3.4)* — with a **Sign in…** button. See
  [Entra ID (Cloud)](Entra-ID-Cloud#the-sign-in-is-checked-at-startup); it checks by actually asking
  for a token, and it never opens a sign-in window by itself.

Neither bar appears when there is nothing wrong, and the cloud one stays quiet on a machine where
Entra ID was never configured at all.

## Keyboard shortcuts

*(New in 2.3.3.)* The menus show these beside the item, so you can learn them without being told.

| Key | Does |
|---|---|
| **F5** | Refresh the list |
| **Ctrl+F** | Advanced Search… |
| **Ctrl+N** | New User… |
| **F1** | The in-app guide |
| **Del** | Delete the selected objects (with the usual confirmation) |
| **Alt+Enter** | Properties of the selected object |
| **Ctrl+C** | Copy a list as a table *(2.3.8)* — see below |

**Del** and **Alt+Enter** act when the object list has focus — click a row first — which is how Explorer
and ADUC behave. Delete deliberately does nothing while you are in the tree or typing in a box, so it
cannot act on something you are not looking at. **Ctrl+N** and **Ctrl+F** do nothing in the cloud view,
because they are on-prem operations.

*(2.3.8.)* **Ctrl+C copies any list** — a group’s members, a user’s groups, direct reports, the object lists, search and picker results. Click in the list first. It copies the selected rows, or the whole list when nothing is selected (**Ctrl+A** then **Ctrl+C** for everything), as tab-separated text with a header row, so it pastes as a table into Excel, Teams or an email. The columns are the ones the list is showing, in the order shown, and a filtered list copies what is on screen. The cloud object lists select one row at a time, so Ctrl+C there always copies the whole list.

## The toolbar is yours

*(New in 2.3.3.)* **Right-click the toolbar ▸ Customise Toolbar…**, or **View ▸ Customise
Toolbar…**, to choose what is on it. Add items, arrange them with **Move up** / **Move down**, and add
**— separator —** as often as you like to group things. **Reset to defaults** puts back the toolbar the
app ships with. Nothing changes until you press **Save**.

The layout is **per-user**, kept in `settings.json`, so it follows you between workstations.

Everything on offer is also in the menus, so removing a button never removes the only way to do
something — the build refuses to add a button that would break that. Items marked **(on-prem view)** or
**(cloud view)** appear only in that view. You cannot remove the last button: an empty toolbar is
stored the same way as “I have not customised anything”, so emptying it would just bring the default
one back.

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

Open logs from **Help ▸ View Log File…** or **Help ▸ Open Logs Folder**. View saved credentials with
`control /name Microsoft.CredentialManager`. Signing out of Entra ID deletes `graph-auth.bin`.

## Saved settings

Window size, edit-pane dock side, tree/pane sizes, and the **last successful connection** (domain, the DC
actually bound to, fall-backs, LDAPS, username — never the password) are saved and restored on next launch,
pre-filling the connection dialog.
