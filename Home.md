# Unified Directory Manager — Wiki

A native Windows desktop tool for managing **Active Directory**, **Entra ID (Microsoft 365)** and
**Exchange Online** — a modern take on *Active Directory Users and Computers* (ADUC), plus new-user
templates, advanced search with **saved searches / LDAP queries**, bulk edits, **pinned favourites** at the
top of the navigation tree, a **unified group picker** (on-prem + cloud + Exchange distribution) for user
creation, **OU management from the tree** (create / properties / delete), **on-prem group management**
(create / modify / delete, with a saved record of every deleted group), **cloud group creation and editing**
(there is no delete for cloud groups), **Exchange Online mailboxes and distribution groups** browsed and
edited from the same tree, and **adding many members at once by pasting a list**.

Built with WPF on **.NET 10**; ships as a **self-contained single-file `.exe`** for **win-x64** and
**win-arm64** (Windows 10 / 11). No .NET install and no domain join required.

## Pages

- **[Getting Started](Getting-Started)** — download, connect to a domain, first run, where data lives.
- **[Navigation & Favourites](Navigation-and-Favourites)** — the tree's roots, and pinning the OUs and saved
  searches you use most to the top of it.
- **[Users, Computers & Groups](Users-Computers-and-Groups)** — the main window, editing, columns, export,
  OU management, and creating / modifying / deleting groups.
- **[New-User Templates & Bulk Create](Templates-and-Bulk-Create)** — templates, tokens, phased bulk provisioning.
- **[Advanced Search & Bulk Edit](Advanced-Search-and-Bulk-Edit)** — build queries, save and pin them, act on
  the results.
- **[Entra ID (Cloud)](Entra-ID-Cloud)** — cloud groups, account state, Entra Connect delta sync.
- **[Exchange Online (ExOL)](Exchange-Online)** — mailboxes and distribution groups in the tree, mailbox
  actions, distribution-group settings, prerequisites and RBAC.
- **[Scenarios](Scenarios)** — ordered multi-step actions (e.g. Terminate User) and the operation log.
- **[Security](Security)** — bind security, credential storage, secret handling.
- **[Building & Releasing](Building-and-Releasing)** — build from source, publish, cut a release.
- **[Troubleshooting](Troubleshooting)** — common errors and fixes.

## Quick start

1. Download the right `.exe` from the [latest release](../../releases/latest) and run it.
2. Enter your **domain FQDN**, a **DC hostname/IP**, and **credentials**.
3. Browse the tree, or jump to [Getting Started](Getting-Started) for details.

> Looking for the in-app guide? **Help ▸ View README** shows the full user manual inside the app.
