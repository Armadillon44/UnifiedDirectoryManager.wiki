# Unified Directory Manager — Wiki

A native Windows desktop tool for managing **Active Directory** and **Entra ID (Microsoft 365)** —
a modern take on *Active Directory Users and Computers* (ADUC), plus new-user templates, advanced
search with **saved searches / LDAP queries**, bulk edits, a **unified group picker** (on-prem + cloud +
Exchange distribution) for user creation, **OU management from the tree** (create / properties / delete),
**group management** (create / modify / delete, with a saved record of every deleted group), cloud group
management, and **Exchange Online** mailbox actions.

Built with WPF on **.NET 10**; ships as a **self-contained single-file `.exe`** for **win-x64** and
**win-arm64** (Windows 10 / 11). No .NET install and no domain join required.

## Pages

- **[Getting Started](Getting-Started)** — download, connect to a domain, first run, where data lives.
- **[Users, Computers & Groups](Users-Computers-and-Groups)** — the main window, editing, columns, export,
  OU management, and creating / modifying / deleting groups.
- **[New-User Templates & Bulk Create](Templates-and-Bulk-Create)** — templates, tokens, phased bulk provisioning.
- **[Advanced Search & Bulk Edit](Advanced-Search-and-Bulk-Edit)** — build queries, act on the results.
- **[Entra ID (Cloud)](Entra-ID-Cloud)** — cloud groups, account state, Entra Connect delta sync.
- **[Exchange Online (ExOL)](Exchange-Online)** — mailbox convert / forwarding / delegation + prerequisites.
- **[Scenarios](Scenarios)** — ordered multi-step actions (e.g. Terminate User) and the operation log.
- **[Security](Security)** — bind security, credential storage, secret handling.
- **[Building & Releasing](Building-and-Releasing)** — build from source, publish, cut a release.
- **[Troubleshooting](Troubleshooting)** — common errors and fixes.

## Quick start

1. Download the right `.exe` from the [latest release](../../releases/latest) and run it.
2. Enter your **domain FQDN**, a **DC hostname/IP**, and **credentials**.
3. Browse the tree, or jump to [Getting Started](Getting-Started) for details.

> Looking for the in-app guide? **Help ▸ View README** shows the full user manual inside the app.
