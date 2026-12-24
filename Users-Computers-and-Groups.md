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

## Groups: create, rename, modify, delete

*(New in 2.2.0. Rename added in 2.3.10.)*

### Create

Right-click an OU, a container (groups are legal in `CN=Users` as well as in OUs) or the domain root and
choose **New Group Here…**, or use **Action ▸ New ▸ Group…** and pick the OU with **Browse…**. The dialog takes:

| Field | Notes |
|---|---|
| **Group name** | The group's `cn`. |
| **Logon name** (`sAMAccountName`) | Derived from the name as you type, and editable. Group logon names keep their case, spaces, and hyphens (so `IT-Admins` stays `IT-Admins`) rather than being flattened the way user logon names are. |
| **Group scope** | Global / Domain local / Universal. |
| **Group type** | Security / Distribution. |
| **Description** | Optional. |
| **Members** | Optional initial members, added after the group exists. |
| **Protect object from accidental deletion** | On by default. Applies the same Everyone:Deny Delete ACE as the OU option. |

There is **no *Managed by* field on the create dialog** — set it afterwards from the group's **General** tab.

The group itself is created by the first write. The follow-up steps (members, protection) are
each a separate directory operation that can fail on its own — for example when *Create Child* is granted but
*Write DACL* isn't — so a failure there is reported as a **warning naming the exact step**, not as a failed
create. The group exists either way, and the message tells you what to fix. A member the group's scope
forbids doesn't cost you the rest: the batch add is one atomic LDAP modify, so on failure it is retried one
member at a time and the warning names only the ones that were refused.

### Modify

The **General** tab exposes **Group scope** and **Group type** as dropdowns plus a ***Managed by***
picker. Changing **Global ↔ Domain local** directly is rejected up front with an explanation: Active
Directory doesn't allow that conversion, and the group must go through Universal first. That check happens
before the write rather than surfacing as a raw directory error.

### Rename

*(2.3.10.)* Select one group and use **Action ▸ Rename…**, **Rename…** on the row's right-click menu,
or the **Rename…** button in the edit pane. Cloud groups have a **Rename…** button on their properties too.
One dialog handles every kind of group and sends the change to whichever service owns it:

| The group is | Renamed through | What changes |
|---|---|---|
| An Active Directory group, synced or not | Active Directory | **Group name** (the name in the tree), **pre-Windows 2000 name**, **display name** |
| A synced group opened from the Entra ID or Exchange Online list | Active Directory: Microsoft 365 refuses changes to a synced group | The same three names |
| An Entra security group | Microsoft Graph | Its name |
| A Microsoft 365 group or Team | Microsoft Graph | Its name. The Team takes it too; the SharePoint site address does not change. |
| A distribution list, mail-enabled security group or room list | Exchange Online | Its name and display name together, so the address book shows the new name |

The pre-Windows 2000 name and display name follow the group name as you type, as ADUC does, until you edit
one yourself. Members, permissions and the link to Microsoft 365 are unaffected: none of them depend on the
name.

**Changing the email address** is optional. Tick **Also change the email address** and the dialog suggests
one built from the new name the same way the old address was built from the old name (spaces removed, or
turned into dots or hyphens). The **old address is always kept as a secondary address**, so mail sent to it
still arrives.

**Before anything is written**, the dialog checks that what you typed is free:

- the group name, among the objects in the same OU;
- the pre-Windows 2000 name, in the domain;
- the email address, in Active Directory, in Exchange Online, and in Microsoft 365. A clash with a
  cloud-only object would otherwise be dropped by sync without an error anyone sees.

It also lists every change and asks you to confirm.

**Naming policies apply.** If your organization has a naming policy for Microsoft 365 groups, or a
distribution group naming policy in Exchange, the service may add a prefix or suffix. The dialog shows the
name the group actually ended up with, not the one you typed.

**A synced group renamed in Active Directory** reaches Entra ID, Teams and Exchange Online at the next Entra
Connect sync. When an Entra Connect server is set up (Settings ▸ Entra Connect), the dialog offers **Sync now**
once the rename is done.

**If a rename stops halfway.** An Active Directory group is renamed in two writes: one for the names and the
address, then one for the name in the tree. If the second is refused, the dialog says the other names were
changed and the name in the tree was not. **Rename** again finishes only what is left.

