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

## What's in 2.3.11

**Keep a log of a save.** Every save dialog, **Bulk Edit** included, has a **Save a log of these changes**
checkbox. Tick it and, once you confirm, you choose where to save a text file of each change, the value it
replaced and whether it succeeded. See
[A log of the changes](Users-Computers-and-Groups#a-log-of-the-changes).

Full detail is in the [release notes](../../releases/tag/v2.3.11).

## What was in 2.3.10

**Rename users and groups.** **Rename…** works on users and on every kind of group, from the Action menu,
the right-click menu, the edit pane and the cloud panes. A group is renamed through whichever service owns
it; a user is renamed in Active Directory, and its logon name and email address are separate options, each
usable alone. Old addresses stay as aliases by default. Everything is checked for clashes first, and
**Sync now** is offered afterwards. Templates and scenarios now find groups, and a template its default
manager, by GUID, so renames and moves no longer break them. See
[Rename (groups)](Users-Computers-and-Groups#rename) and [Renaming users](Users-Computers-and-Groups#renaming-users).

**Every user form has the same fields.** New User, Copy User, a Bulk Create row and the template editor show
the same details, and New User shows them with a template too. Bulk Create's **Add user…** no longer drops
the details typed into it, and the **Other attributes** picker works. A logon name over 20 characters is
refused before creating, in all three forms. See
[The same fields in every user form](Templates-and-Bulk-Create#the-same-fields-in-every-user-form).

Full detail is in the [release notes](../../releases/tag/v2.3.10).

## What was in 2.3.9

**Group changes wait for Save.** Adding or removing groups, members or direct reports in the properties pane
used to write at once and reload the pane, throwing away unsaved property edits. Now the rows are marked
*Adding (unsaved)* or *Removing (unsaved)* and written together on **Save**. Clicking another object, or
closing an editor window or the app, with unsaved changes asks **Save / Discard / Cancel** instead of
discarding them. See [Group changes wait for Save](Users-Computers-and-Groups#group-changes-wait-for-save).

**You can see when it is working.** While the pane saves, loads, or runs Enable, Disable, Unlock, Reset
password or Move, a moving bar says what it is doing, for example *Removing from cloud group Sales-Team…
(2 of 5)*, and the pane is disabled until it finishes. **Member Of** says when cloud groups are still loading.
See [You can see when it is working](Users-Computers-and-Groups#you-can-see-when-it-is-working).

Full detail is in the [release notes](../../releases/tag/v2.3.9).

## What was in 2.3.8

**Ctrl+C copies any list.** A group’s members, a user’s groups, direct reports, the object lists, search and
picker results: click in the list and press Ctrl+C. Selected rows, or the whole list when nothing is selected,
as a tab-separated table with a header row that pastes straight into Excel, Teams or an email. The columns
match the screen and a filtered list copies what shows. The cloud object lists copy whole. See
[Getting Started](Getting-Started).

Full detail is in the [release notes](../../releases/tag/v2.3.8).

## What was in 2.3.7

**Password options on the Account tab.** **Password never expires** and **User cannot change password**,
as in ADUC, saved with the rest of the pane. They look alike and are stored in completely different places:

- **Password never expires** is a flag in `userAccountControl`. Saving changes that one flag on the account's
  current value, so a disable or smartcard requirement set elsewhere in the meantime survives.
- **User cannot change password** is not a flag. Microsoft documents the matching `userAccountControl` bit as
  not assignable by writing `userAccountControl` — it only reports a permission. The app writes the permission
  itself, as ADUC does: a deny on the *Change Password* right for Everyone and SELF. It denies *change*, not
  *reset*, so an administrator can still reset the password.

If they cannot be read for an account, both boxes are disabled rather than shown unticked. See
[Users, Computers & Groups](Users-Computers-and-Groups#password-options).

Full detail is in the [release notes](../../releases/tag/v2.3.7).
## What was in 2.3.6

Two fixes where the app disagreed with what you had selected.

**Dragging a multi-selection moves all of it.** Selecting several objects and dragging them onto an OU
moved exactly one — the row under the cursor. The drag read the selection once the pointer had moved far
enough to start, and WPF had already collapsed it to the clicked row by then: a ListBox collapses on
mouse-DOWN, unlike Explorer, which waits for mouse-up. The selection is now taken at the press.

**Deleting an OU removes it from the tree.** The tree kept showing the deleted OU, and clicking it then
asked the domain controller for a DN that no longer existed. The delete had been removing the node from
the parent whose *DN matched* rather than from whatever was actually holding it, so when those differed
it silently did nothing. An OU deleted from **advanced-search results** never refreshed the tree at all.
Both now do.

**And `NO_OBJECT` says what it means.** Instead of
`0000208D: NameErr: DSID-0310028C, problem 2001 (NO_OBJECT) ...` you get “That object no longer exists in
the directory — it may have been deleted or moved. Press F5 to refresh.” The directory's own text is kept
underneath rather than replaced: the `DSID` is what Microsoft support asks for. Matched on the numeric
problem code, so a non-English domain controller gets the same sentence.

> A node can still go stale if the OU is deleted somewhere else — in ADUC, or by a colleague — while your
> tree is open. Clicking it says the above; **F5** refreshes the tree.

Full detail is in the [release notes](../../releases/tag/v2.3.6).
## What was in 2.3.5

**The cloud retries are yours to set.** Exchange Online answering “couldn't find object” for a
just-created user was ruining new-user flows. The retry is now **10 attempts, 10 seconds apart** (it was
4 at 8), and both numbers are editable under **Settings ▸ Retries** — 5–50 attempts, 5–60 seconds. Entra
and Exchange are set **separately**, because a Graph failure returns in under a second while an Exchange
call that hangs costs the full 90-second budget before the wait even starts. The page shows what the
numbers cost in words as you type them. See
[Entra ID (Cloud)](Entra-ID-Cloud#how-long-it-keeps-asking).

**And a Cancel on New User and Copy user**, without which a longer retry is a trap rather than a setting.
It interrupts the wait as well as the attempts, and it does not undo the account — it reports that the
user exists and which groups were added before the stop.

**New User can start from nothing.** “No template — start from scratch” is the first entry in the
dropdown and reveals a Details block plus **Add attribute…** for the rest of the catalogue. The common
name, logon name, display name and UPN were always derived from the names you type; the template only
layered defaults on top, which is why requiring one was never really necessary.

**You choose which template each window opens on.** An **Open new users on** picker in the template
editor, honoured by New User, Bulk Create and the Copy user naming picker, saved as you choose it. “No
template” can be the default too. See
[Templates & Bulk Create](Templates-and-Bulk-Create#which-template-a-window-opens-on).

**The password and access pass are where you are looking** — a highlighted panel directly above the
progress pane, each with a Copy button. Both were already on the form, but in the left scrollable column,
so with your eyes on the progress log they were off screen unless you knew to scroll. New User's progress
pane now spans the window too, as Copy user's already did.

Full detail is in the [release notes](../../releases/tag/v2.3.5).
## What was in 2.3.4

**View the AD Recycle Bin.** **Tools ▸ Deleted Objects…** lists what has been deleted from the domain
and is still recoverable — what it was called, which container it came out of, and when. Read-only for
now. The line above the list tells you whether the Recycle Bin is enabled, whether you are looking at
tombstones instead, or whether you simply are not allowed to read the container (a **Domain Admin**
right by default) — because all three produce an empty list and mean entirely different things.

**The cloud sign-in is checked at startup.** If the saved Entra ID sign-in has stopped working you are
told when the app opens, not when the first cloud operation of the day fails. It checks by actually
asking for a token rather than by looking at whether a sign-in was once saved — the saved one outlives
the token it was saved with. It never opens a sign-in window by itself, says nothing at all if Entra ID
was never configured on the machine, and does not claim you are signed out when it could not tell.

**New User and Copy user record which attributes the account was created with**, by LDAP name, in the
progress pane and the saved log. Passwords and Temporary Access Passes are still never written.

Full detail is in the [release notes](../../releases/tag/v2.3.4).

## What was in 2.3.3

**The menus moved.** The menu bar is now **File / Action / View / Tools / Help**, laid out the way ADUC
and every MMC snap-in lay one out — so if you know where something is in Active Directory Users and
Computers, you know where it is here.

The rule to carry: **File** is about the list you are looking at, **Action** is about the thing you
have selected, **View** is about the tree, **Tools** is about finding things and about the app itself.
**The Edit menu is gone** — everything that was in it is in **Action**, along with the creates that
were in File and four things that were previously only on right-click.

Also new: **keyboard shortcuts** (F5, Ctrl+F, Ctrl+N, F1, Del, Alt+Enter — the menus show them beside
each item), a **customisable toolbar** (right-click it ▸ Customise Toolbar…), **Reset Password…** on
the Action menu, and a **creation record that lists every attribute** the account was created with.

Fixed: menus that opened in mirror image on machines with a pen digitizer; sixteen commands that used
different words in different places (opening an object had four names, it is **Properties…**
everywhere now); and commands that appeared in the menu bar twice while the cloud list's actions were
in no menu at all.

Full detail is in the [release notes](../../releases/tag/v2.3.3).

Every push is built and tested by GitHub Actions.

## What was in 2.3.2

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

## Quick start

1. Download the right `.exe` from the [latest release](../../releases/latest) and run it.
2. Enter your **domain FQDN**, a **DC hostname/IP**, and **credentials**.
3. Browse the tree, or jump to [Getting Started](Getting-Started) for details.

> Looking for the in-app guide? **Help ▸ View README** shows the full user manual inside the app.
