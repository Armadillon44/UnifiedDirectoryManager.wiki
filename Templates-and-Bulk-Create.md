# New-User Templates & Bulk Create

## Templates

Create / save / recall / edit / delete templates (the **Templates…** button or from within the New User
wizard). A template stores:

- a target **OU** and a **UPN suffix**,
- the **logon name**, **display name**, **email**, **UPN** and **proxy address** patterns, with **tokens**,
- the **details** a new user gets: the same fields as New User and Copy User (job title, department, company,
  office, telephone, description, street, city, state, ZIP, country), plus **Other attributes** for anything
  else. The country is picked by friendly name and stored as `co`, `c` and `countryCode` together,
- a default **manager**, kept by GUID as well as DN *(2.3.10.)*, so renaming or moving the manager does not
  break the template, and
- **groups** to add.

### Groups — one unified picker

*(New in 2.1.0.)* The template's group chooser (and the ad-hoc "Add groups…" pickers in New User / Copy User)
is a **single bucket** that spans all three directories at once:

- **On-prem AD** groups (added via LDAP at create time),
- **Entra ID** security / Microsoft 365 groups (added via Microsoft Graph after the user syncs),
- **Exchange Online distribution lists / mail-enabled security groups** (added via
  `Add-DistributionGroupMember` after the user syncs — Graph can't modify these).

Search once; the picker classifies each result and applies it through the right backend at creation. Because
cloud and Exchange groups need the user to exist first, selecting any of them makes the post-create Entra
Connect sync mandatory (same as before). Exchange recipient provisioning for a brand-new user can lag a little
behind the Entra sync, so a distribution-group add may occasionally need the **Retry cloud** step — or just
the automatic catch-up retry, which is ten attempts ten seconds apart by default *(2.3.5)*. ExOL
prerequisites apply to the Exchange groups — see [Exchange Online](Exchange-Online).

*(2.3.10.)* **A template keeps its groups when they are renamed or moved.** On-prem groups are now found by
their GUID, which never changes, instead of by their DN, which changes on every rename or move, whether done
in this app or in ADUC. Templates saved by an older version get their GUIDs the next time the app connects to
Active Directory. A group that has been deleted is reported, never swapped for a different group that took
its old name. Scenarios work the same way. See [Rename](Users-Computers-and-Groups#rename).

### Tokens

`{first} {last} {middle} {firstInitial} {lastInitial} {middleInitial} {initials} {sam} {upnSuffix}`

Examples: `sAMAccountName = {firstInitial}{last}`, `userPrincipalName = {sam}@{upnSuffix}`.

The **New User** wizard takes first/middle/last/initials, can **generate a passphrase** (3–4 mixed-case
words joined by hyphens/underscores, ≥12 chars — readable yet meeting AD complexity), and previews the
resolved attributes live before creating the account. The template editor and New User wizard are
non-modal windows.

Templates are JSON files in `%APPDATA%\UnifiedDirectoryManager\Templates` by default. Use **Import…/Export…**
in the template editor to share a single template, or point the templates directory at a shared folder to
share the whole set across a team.

### What a template will not carry

A template stores defaults applied to **everyone** created from it, so the per-user identity attributes are
never captured at all: they don't appear as rows in the **Save as template…** list, so there is nothing to
untick. Excluded are logon name, UPN, email, **email alias**, display name, first/last/middle name, initials,
proxy addresses — and, *(new in 2.3.1)*, **Employee ID**.

Three of those are written back as token patterns when the template is saved, so it is usable as it stands:
`sAMAccountName = {first}.{last}`, `displayName = {first} {last}`, and — only when a UPN suffix could be
derived from the source user's UPN — `userPrincipalName = {sam}@` plus that suffix. The rest are not
re-derived: the New User wizard asks for first/middle/last/initials directly, and email, alias and proxy
addresses are yours to set per user.

Employee ID is excluded for a reason of its own: **nothing can derive it**, and captured attribute rows are
**ticked by default**, so a copied employee ID would have been handed silently to every future hire made from
that template. Enter it per user on the **New User** wizard or **Copy user…** instead — both have an
**Employee ID** field.

## Which template a window opens on

*(2.3.5.)* The template editor has an **Open new users on** picker under the template list. Whatever is
chosen there is where **New User**, **Bulk Create Users** and the **Copy user** naming picker land when
they open. It saves as you choose it — no Save button for one dropdown.

**“(No template — start from scratch)” can be the default**, for anyone whose work is mostly one-offs.

| | When no default is set | When one is set |
|---|---|---|
| **New User** | first template by name | the default, from-scratch included |
| **Bulk Create Users** | first template by name | the default, or the first template if the default is “no template” |
| **Copy user** (naming) | **Standard User** | the default, from-scratch included |

Three things worth knowing:

- **It says where a window OPENS, not what it keeps.** Choosing something else in New User stays chosen;
  the default is not re-imposed when the window reloads its template list on activation.
- **Bulk Create always needs a template.** Every batch row builds from one and the CSV columns fill it
  in, so there is nothing for a batch to build from scratch. It uses the first template by name instead
  of selecting nothing and leaving the rows pointing at a template that is no longer shown.
- **A deleted or renamed default falls back** to the first template by name, and the windows still open.
  The setting itself is left alone rather than rewritten, so renaming a template and renaming it back
  does not lose the default in between.

Copy user's **Standard User** was hardcoded before this; it is now just the fallback when no default is
set, so nothing changes for anyone who does not set one.
## The same fields in every user form

*(2.3.10.)* **New User**, **Copy User**, a **Bulk Create** row and the **template editor** all show the same
details: job title, department, company, office, telephone, description, street, city, state, ZIP and
country, with **Add attribute…** for anything else in the attribute catalogue. It is one shared set of
fields, so they can't drift apart again. Before this, each form had its own subset.

| Form | What changed |
|---|---|
| **New User** | The details are shown whichever template is chosen, filled in from the template, and editable. They were hidden once a template was picked. A field you clear stays empty rather than the template's value coming back unseen, and switching template replaces only what you haven't typed over. A **Display name** box follows the template's pattern until you edit it. |
| **Copy User** | Company is copied too. Telephone and description start empty: like the employee ID, they belong to the person. The naming template's **proxy addresses** are suggested and written; Copy User used to write none. |
| **Bulk Create** | What is typed in **Add user…** goes into the row; a job title or department typed there used to be dropped. Reopening a row shows its CSV values in the matching fields and anything else as **Other attributes** rows. |
| **Template editor** | The logon name and display name patterns have their own boxes, and the details are the shared fields. The template's own description is labelled **Template description**. |

The **Other attributes** picker also works now. Its value pointed at a property the attribute list doesn't
have, so picking an attribute there could not set it.

## Logon names are at most 20 characters

*(2.3.10.)* A user's pre-Windows 2000 logon name can be at most 20 characters, and AD refuses a longer one only
when the account is written. New User, Copy User and Bulk Create now refuse it first, with the same rule Rename
uses. New User and Copy User show the problem under the logon-name box as soon as the name would be too long
(`{first}.{last}` makes `christopher.vanderberg`, 22 characters, of an ordinary name). Type a shorter one in
**Logon name override** (New User) or **Logon name** (Copy User). Bulk Create names the offending row; edit it,
or give the CSV a shorter **Logon name (sAMAccountName)**. The name is refused rather than shortened, because the
logon name also feeds the email address and UPN patterns, which a silent cut would change too.

## Building a user without a template

*(2.3.5.)* **No template — start from scratch** is the first entry in the New User template dropdown. The
details (above) start empty then, and anything left blank is simply not written.

New User used to *require* a template, and the requirement was narrower than it looked. The common name, the
logon name, the display name and the UPN were always derived from the names you type; the template only
layered defaults on top of that. A one-off account, a contractor, a service account that fits no template —
all of them had to borrow someone else's.

Three rules:

- **What you type wins.** Typed values apply after the template's defaults, the same rule mail and UPN
  already followed. With no template there is nothing to lose a fight with.
- **The logon name stays derived.** `sAMAccountName` is not offered as an ad-hoc attribute. It is computed
  from the names, and setting it by hand would let the logon name disagree with the common name and UPN
  computed from those same names.
- **Nothing is saved.** The entry is a choice, not a template, so it cannot be saved, exported or picked
  up by the template store by accident. Switching to it clears what the **template** supplied and leaves
  everything you typed alone. It can still be made the **default** — see above.

## Where the password and access pass end up

*(2.3.5.)* After a create, the **password** and the **Temporary Access Pass** appear in a highlighted panel
directly above the progress pane on both **New User** and **Copy user**, each with its own **Copy** button.

Both were already on the form — the password beside **Generate**, the pass under the TAP settings — but both
sat in the left-hand scrollable column. With your eyes on the progress log, the two values that have to be
captured before the window closes were off screen unless you knew to scroll for them. The panel is an
*additional* copy; neither value moved.

It appears only when there is something in it, and goes away with the form when you reset it.

*(2.3.5.)* The **Progress** pane now spans the full width of the New User window instead of sharing a narrow
column with the form. Copy user already did.

## Keeping a record of a creation

*(2.3.3.)* The **Progress** pane on **New User** and **Copy user** has **Copy log** and **Save log…**
beside it. Both produce the same text: a header naming what was done, to which account, by which
directory account and when, then every progress line as it appeared, then the closing outcome.

*(2.3.4.)* That record also lists **every attribute the account was created with**, by LDAP name,
sorted, with the count:

```
✓ Created CN=Jane Doe,OU=Sales,DC=contoso,DC=net
• Attributes set (7):
    company                 Contoso
    department              Sales
    displayName             Jane Doe
    mail                    jane.doe@contoso.net
    proxyAddresses          SMTP:jane.doe@contoso.net
    sAMAccountName          jdoe
    userPrincipalName       jane.doe@contoso.net
```

LDAP names rather than friendly labels, because the record gets filed against a ticket and
`sAMAccountName` is the name whoever picks it up can act on. They are recorded **after** the account is
created: until then they are a proposal, not a record.

**Save log…** defaults to the same folder scenario logs and deleted-group records go to
(**Settings ▸ Logs**), named `new-user-<name>-<date>.log` or `copy-user-<name>-<date>.log`.

> The record contains **no password and no Temporary Access Pass**. The password step says only that
> it was set; the TAP step only that one was issued. That holds for the attribute list too — an
> attribute whose name contains *password*, *pwd*, *secret* or *credential* is listed by name with its
> value shown as `(not recorded)`. Nothing the app sets today goes near those words; the check exists
> so that something added later cannot quietly start writing a credential to disk.

## Bulk Create Users

**Action ▸ New ▸ Bulk Create Users…** (or the **Bulk Create Users…** toolbar button) provisions many users in one pass.
Pick a batch **template** (it supplies target OU, UPN suffix, attribute/token defaults, and on-prem + cloud
groups), then build the batch list two ways:

- **Add user…** opens the **standard New User form** (in capture mode) so you configure each user with the
  exact fields you'd use to create one — per-user OU, manager, proxies, on-prem + cloud groups, and a
  per-user Temporary Access Pass. **Add to batch** validates and queues them (it doesn't create the account
  yet; the password and Entra-sync sections are hidden — the batch handles both). Its details go into the
  row too *(2.3.10.)*.
- **Import CSV…** adds rows in bulk (columns below).

The list is read-only; **double-click a row or click Edit** to reopen it in the New User form, or **✕** to
remove it. Cloud (Entra) groups and a Temporary Access Pass are **per user**.

### Phased run (scales for large batches)

1. Create **every** user on-prem (a single failure never aborts the batch).
2. If any row needs cloud (groups / a TAP), run **one** Entra Connect delta sync for the whole batch.
3. Wait for the new users to appear in Entra ID (one settle, then a shared poll).
4. Add each row's cloud groups and issue its Temporary Access Pass.

### Passwords

Each user gets a unique, human-readable **passphrase**. Users are **not** forced to change it at next
logon. Passphrases (and any TAPs) are shown **once** in the **post-run report** — copy them, or
**Export CSV…** (that export contains plaintext passwords, so it warns you; store it securely).
Passphrases and TAPs are **never written to the log**. If the post-create sync fails, the on-prem accounts
still exist and a **Retry cloud** button re-runs the sync/groups/TAP without recreating anyone.

### CSV columns

Header names, case-insensitive; unrecognized headers map to attributes by friendly name (e.g. `Title`,
`Department`, `Office`):

`First name`, `Middle name`, `Last name`, `Initials`, `Logon name (sAMAccountName)`,
`User logon name (UPN)`, `Email`, `Manager` (sAMAccountName / UPN / DN, resolved best-effort),
`Cloud groups` (`;`-separated names, resolved best-effort), `Issue TAP` (yes/true).

Anything that can't be mapped or resolved is reported as an import warning rather than dropped.
**Download CSV template** includes `Company`, `Office`, `Telephone number` and `Description` columns
*(2.3.10.)*.
