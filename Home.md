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

## What's in 2.3.2

A **correctness release**. No new features: a full code review of the codebase confirmed 28 defects by
hand, and this release closes 24 of them. Most were silent — an operation that reported success without
doing the work, a list that stopped short and presented itself as complete, a session that outlived the
administrator it belonged to.

The ones most worth knowing about, because they change what you can trust:

- **Group membership changes were not reliable.** Removing somebody could silently skip and still report
  success when the distinguished name's casing differed from what AD stores, and one duplicate could
  discard every other add in the same batch. Changes now go straight to the directory, which also makes
  them safe to repeat.
- **A cancelled scenario was recorded as a success**, and "remove all cloud groups" succeeded even when the
  membership read had failed. A termination could report a clean finish over groups nobody had read.
- **An Exchange Online session outlived the admin it belonged to.** Signing out and back in as a different
  admin in the same tenant kept the first admin's session, so writes ran under their name in the audit log.
- **A damaged settings file destroyed every pinned favourite.** It is now written atomically, and an
  unreadable one is kept aside and reported instead of silently replaced.
- **Hangs are bounded.** A hung Exchange call used to block every Exchange feature for the session, and the
  Entra Connect sync had no time limit at all.

Full detail is in the [release notes](../../releases/tag/v2.3.2). The four findings left unfixed are listed
with reasons in `docs/code-review-2.3.1-findings.md` in the repository.

The app now ships with **19 test suites and 942 assertions**, run by GitHub Actions on every push.

## Quick start

1. Download the right `.exe` from the [latest release](../../releases/latest) and run it.
2. Enter your **domain FQDN**, a **DC hostname/IP**, and **credentials**.
3. Browse the tree, or jump to [Getting Started](Getting-Started) for details.

> Looking for the in-app guide? **Help ▸ View README** shows the full user manual inside the app.