Every rename is written to the log (**View ▸ View Log File…**) with the old and new values.

**Templates and scenarios keep up.** They now find their groups by **GUID**, which never changes, rather than
by DN, which changes whenever a group is renamed or moved, in this app or in ADUC. Older templates and
scenarios get their GUIDs automatically when the app connects to Active Directory. A group that has since been
deleted is reported, never quietly replaced by a different group that took its old name.

### Adding many members by pasting a list

*(New in 2.3.0.)* **Paste a list…** sits beside **Add members…** on a group's **Members** tab. Paste the
people you want — one per line, or straight out of an Outlook **To:** field — press **Resolve**, and review
what every line found before anything is written. The window opens titled *Add members to "&lt;group&gt;" from
a list*. The same button is on an Entra group's Members tab (see [Entra ID (Cloud)](Entra-ID-Cloud)) and in
the distribution-group membership window (see [Exchange Online (ExOL)](Exchange-Online)).

**What you paste never decides which directory is searched — the group does.** An on-prem AD group resolves
every entry against **Active Directory**. Searching the wrong directory finds people who can't be added: a
cloud-only user has no distinguished name to write into an on-prem group's membership.

On the AD path the lookup is restricted to **user accounts** (`objectCategory=person` + `objectClass=user`),
so a group or a contact pasted by name comes back as **Not found**. Nesting a group is still legal in AD —
it just can't be done from this dialog. Add one with **Add members…**, whose picker searches users,
computers and groups.

#### What you can paste

Formats can be mixed freely in one paste, and blank lines are skipped.

| What you paste | Example | How it's read |
|---|---|---|
| **Address** — UPN or SMTP | `jane.doe@contoso.com` | Matched exactly against the user principal name, `mail` and the proxy addresses, so an old secondary address still finds its owner |
| **Logon name** | `jdoe` | Matched exactly against `sAMAccountName` |
| **Display name** | `Jane Doe` | Matched exactly against `displayName` |
| **"Last, First"** | `Doe, Jane` | Flipped to `Jane Doe` before the lookup, because the directory stores the name the other way round and searching the pasted order finds nobody. The row still shows what you pasted |
| **Outlook / Exchange form** | `Jane Doe <jane.doe@contoso.com>` | The address between the angle brackets is used. An empty pair — `Jane Doe <>` — keeps the name instead |
| **Several people on one line** | `jane@x.com; bob@x.com` | A semicolon always separates. A comma separates only when the line holds more than one `@` **and** every comma-separated piece has one — so `Doe, Jane` stays one person |
| **A bulleted or numbered list** | `- Jane Doe`, `1. Jane Doe` | The leading `•`, `-`, `*`, `–`, `1.` or `1)` is stripped |
| **A spreadsheet column** | `"Doe, Jane"` | Tabs become spaces, one matched pair of surrounding quotes is removed, trailing `;` and `,` are trimmed, and runs of spaces collapse to one |

Three rules about what happens to a paste before anything is looked up:

- **Repeated lines are collapsed**, ignoring case and surrounding spaces. `Jane Doe` and `JANE DOE` are one
  entry, and the status line reports *"{n} repeated line(s) collapsed"*.
- **A line that cleans away to nothing is counted, not dropped** — a stray `;`, a bare `<>`, an empty quoted
  cell. The status line reports *"{n} line(s) could not be read"*. A silently discarded line looks exactly
  like a line that found nobody, and you would go hunting for a person who was never searched for.
- **100 entries per paste.** That counts *entries*, not lines: one Outlook **To:** line holding twelve
  recipients spends twelve of the hundred. Anything past the cap is **not looked up**, and the status line
  says so — *"{n} entr(ies) beyond the 100 limit were not read"* — for the same reason.

#### How a line settles itself

Each entry is tried as an **exact identifier** first. Only when that finds nobody does it fall back to a name
search — on the AD side, Active Directory's own **ambiguous name resolution**, which covers the common name,
display name, first and last name, and the logon name.

**A line settles itself only when an exact lookup returns exactly one person.** Both halves of that matter:

