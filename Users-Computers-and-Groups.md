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

## The object list (center pane)

- **Filters:** Users / Computers / **Groups** / All, plus a quick-filter box and an optional sub-OU search.
- **Sorting:** click any column header. A sortable **Status** column groups Enabled vs Disabled;
  **disabled accounts are greyed and italicised**.
- **Columns ▾** chooser: pick from name, logon, display name, first/last name, manager, employee ID,
  title, department, email, office, city, state, country, and more. Choices persist across restarts.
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
- **Groups:** General, **Members** (view all members; **Add members…** via a picker that searches users,
  computers, and groups, or **Remove selected**), Member Of, Attribute Editor.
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
