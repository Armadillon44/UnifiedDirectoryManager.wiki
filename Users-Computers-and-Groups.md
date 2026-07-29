# Users, Computers & Groups

## Friendly names, real attributes

The UI shows "First name", "Office", "Proxy addresses"; every read, write, filter, and column uses the
true `lDAPDisplayName` under the hood (`givenName`, `physicalDeliveryOfficeName`, `proxyAddresses`).
DN-valued attributes (manager, member-of, members, direct reports) resolve to **display names**, never
raw DNs.

## Organizational units (tree right-click)

*(New in 2.1.1.)* Right-click a node in the directory tree for OU management:

- **Create OU here…** — on a domain or OU node, creates a child OU. The dialog takes a **name**, an optional
  **description**, and **Protect object from accidental deletion** (on by default, matching ADUC). The tree
  refreshes and selects the new OU.
- **Properties** — on an OU/container/domain node, shows the object's **name**, its DN in **both formats**
  (LDAP distinguished name + canonical name), its **description** (editable), and the **accidental-deletion
  protection** flag (editable). Save applies the description and protection changes together.
- **Delete** — on an OU, a two-step guard (**Delete ▸ "Yes, I'm sure…"**) then a dialog that makes you type a
  random confirmation string exactly before it will proceed. Deletes the OU and everything inside it. A
  protected OU must have its protection cleared (in Properties) first.

## Groups: create, modify, delete

*(New in 2.2.0.)*

### Create

Right-click an OU (or the domain root) and choose **New Group here…**, or use **File ▸ New Group** and pick
the OU with **Browse…**. The dialog takes:

| Field | Notes |
|---|---|
| **Name** | The group's `cn`. |
| **Logon name** (`sAMAccountName`) | Derived from the name as you type, and editable. Group logon names keep their case, spaces, and hyphens (so `IT-Admins` stays `IT-Admins`) rather than being flattened the way user logon names are. |
| **Scope** | Global / Domain local / Universal. |
| **Category** | Security / Distribution. |
| **Description** | Optional. |
| **Managed by** | Optional; picked from the directory. |
| **Members** | Optional initial members, added after the group exists. |
| **Protect from accidental deletion** | Applies the same Everyone:Deny Delete ACE as the OU option. |

The group itself is created by the first write. The follow-up steps (*Managed by*, members, protection) are
each a separate directory operation that can fail on its own — for example when *Create Child* is granted but
*Write DACL* isn't — so a failure there is reported as a **warning naming the exact step**, not as a failed
create. The group exists either way, and the message tells you what to fix.

### Modify

The **General** tab exposes **Group scope** and **Group category** as dropdowns plus a ***Managed by***
picker. Changing **Global ↔ Domain local** directly is rejected up front with an explanation: Active
Directory doesn't allow that conversion, and the group must go through Universal first. That check happens
before the write rather than surfacing as a raw directory error.

### Delete

Select one **or many** groups and use **Edit ▸ Delete Selected…** or the row right-click. You get a
confirmation listing exactly what will be removed, then a **type-to-confirm** phrase, matching the OU
delete guard.

**Before anything is deleted**, each group is written to a record in the operation-log folder
(`%APPDATA%\UnifiedDirectoryManager\OperationLogs` by default, or wherever you've pointed it in Settings):

- `group-<name>-<timestamp>.txt` — every populated attribute. DN-valued attributes (`memberOf`,
  `managedBy`) are written as *display name — distinguished name*, because a display name alone can't be
  restored.
- `group-<name>-<timestamp>-members.csv` — the full membership including each member's **DN**, which is
  what the pickers act on, so the membership can be re-added later.

Two safeguards worth knowing about:

- **An unconfirmed member list is stamped as such.** LDAP can't distinguish "this group has no members"
  from "you may not read this group's members" — the server omits the attribute in both cases. When the
  read can't be confirmed, both files carry an explicit warning instead of an authoritative-looking zero.
- **A group whose record can't be written is skipped, not deleted.** The record has to exist first.

Large groups are read correctly: Active Directory returns at most ~1500 values per attribute read and
renames the property (`member;range=0-1499`), so membership is walked range by range rather than silently
truncating.

## The object list (center pane)

- **Filters:** Users / Computers / **Groups** / All, plus a quick-filter box and an optional sub-OU search.
- **Sorting:** click any column header. A sortable **Status** column groups Enabled vs Disabled;
  **disabled accounts are greyed and italicised**.
- **Columns ▾** chooser: pick from name, logon, display name, first/last name, manager, employee ID,
  title, department, email, office, city, state, country, **group type**, and more. Choices persist across
  restarts. *Group type* shows the scope and category together (e.g. *Security · Global*) and is blank for
  users and computers. Because the visible-column list is saved per profile, a column added in a new
  version won't appear until you tick it once in **Columns ▾**.
- **Multi-select** feeds **Bulk Edit** and **Add to Groups**.
- **Double-click a row** (or File ▸ Open Selected) to edit an object in its own window — multiple editor
  windows can be open at once.
- **File ▸ Export List to CSV…** exports the current view (visible columns, current sort/filter). Export
  neutralizes spreadsheet formula-injection.
- **Edit ▸ Delete Selected…** permanently deletes the selected object(s) after a confirmation that lists
  exactly what will be removed.

The list refreshes automatically after edits (e.g. disabling a user immediately greys it).

## Editing (edit pane)

Dockable **Right (default)** or **Bottom** (toolbar toggle). Tabs adapt to the object:

- **Users:** General, Account, Address, Organization (with a **Manager** picker), Member Of, Email
  (`mail` + proxy addresses), Attribute Editor. Header buttons: **Enable / Disable**, **Reset Password…**,
  **Unlock**. The Account tab shows a read-only **Lockout status** and an **Account expiration** control
  (a "Never expires" checkbox + date/time picker; writes the `accountExpires` FILETIME).
- **Groups:** General (including **Group scope**, **Group category**, and a ***Managed by*** picker),
  **Members** (view all members; **Add members…** via a picker that searches users, computers, and groups,
  or **Remove selected**), Member Of, Attribute Editor.
- **Computers:** General, Member Of, Attribute Editor.

**Every write is confirmed with a friendly-name diff** before committing.

### Attribute Editor

Single-valued attributes edit inline; multi-valued ones (e.g. `proxyAddresses`) open a values editor via
**Edit…**. Read-only/system attributes are disabled. All edits across tabs are batched into one Save diff.

### Reset password / unlock

Enter or **Generate** a new password (typed twice), optionally require a change at next logon and/or
**unlock** in the same step. Reset uses ADSI `SetPassword` (needs LDAPS or a Kerberos sign/seal channel);
unlock writes `lockoutTime = 0`. The new password is **never written to the log**.

## Add selected to groups

Select one or more objects and use **Edit ▸ Add Selected to Groups…** (or the toolbar button) to pick
multiple groups and add every selected object to all of them in one confirmed batch, with a per-object
result report.

## Country picker

The Address tab's searchable country dropdown (full ISO 3166-1 list) sets `co` (name), `c` (two-letter
code), and `countryCode` (numeric) together, matching ADUC.

## Target OU picker

The New User wizard and the template editor have a **Browse…** button that opens a directory-tree picker,
so you choose the target OU/container instead of typing a DN.