- **A search hit never settles a line, even when it is the only hit.** It shows as *Close match — confirm*.
  A search hit is a guess about a half-specified name, so it is offered as a suggestion and you accept it.
- **An exact lookup that returns more than one person asks too.** Two people really do share a display name,
  and taking the first is exactly how the wrong one gets added.

The strictness is deliberate: there is no recycle bin for group membership, and the audit trail records the
add as a deliberate act by you.

**On the AD path, paste identifiers wherever you can.** The searches behind each entry are unbounded, so a
common surname against a large domain can fill a row's drop-down with everyone who matches. An address or a
logon name takes the exact rung and settles on one person.

#### The review grid

Four columns: **#** (the pasted line number — several rows can share one), **Pasted**, **Status**, and
**Resolved to**. *Pasted* shows this row's own share of the line, before any cleaning: the whole line for a
line naming one person, and just that recipient's text where one line held several. It sits next to
*Resolved to* because the question is always *"is that the person I meant?"*, and you need both halves to
answer it.

| Status | What it means | Written? |
|---|---|---|
| **Ready** | Settled on one person who isn't already a member | Yes |
| **Close match — confirm** | One search hit, offered as a suggestion — pick it in the drop-down to accept it | Only once you settle it |
| **{n} matches — choose** | Several candidates — choose in the drop-down | Only once you settle it |
| **Not found** | Nothing matched, exactly or by search | No |
| **Already a member** | They are in the group already | No |
| **This is the group itself** | A group can't be its own member | No |
| **Same person as line {n}** | An earlier line already names them under different text (`jdoe` and `Jane Doe`) | No |

An unsettled row shows a drop-down in **Resolved to** with nothing selected; it stays that way until you
answer it. Choosing from that drop-down runs the same *already a member* and *group itself* checks that a
self-settling row runs, so the drop-down is not a way around them.

A candidate reads as *display name — logon name or address*, which is what tells two people of the same name
apart. A candidate that is **not** a person also carries its type in brackets: a group in a list of people is
nearly always a mistake, and a nested group is invisible in the membership afterwards. Read that suffix
rather than expecting the tool to refuse it — a group is added like anyone else if you confirm it. (On the AD
path only user accounts resolve at all, so it never appears there; on the Exchange path any recipient type
can.) Hover a settled row's **Resolved to** cell to see the identity behind the label — the distinguished
name, object id or SMTP address that will actually be written.

#### What stops a commit

- **Resolve** is disabled until there is something in the paste box, and while a resolve is running.
- **Editing the paste box after resolving clears the grid** and says *"The list changed — press Resolve
  again."* A grid left on screen with **Add these members** still armed is an invitation to write the
  previous list.
- **Add these members** is disabled until the list has been resolved, and again while it is being re-resolved.
- **Pressing it with nothing settled does not close the window.** It says *"No rows are ready — resolve the
  list, and choose a match for anything ambiguous."* Closing would make the editor report *0 added*, which
  reads as a failure rather than as "you haven't chosen anybody yet".
- Rows that are *Not found*, *Already a member*, *This is the group itself*, a duplicate, or still awaiting a
  choice are **skipped**, and the same person is never added twice however many lines named them. The
  footer under the grid says as much: *"Rows marked Not found, Already a member, or still awaiting a choice
  are skipped."*
- **Cancel** closes the window, but a resolve already in flight isn't stopped by it and runs to completion.

The dialog itself **never writes**. It hands the settled people back to the **Members** tab, which shows
**its own confirmation listing every person by name** before committing: adding 40 people to a group is not
reversible in one action, so the last thing you see is the full list, not a number. The membership editor
already owns the dedupe, the confirmation and the per-member report, and a second write path would be a
second set of bugs.

**It only adds, and only to one group.** Removing several members at once already works from the Members
tab, and removal is the more destructive direction — it earns its own confirmation design rather than
inheriting this one.

### Delete

Select one **or many** groups and use **Action ▸ Delete Selected…** or the row right-click. You get a
confirmation listing exactly what will be removed. Deleting **more than one** object also makes you type the
**number of objects** to confirm; deleting exactly one is a plain confirmation. This is a lighter guard than
the OU delete, which makes you type a *random* string.

When the selection contains a group, that same confirmation carries a checkbox — **Save a record of each
group (attributes + members) before deleting** — **ticked by default**. Leave it ticked and, **before
anything is deleted**, each group is written to a record in the operation-log folder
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
- **A group whose record can't be written is skipped, not deleted.** The record has to exist first — and a
  membership that couldn't be read at all, or that is known to be truncated, counts as a record that can't be
  written, so the group survives rather than losing the list the record exists to preserve. (Untick the
  checkbox and this safeguard is not in play: no record is written and nothing is skipped for the want of
  one.)

Large groups are read correctly: Active Directory returns at most ~1500 values per attribute read and
renames the property (`member;range=0-1499`), so membership is walked range by range rather than silently
truncating.

## Renaming users

*(2.3.10.)* Select one user and use **Action ▸ Rename…**, **Rename…** on the row's right-click menu, or the
**Rename…** button in the edit pane. A synced user in the Entra ID list, and a mailbox in the Exchange Online
list, have a **Rename…** button too: every name of a synced user is mastered in Active Directory, so the
dialog follows the user there by its SID. A cloud-only user can't be renamed here.

### Names only, by default

The dialog changes the **first name**, **last name**, **full name** (the name in the tree) and **display
name**. The user notices nothing: they sign in and receive mail as before. The full and display name follow
the first and last name as you type, using the naming convention the user was made with. The dialog picks
the template whose logon-name pattern gives the user's current logon name; choose another if it guessed
wrong. A name you edit yourself stops following.

### Logon name and email, when you ask

Two options, each usable on its own:

- **Change the logon name** changes the pre-Windows 2000 logon name and the user logon name (UPN), suggested
  from the new name. Ticking it ticks **Change the email address** too, because Microsoft recommends changing
  them together; untick that to keep the address.
- **Change the email address** changes the primary address without touching the logon names, for example
  after a name change where the user keeps signing in as before. The address is suggested from the new name.
  If the sign-in name and the address were the same until now, the dialog notes that they won't be after.

Type a logon name of your own and the UPN and address follow what you typed.

| The address list after the rename | |
|---|---|
| The new address | becomes the primary |
| An alias made from the old name (`jane.doe@danner.com`) | gets a new-name twin at the same domain (`jane.smith@danner.com`) |
| Each replaced address | kept as an alias while **Keep the old addresses as aliases** is ticked (the default); removed when it isn't, and mail sent to it is then rejected |
| X500 addresses, aliases not made from the old name | left alone |

A changed logon name **affects the user**: their OneDrive address changes (old links to it stop working),
Office and Teams need them to sign out and back in, the Authenticator app may show a second account, and
saved passwords, scripts or services that use the old name need the new one. The dialog says so, and
suggests doing it outside working hours, as Microsoft does.

### What is checked first

Nothing is written until these pass:

- the full name is free among the objects in the OU;
- the pre-Windows 2000 logon name is free in the domain, and at most 20 characters (a user's limit);
- the UPN is free in Active Directory and in Microsoft 365, and, for a synced user, its domain is one the
  tenant has verified (otherwise Entra Connect gives the user an `@…onmicrosoft.com` name instead);
- every new address is free in Active Directory, Microsoft 365 and Exchange Online. The user's own cloud copy
  never counts as a clash.

It also warns about a **home folder, profile path or logon script** named after the old logon name (AD
renames none of them) and about an account that **a service runs as**. Then it lists every change and asks
you to confirm.

### How it is written

Everything except the full name goes in **one** directory write, so if the domain controller refuses any of
it, nothing changes. The full name follows as a second write; if that is refused, the dialog says the other
names were changed and the full name was not, and **Rename** again finishes only what is left. Templates that
have the user as their default manager, and scenarios that forward mail to the user, are updated. **Sync now**
is offered when an Entra Connect server is set up. Every rename is written to the log with the old and new
values.

### The cloud follows by SID

The edit pane's **Cloud** tab, **Exchange** tab and cloud groups on **Member Of** now find the user's cloud
account by its **SID** first and the UPN second. They keep working in the minutes before a new UPN reaches
Microsoft 365, when a lookup by UPN would report the user as not there.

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
- **Double-click a row** (or **Action ▸ Properties…**, or **Alt+Enter**) to edit an object in its own window — multiple editor
  windows can be open at once.
- **File ▸ Export List to CSV…** exports the current view (visible columns, current sort/filter). Export
  neutralizes spreadsheet formula-injection.
- **Action ▸ Delete Selected…** permanently deletes the selected object(s) after a confirmation that lists
  exactly what will be removed. **Del** does the same when the list has focus.

If your domain has the AD Recycle Bin enabled, what you delete stays recoverable for a while and can be
listed from **Tools ▸ Deleted Objects…** — see [Deleted Objects](Deleted-Objects).

The list refreshes automatically after edits (e.g. disabling a user immediately greys it).

## Editing (edit pane)

Dockable **Right (default)** or **Bottom** (toolbar toggle). Tabs adapt to the object:

- **Users:** General, Account, Address, Organization (with a **Manager** picker), Member Of, Email
  (`mail` + proxy addresses), Attribute Editor. Header buttons: **Enable / Disable**, **Reset Password…**,
  **Unlock**. The Account tab shows a read-only **Lockout status** and an **Account expiration** control
  (a "Never expires" checkbox + date/time picker; writes the `accountExpires` FILETIME).
- **Groups:** General (including **Group scope**, **Group type**, and a ***Managed by*** picker),
  **Members** (view all members; **Add members…** via a picker that searches users, computers, and groups,
  **Paste a list…**, or **Remove selected**), Member Of, Attribute Editor.
- **Computers:** General, Member Of, Attribute Editor.

**Every write is confirmed with a friendly-name diff** before committing.

### Group changes wait for Save

*(2.3.9.)* Adding and removing groups on **Member Of**, members on a group's **Members** tab, and **Direct
reports** on the Organization tab no longer write straight away. They wait for **Save**, like every other edit,
and the Save confirmation lists property changes and membership changes together.

Until then the rows say what will happen: **Adding (unsaved)** in green italics, **Removing (unsaved)** in grey
italics, with a **Pending** column that says it in words.

- **Removing a row that is still "Adding"** just cancels the add.
- **Adding a group that is "Removing"** takes the removal back.
- **Reload** discards every pending change, properties included.

This fixed a real loss: removing a user from a group used to write at once and then reload the whole pane,
quietly throwing away any property you had changed but not yet saved. ADUC's Member Of tab has always waited
for Apply; this matches it.

When you click **Save**, properties are written first. If that fails, nothing else is attempted and every
change stays on screen so you can fix the cause and try again. Membership changes are then written one at a
time; if one is refused the rest still go through, and the error names the ones that did not.

**Enable, Disable, Unlock, Reset password and Move** still act immediately, but no longer wipe what you have not
saved — your edits and pending group changes stay on screen afterwards.

### Unsaved changes are never discarded silently

*(2.3.9.)* If you have unsaved changes and click a **different object** in the list, or **close** an editor
window or the app, you are asked: **Save**, **Discard**, or **Cancel**. The prompt lists what is pending.

- **Save** writes everything and carries on. If any part fails you stay on the object, where the failure is.
- **Discard** throws the changes away and carries on.
- **Cancel** (or Esc, or closing the prompt) keeps you where you were, with nothing lost.

It does not ask when there is nothing to lose. Browsing to another OU, or the object moving out of the list,
leaves the edits on screen in the pane rather than asking — nothing is lost by keeping them there. Moving, or
running a scenario on, the object you are editing asks first too.

### A log of the changes

*(2.3.11.)* Every save dialog has a **Save a log of these changes** checkbox, unticked to begin with:

- the **Save** confirmation in the edit pane and its pop-out windows,
- the **Save / Discard / Cancel** prompt for unsaved changes,
- the **Save** confirmation on a cloud object's properties,
- the confirmation of a [bulk edit](Advanced-Search-and-Bulk-Edit#bulk-edit).

Tick it and, once you confirm, you choose where to save the file. It opens on the operation log folder
(**Settings ▸ Logs**, or the standard one), next to scenario logs. The layout is the same as theirs:

```
Unified Directory Manager — Change Log
================================================================
Object   : Jane Doe (User)
           CN=Jane Doe,OU=Staff,DC=contoso,DC=net
Saved by : CONTOSO\admin (Active Directory)
Saved at : 2026-12-24 10:05:20

=== Properties ===
    1. Changed Job title (title)
         Before : Buyer
         After  : Senior Buyer
    2. Cleared Office (physicalDeliveryOfficeName)
         Before : HQ
         After  : (not set)

=== Group memberships ===
    3. Added to group Marketing (On-prem)
         CN=Marketing,OU=Groups,DC=contoso,DC=net
    4. ✗ FAILED — Remove from group All Staff (Exchange)
         allstaff@contoso.com
         Reason : …

----------------------------------------------------------------
Summary  : 3 succeeded, 1 failed.
```

- **Each change shows the value it replaced**, so the log also says how to put it back. Groups, members and
  managers are given by name with their DN, address or ID. Dates and group types are written out in words.
- **It records what happened, not what was asked for.** A refused change is listed as failed, with the
  reason. If the properties are refused, the log is still written, and it lists the group changes that were
  never attempted. It doesn't claim that nothing was saved in that case, because AD stores a few attributes
  separately from the rest: reload the object to see its values.
- **"Before" is what the app read when it loaded the object.** If someone changed the object elsewhere in the
  meantime, that value is not the one shown.
- **Password-type values are never written.** An attribute such as a LAPS password shows as "(not recorded)".

If you close the file dialog, the app asks whether to save without a log. **Cancel** goes back with your
changes still on screen and nothing saved. A log that can't be written is reported and never undoes a save.

**In a bulk edit** the changes are listed once at the top, then each object has its own block with the values
it had, and the summary counts objects. To say what was replaced, the app reads each object just before
changing it, so a bulk edit with a log takes a little longer than one without. An object that already had the
value, or was already in the group, says "No change needed". If an object can't be read first, it is still
changed and its log says "(could not be read)".

Enable, Disable, Unlock, Reset password, Move and Rename have their own confirmations and don't offer the log.

### You can see when it is working

*(2.3.9.)* Cloud and Exchange changes take a few seconds each. With nothing on screen while they ran, the
app looked hung. Now, while the properties pane is saving, loading, or running **Enable, Disable, Unlock,
Reset password** or **Move**:

- A **moving bar** appears under the buttons, with a line saying what it is doing. A save names each change
  as it goes and counts them, for example *Removing from cloud group Sales-Team… (2 of 5)*.
- The pane is **disabled** and shows a **busy cursor** until it finishes. A save reloads the object when it
  is done, so anything typed meanwhile would be replaced; disabling the pane prevents that.

The rest of the app stays usable. If you click another object while a save is still writing, the pane
finishes the save first, then moves on. It does not ask about changes that are already being written.

**Member Of** shows *Loading cloud groups…* for the few seconds a user's cloud groups take to arrive after
the rest of the pane. Until it disappears, the list is missing those groups.

An empty pane says *Select an object to view and edit its attributes* when nothing is selected, and
*Loading…* while an object loads.

### Opening a member

*(New in 2.3.0.)* **Double-click a member** on a group's **Members** tab to open that member's own
properties. The list carries the reminder as a tooltip: *"Double-click a member to open it."*

**It opens a separate window; it does not replace the pane behind it.** The window is non-modal, so the
group you were working on stays exactly where it was, several members can be open at once, and the main
window stays usable. Losing the group in order to look at one of its members is precisely what this avoids.

The window is titled *&lt;name&gt; — Properties* and hosts the **same edit pane** the main window shows, so an
object opened in a window and one opened in the pane can't drift apart. It gets its own copy of the editor
state, so the window and the main pane can't fight over one object's pending edits. A group opened this way
has its own **Members** tab, and the same double-click there opens a further window.

Only a **row** counts. Double-clicking a column header, or the empty space below the last row, does nothing
rather than opening whatever happened to still be selected.

Opening a member costs **one directory read**, to establish what kind of object it is — the edit pane picks
its field layout from the type, and the members list holds only a name and a DN. That list derives each name
from its DN deliberately: resolving every member means a directory bind each, thousands of them on a large
group, so the type is read for the one member you open instead of for all of them up front. If that read
fails, nothing opens and you get *"Could not open that member: …"*.

The gesture is wired to **Members** only. **Member Of** does not respond to it.

### Attribute Editor

Single-valued attributes edit inline; multi-valued ones (e.g. `proxyAddresses`) open a values editor via
**Edit…**. Read-only/system attributes are disabled. All edits across tabs are batched into one Save diff.

### Password options

*(2.3.7.)* The **Account** tab has **Password never expires** and **User cannot change password**, as in
ADUC. They are saved with everything else when you click **Save**, and listed in the confirmation.

They look alike and are stored in completely different places:

| Option | Stored as |
|---|---|
| Password never expires | the `DONT_EXPIRE_PASSWORD` flag (`0x10000`) in `userAccountControl` |
| User cannot change password | a **permission** on the account — deny ACEs for the *Change Password* right on **Everyone** and **SELF** |

“User cannot change password” is **not a flag**. `userAccountControl` has a matching bit (`0x40`), but
Microsoft documents it as not assignable by writing `userAccountControl` — it only reports the permission.
A tool that wrote the bit would appear to work and change nothing. The app writes the permission itself,
matching on the well-known SIDs rather than the names “Everyone” and “SELF”, which are localised on a
non-English domain controller.

- **Only the one flag changes.** “Password never expires” reads `userAccountControl` fresh when you save and
  flips one bit. It does not write back the value from when the account was opened, so a disable or a
  smartcard requirement set elsewhere in the meantime survives.
- **It denies *Change* Password, not *Reset* Password.** You can still reset the password of an account that
  is set to “cannot change” — change is what the user does with their old password; reset is what an
  administrator does.
- **If they cannot be read, they cannot be changed.** Both boxes are disabled with a red note rather than
  shown unticked: unticked is a real value, and a failed read that looked like “no” would let a Save clear
  a setting the account actually has. Reading the permission needs read access to the account's security
  descriptor.

### Reset password / unlock

Enter or **Generate** a new password (typed twice), optionally require a change at next logon and/or
**unlock** in the same step. Reset uses ADSI `SetPassword` (needs LDAPS or a Kerberos sign/seal channel);
unlock writes `lockoutTime = 0`. The new password is **never written to the log**.

## Add selected to groups

Select one or more objects and use **Action ▸ Add to Groups…** (or the toolbar button) to pick
multiple groups and add every selected object to all of them in one confirmed batch, with a per-object
result report.

## Employee ID

*(New in 2.3.1.)* **Employee ID** (`employeeID`) can be set while the account is being created, on both the
**New User** wizard and **Copy user…**. Before that it could only be set after the account existed — on the
edit pane's **Organization** tab, in the **Attribute Editor**, or through **Bulk Edit**.

**A blank box writes nothing** — the attribute is left absent rather than written as an empty string.

On the **New User** wizard a template *can* carry an `employeeID` default — which is why the field is a
per-user box rather than a template setting: an employee ID comes from HR, and no token pattern derives one.
What you type wins over that default, and a blank box falls back to it rather than clearing it. **Copy
user…** has no such fallback: the template chosen there supplies the naming patterns and the UPN suffix
(logon name, display name, UPN, email) and nothing else, so the box is the only source of an employee ID on
that form.

**Copy user… never inherits it.** An employee ID identifies a person, so copying one would hand two people
the same identifier. The field is on the copy form, blank, waiting for the new user's own — everything else
the copy form carries over (street, city, state, postal code, office, job title, department,
country/region, manager, and group memberships) is still copied from the source.

**Save as template… leaves it out too**, and for a sharper reason. A template applies to everyone created
from it, and its captured attribute rows are ticked by default, so an employee ID picked up from the source
user would be handed silently to every future hire made from that template.

Bulk Create has accepted it per row all along: any CSV header that resolves to a known attribute — by
friendly name or by raw `lDAPDisplayName` — is applied, so an `Employee ID` column works without anything
further. Its **Add user…** form takes one as well, and reopening a row to edit it keeps both that and any
other attribute the CSV set, such as Job title and Department, which the form itself has no box for.

## Country picker

The Address tab's searchable country dropdown (full ISO 3166-1 list) sets `co` (name), `c` (two-letter
code), and `countryCode` (numeric) together, matching ADUC.

## Target OU picker

The New User wizard and the template editor have a **Browse…** button that opens a directory-tree picker,
so you choose the target OU/container instead of typing a DN.
