# Exchange Online (ExOL)

Unified Directory Manager talks to Exchange Online for the things Microsoft Graph **can't** do — mailbox
type conversion, forwarding, delegation, distribution-group membership, and distribution-group settings.

*(New in 2.3.0.)* Exchange Online is a **navigation section of its own**, not just a tab on a user. The
directory tree now carries two cloud roots, each with its own lists and its own properties pane:

| Tree root | Children |
|---|---|
| ☁ **Entra ID (cloud)** | Users, Groups, Devices |
| ✉ **Exchange Online** | 📬 Mailboxes, 📢 Distribution groups |

Both roots appear **only when you are signed in to Entra ID** (**File ▸ Settings ▸ Cloud**), because
Exchange borrows its access token from that sign-in — there is no second browser prompt.

The **Exchange Online** root is shown even when Exchange isn't configured, and even when PowerShell 7 or the
`ExchangeOnlineManagement` module is missing. That is deliberate: those failures are only discoverable on
first use, and **a missing section is indistinguishable from a bug** — so the section is always there and the
list pane tells you what to fix:

- *"Not signed in to Entra ID — sign in under File ▸ Settings ▸ Cloud."*
- *"Exchange Online isn't configured — set the tenant under File ▸ Settings ▸ Cloud, then reopen this list."*

Both Exchange lists render in the **same cloud pane** the Entra lists use — list on the left, properties
docked to the right (or below, if you've moved the dock; one setting moves both panes). Selecting a row loads
its properties; there is no third top-level pane to learn.

*(New in 2.3.0.)* Changing the tenant in Settings no longer needs an app restart — the Exchange layer is
re-pointed when the Settings dialog closes.

## Mailboxes

Select **Exchange Online ▸ Mailboxes** (or the **Exchange Online** root itself, which loads the same list).

### The list

The leading column is **Name** — it is fixed, it can't be turned off, and it carries the mailbox's display
name. The rest are chosen from **Columns ▾** and remembered per list, so a column added in a new version
stays off until you tick it once:

| Column | Shown by default |
|---|---|
| Primary SMTP | ✔ |
| Mailbox type | ✔ |
| User principal name | ✔ |
| Directory sync | ✔ |
| Alias | |
| Hidden from address lists | |
| Mailbox created | |
| Object ID | |

**Mailbox type** is shown in friendly form — *User*, *Shared*, *Room*, *Equipment* — not as the raw
`RecipientTypeDetails`. **Directory sync** reads *Synced* or *Cloud-only*.

**Show:** filters the rows already loaded — All, User mailboxes, Shared mailboxes, Rooms and equipment,
Synced from on-prem, Cloud-only. **Filter:** is a client-side quick filter over any loaded cell.
Neither goes back to the service.

**Double-click a mailbox** to open its properties in their own window.

### Searching

The **Search:** box is **server-side**. Type a term and press Enter or click **Search**; it matches
**display name, primary SMTP address or alias**. The client-side **Show:** and **Filter:** controls only
narrow what is already on screen, so a search is the only way to reach a row the list hasn't fetched.

**Wildcards you type are removed.** A `*` or `?` in the search box is stripped before the query is built,
because the app supplies its own leading and trailing wildcards and Exchange rejects one that lands
mid-string. On a large tenant expect a search to be the slow path — a leading wildcard always is.

### The cap, and how a capped list says so

Exchange PowerShell has **no continuation token**, so an Exchange list is **capped, not paged**. There is no
**Load more** button on either Exchange list, and there cannot be one.

| Limit | Value |
|---|---|
| Rows loaded into the list | **200** |
| Rows written by **Export all…** | **5000** |

The app asks the service for one row more than the cap, so a list that exactly fills 200 can be told apart
from one that was cut off. When it was cut off the status line says so rather than reporting a plain count
that would read as *"that's all of them"*:

> 200 object(s) — capped at 200; narrow the search to see the rest

**Export all…** runs under its own 5000 cap and appends its own sentence — *"capped at 5000; narrow the
search for a complete export"* — tracked separately, so an export's outcome can never rewrite what the list
itself is claiming. Exchange exports are named `exchange-…csv`, Entra exports `entra-…csv`.

The caps exist because of the timeout, not for tidiness: an unbounded sweep of a large tenant on one round
trip would time out, and **a timeout kills the shared PowerShell host** (see [Notes & behavior](#notes--behavior)).

### Mailbox properties

Every mailbox row is **read-only** — mailbox settings are changed through the **Actions** tab, not by
editing the list. An absent value renders as an em dash `—`, never as a blank. Each group below is its own
tab in the properties pane:

| Group | Contains |
|---|---|
| **Identity** | Display name, Alias, User principal name, Primary SMTP, Exchange GUID, Mailbox created, Directory sync |
| **Type and visibility** | Mailbox type, Hidden from address lists |
| **Addresses** | Primary, Secondary, Other |
| **Delivery and forwarding** | Forwarding to (internal), Forwarding to (external), Also deliver to this mailbox |
| **Quotas** | Issue warning at, Prohibit send at, Prohibit send/receive at, Using database defaults |
| **Hold and retention** | Litigation hold, Hold applied, Hold set by, Hold duration, Retention policy |
| **Archive** | Archive mailbox, Archive status (reported), Archive state, Archive GUID |
| **Protocols** | Outlook on the web, Exchange ActiveSync, MAPI (Outlook desktop), Exchange Web Services, IMAP, POP |

Two of those need explaining:

- **Archive mailbox** is the answer; **Archive status (reported)** is labelled that way on purpose. The
  presence of an archive is read from the archive **GUID**, because Microsoft documents `ArchiveStatus`
  reading *None* for a live archive after a re-license or a migration. Both values are shown; only the first
  is trusted.
- **Protocols** comes from a second cmdlet behind a second permission, and it degrades **as a whole group**.
  If that read fails the group collapses to one row, *"Could not be read: …"*, and shows nothing else.
  Rendering the six flags as `—` would use this pane's symbol for *"no value"* to mean *"we couldn't read
  it"*, and you would conclude ActiveSync was switched off.

### Load size and usage

**Load size and usage** sits in the pane header, beside the mailbox name, on mailboxes only. It adds a ninth
group, **Size and usage**, and selects it:

| Row | From |
|---|---|
| Mailbox size | `TotalItemSize` |
| Items | `ItemCount` |
| Recoverable items size | `TotalDeletedItemSize` |
| Recoverable items | `DeletedItemCount` |
| Last logon | `LastLogonTime` |

**Why it is a separate button rather than part of the normal load** — and why it is never run across a list:

- It queries the **mailbox store**, not the directory, so it is slower than everything else in the pane.
- `Get-EXOMailboxStatistics`, the cmdlet behind it, takes **one mailbox per call**.
- Fanning that across a list is the canonical way to exhaust the Exchange throttling budget and trigger
  *Micro Delay Applied*.

So it is asked for, on one selected mailbox at a time. The button switches itself off once the figures are on
screen, so it can't invite a second expensive read of the same mailbox. Performing a **mailbox action**
rebuilds the pane and clears the figures — press it again if you still need them.

### Rename

*(2.3.10.)* A mailbox's pane has a **Rename…** button under its name. Every name and address of a synced
mailbox is mastered in Active Directory, so the dialog follows the mailbox's user there by its SID and renames
it in AD, optionally with a new logon name and primary address. See
[Renaming users](Users-Computers-and-Groups#renaming-users).

## Mailbox actions

The **Actions** tab appears on any mailbox. Nothing is fetched automatically — **Look up mailbox** is a
button, because the first Exchange connect of a session can take several seconds.

| Action | What it runs |
|---|---|
| **Look up mailbox** | `Get-Mailbox` plus the current delegate list |
| **Convert to Shared** | `Set-Mailbox -Type Shared` |
| **Convert to Regular** | `Set-Mailbox -Type Regular` |
| **Set forwarding…** | `Set-Mailbox -ForwardingAddress` (+ *Also deliver a copy to the mailbox*) |
| **Clear forwarding** | `Set-Mailbox -ForwardingAddress $null` |
| **Add delegate…** | `Add-MailboxPermission` / `Add-RecipientPermission` / `Set-Mailbox -GrantSendOnBehalfTo` |
| **Change…** (on a delegate) | the same cmdlets, but only for the difference — it grants the rights you ticked and removes the ones you cleared |
| **Remove** (on a delegate) | `Remove-MailboxPermission` / `Remove-RecipientPermission` / `Set-Mailbox -GrantSendOnBehalfTo` |

Delegate rights are **Full Access**, **Send As** and **Send on Behalf**, with an **Auto-map (Full Access)**
checkbox. Each right is applied **independently and idempotently** — *already exists* counts as success on an
add, *not present* counts as success on a remove, and one failing sub-operation does not skip the others.
Errors are collected and reported together.

**Convert only ever runs between Regular and Shared.** Both convert buttons are hidden on a room or equipment
mailbox, which is neither.

Every action confirms first, then **re-reads**. *(New in 2.3.0.)* The re-read now refreshes the whole pane,
not just the Actions tab: the **Type and visibility** and **Delivery and forwarding** groups and the list's
**Mailbox type** column are all updated. Two things happen afterwards, both normal — the tab strip returns to
the first properties tab (one click back to **Actions**), and any size-and-usage figures are cleared.

### The same control, in two places

The Actions tab and the **ExOL** tab on an on-premises user's edit pane are **one control on one view
model**, not two implementations. That is deliberate: the two surfaces reach different objects — **the ExOL
tab remains the way to reach a hybrid user who has no row in the Exchange mailbox list at all** — but the
actions themselves must never drift apart.

## Distribution groups

Select **Exchange Online ▸ Distribution groups**. This list holds **distribution lists** and **mail-enabled
security groups**. **Microsoft 365 (unified) groups are not here** — they are Graph-managed and belong to the
Entra Groups list. Neither are **dynamic** distribution groups, which Exchange returns from a different
cmdlet entirely.

### The list

| Column | Shown by default |
|---|---|
| Primary SMTP | ✔ |
| Type | ✔ |
| Directory sync | ✔ |
| Managed by | ✔ |
| External senders | ✔ |
| Join restriction | |
| Alias | |
| Hidden from address lists | |
| Created | |
| Object ID | |

**External senders** reads *Allowed* or *Blocked* — the plain-English inverse of what Exchange actually
stores, which is a requirement to authenticate.

**There is no member-count column.** `Get-DistributionGroup` does not return a count, and computing one would
cost a separate membership call **per row** on a channel that runs one operation at a time.

**Show:** offers All, Distribution, Mail-enabled security, **Cloud-only (editable here)**, Synced from
on-prem, and External senders allowed. The *editable here* wording is the point of that filter — it answers
*"which of these can I actually change from here?"*.

**Double-click a group** to open its membership editor. Its settings are already in the pane beside the list,
so double-click is given to the thing you activated the row for. The same editor opens from the **Members…**
button in the properties pane header.

*(2.3.10.)* The **Rename…** button beside it renames the group: its name and display name together, and
optionally its primary address, keeping the old address as a secondary. A synced group is renamed in Active
Directory instead. See [Rename](Users-Computers-and-Groups#rename).

### What you can edit

*(New in 2.3.0.)* Three facts read when the pane opens decide what it offers: whether the group is **synced
from on-premises**, whether it is a **mail-enabled security group**, and whether it is a **room list**.

Editable rows are white; read-only rows are grey. Change what you need across any group of settings, then
**Save changes** (or **Revert**, which reloads the group and discards your edits) from the bar at the foot of
the pane — it appears only once you have changed something, and every edit is saved together in one call.

**The save is confirmed first**, and the confirmation lists every row it is about to change with the value it
will write — an emptied row reads *(clear)*. One save can reach across every group in the pane, and that
dialog is the only place the whole of it is visible at once.

Every **yes/no and multiple-choice setting is a drop-down, not a text box**, because typing the value would
be a spelling test whose wrong answers are either a silent no-op or a raw service error.

| Setting | Group | Choices |
|---|---|---|
| **Description** | Description | free text, clearable |
| **MailTip** | Description | free text, clearable, **max 175 characters** |
| **Room list** | Identity | Yes / No — **one way only**, see below |
| **Hidden from address lists** | Visibility | Yes / No |
| **Members can join** | Ownership and joining | Open / Closed / ApprovalRequired |
| **Members can leave** | Ownership and joining | Open / Closed |
| **External senders** | Mail flow | Allowed / Blocked |
| **BCC blocked** | Mail flow | Yes / No |
| **Delivery reports go to** | Mail flow | Message sender / Group owner |
| **Send auto-replies to sender** | Mail flow | Yes / No |
| **Moderated** | Moderation | Yes / No |
| **Notify senders** | Moderation | Always / Internal / Never |
| **Secondary** | Addresses | free text, `;`-separated |

**Delivery reports is one decision, not two.** Exchange stores it as two flags, and Microsoft documents
setting **both, or neither**, as leaving messages to the group with no return path — which some mail servers
reject. The pane offers a single two-value choice and always writes both flags together.

**If Exchange returns a value the pane doesn't recognise**, the row is downgraded to read-only rather than
being offered for editing, so a save can never overwrite something that was never read.

### Email addresses

The **Addresses** group has four rows and only one of them is editable:

| Row | State | Why |
|---|---|---|
| **Primary** | read-only | Changing the address replies come from redirects the group's mail and stops the old address working. Left to the Exchange admin center. |
| **Secondary** | **editable** | Extra addresses that also deliver here, separated by semicolons. Adding or removing one never changes the address replies come from. |
| **Service (routing)** | read-only | Microsoft 365 maintains these for routing; removing one breaks mail flow and the service restores it anyway. |
| **Other** | read-only | Not SMTP addresses (x500, sip). They exist so replies to old messages still resolve. |

Anything ending `.onmicrosoft.com` is classed as a **service (routing)** address and is **held out of the
editable Secondary row entirely**, rather than offered and then refused.

A secondary-address edit is written as an **add/remove difference, never as a replacement of the whole
collection**. Handing Exchange a whole address collection with no primary entry in it makes Exchange
**promote the first address to primary** — the exact accident the read-only Primary row exists to prevent.

Typed addresses are checked before the save: no `:` anywhere (a type prefix is precisely how a reply address
gets moved), exactly one `@`, not at either end, and no whitespace. If you type something Exchange considers
equivalent to what is already there — a different case, a different order — the row is reported back as
unchanged rather than counted as saved: *"…already matched what was typed; Exchange ignores case and order."*

### The six recipient lists

Six settings hold **people, not text**. Each shows names and is edited through a picker behind an **Edit…**
button:

| Row | Group | Exchange property |
|---|---|---|
| **Owners** | Ownership and joining | `ManagedBy` |
| **Send on behalf** | Ownership and joining | `GrantSendOnBehalfTo` |
| **Accept only from** | Mail flow | `AcceptMessagesOnlyFromSendersOrMembers` |
| **Reject from** | Mail flow | `RejectMessagesFromSendersOrMembers` |
| **Moderators** | Moderation | `ModeratedBy` |
| **Bypass moderation** | Moderation | `BypassModerationFromSendersOrMembers` |

The pane shows display names, and **five of the six cost nothing to read** — Exchange resolves those itself,
on the same call that fetches the group. **Reject from** is the exception: Exchange offers no display-name
switch for that one property, so the app resolves it itself, one lookup per entry against a per-read budget.
Past the budget the row shows the raw value Exchange returned rather than a guess, and the count goes to the
log. A very long **Reject from** list is therefore the one row here that can read as identifiers instead of
names.

**Addresses are resolved only when you open the editor**, because a display name can't be written back, and
resolving on open would add a directory lookup per entry to every group you clicked on.

*(New in 2.3.0.)* **Each list is saved as a difference — what you added and what you removed — not as a
replacement.** That matters for one very common case: a group whose **Owners** already read *Organization
Management*. A role group is not a mail recipient, so Exchange will report it as an owner but will never
accept it back — `ManagedBy` requires a mailbox, mail user or mail-enabled security group. A whole-list
replacement could only ever delete such an entry, which is why the list is never replaced.

Now, **an entry the app cannot name is neither added nor removed**. It stays an owner whatever else you
change on that row, and it stays visible in the row, because dropping it from the display would make the pane
lie about who owns the group.

**One refusal remains, by design.** A list with more entries than can be resolved in a single read cannot be
edited here — the picker would show you only part of it: *"This list has more entries than can be resolved in
one read (N of M were not looked up), so it can't be edited here. Change it in the Exchange admin center."*
Note the wording — that is a limit of this app, not evidence that your directory is full of deleted accounts.

## What this app will not change, and why

This is the section worth reading before you go looking for a missing edit control. Each of these is a
deliberate exclusion with a reason, not an oversight. Every property row in the cloud pane also carries a
small grey **"?"** beside its label — hover or click it for one sentence saying what the setting is and,
underneath, why it can't be changed. A row with no **"?"** simply has no explanation written for it.

| Not editable | Why |
|---|---|
| **Display name** (rename) | A group naming policy rewrites a display name on edit as well as on create — and administrators are **exempt** from it, so the same save behaves differently for you than for everyone else. The separate **Name** row beside it is not offered either: neither name is a value this app ever sends. |
| **Alias** | Wherever an email address policy applies — the usual case for a cloud group — changing the alias also **rewrites the primary address**, which redirects mail and stops the old one working. The pane shows an **Email address policy** row precisely so this consequence is visible. |
| **Primary address** | Changing the address replies come from redirects the group's mail and stops the old address working. |
| **Service (routing) addresses** (`*.onmicrosoft.com`) | Microsoft 365 maintains them for routing and hybrid mail flow; removing one breaks delivery and the service puts it back anyway. |
| **Other addresses** (x500, sip) | Not SMTP addresses. They exist so replies to old messages still resolve. |
| **Membership hidden** | Shown, and labelled *(permanent)*, because it **cannot be undone**. Exchange would accept turning it **on** later; Microsoft documents no way to turn it back **off**, so this app offers it only at **create** time, behind an explicit confirmation. |
| **Room list**, once set | `-RoomList` is a switch with **no documented off value**, and the repair Microsoft documents for a room list that must become an ordinary group again is an **Active Directory attribute a cloud-only group does not have**. A Yes-to-No choice would report success and change nothing, so the row closes once it reads Yes. While the group is *not* a room list the row is editable — its **"?"** carries the warning that setting it cannot be undone, and the save confirmation repeats that warning as a line of its own. |
| **Room list** on a mail-enabled security group | Only a distribution list can be marked as a room list. |
| **Max send size / Max receive size** | Microsoft documents both parameters as **available only in on-premises Exchange**. Exchange Online takes the message-size limit from the organization, so an editor here would be one that never works. They are read, never written. |
| **Custom attributes 1–15** | Not present on the pane at all — changing one can silently change what a **dynamic** membership rule matches. |
| **Group type** (distribution ↔ mail-enabled security) | `Set-DistributionGroup` has no `-Type` parameter. The conversion is not possible from any tool driving this cmdlet. |
| **Deleting a distribution group** | Out of this app entirely. It is the one group operation with **no recycle bin and no recovery** — a distribution group is permanently deleted immediately, unlike Microsoft 365 and security groups — and the Exchange admin center already does it. |
| **Every mailbox property row** | Mailbox settings are changed through the mailbox's own **Actions**, not by editing the list. |

Three more rules make rows read-only only **sometimes**, and you will meet all three:

- **Everything, on a group synced from on-premises AD.** Exchange Online rejects every write against a synced
  object, and **in a hybrid org that is the default case, not an edge case**. A synced group overrides every
  other reason: every row reads *"Synchronized from on-premises Active Directory… so this has to be changed
  in Active Directory."* The membership editor replaces its buttons with the same explanation, because a
  live-looking button that silently does nothing is worse than a disabled one.
- **Members can join / Members can leave, on a mail-enabled security group.** *"A mail-enabled security
  group can only be Closed. Exchange rejects Open, and accepts ApprovalRequired without ever sending join
  requests to an owner."* The second half is the important part — a setting that appears to work and doesn't.
- **Delivery reports go to, when the group is already in an invalid state.** If the group currently reports to
  *both the sender and its owner*, or to *nobody*, the row shows what it really is and goes read-only:
  *"Correct it in the Exchange admin center and this becomes editable."* The app never silently normalises it.

## Adding members from a pasted list

*(New in 2.3.0.)* The distribution-group membership editor has a **Paste a list…** button beside
**Add members…**. Paste addresses, aliases or names — one per line, or straight out of an Outlook **To:**
field — press **Resolve**, and review what each line resolved to before anything is written. Nothing is
added until you confirm the full list.

On this path Exchange resolves the terms, so **any recipient type can come back** — a distribution group, a
mail contact, a shared mailbox. Candidates that are not people carry their type in square brackets in the
review grid and in the confirmation; read that suffix, because nesting a group inside a group is invisible
afterwards.

On a group **synced from on-premises AD** the editor hides **every** button that writes — **Add members…**,
**Paste a list…** and **Remove selected** alike — and puts the reason at the top of the window instead:
*"This group is synchronized from on-premises Active Directory. Its membership is mastered there and can't be
changed in Exchange Online — edit it in Active Directory instead."* Only **Close** is left.

The full treatment — accepted formats, the review grid, what stops a commit, and the 100-entry limit — is in
[Users, Computers & Groups](Users-Computers-and-Groups).

## Creating cloud groups

*(New in 2.3.0.)* One dialog creates all four kinds of cloud group: right-click **Entra ID (cloud) ▸ Groups** or
**Exchange Online ▸ Distribution groups** and choose **New Cloud Group…**, or use **Action ▸ New ▸ Cloud Group…**
while a cloud list is showing. The tree entry preselects the type that matches the node you clicked.

**Which backend a kind goes to is not a preference — it is the only route that works:**

| Group type | Backend | Call |
|---|---|---|
| **Security (Entra ID)** | Microsoft Graph | `POST /groups` |
| **Microsoft 365 (Entra ID)** | Microsoft Graph | `POST /groups`, `groupTypes: ["Unified"]` |
| **Distribution list (Exchange Online)** | Exchange Online | `New-DistributionGroup -Type Distribution` |
| **Mail-enabled security (Exchange Online)** | Exchange Online | `New-DistributionGroup -Type Security` |

Graph answers a request to create either of the bottom two with **400 — "Cannot Create a mail-enabled
security groups and or distribution list"** (the grammar is the live service's, not ours), and it is
read-only for those kinds afterwards too: it answers a distribution list's membership with **403**. The
routing is the same for every operation, not just create:

| Group kind | Create | Membership | Properties |
|---|---|---|---|
| On-prem AD (any scope) | LDAP | LDAP | LDAP |
| Entra security | Graph | Graph | Graph |
| Microsoft 365 (unified) | Graph | Graph | Graph |
| Distribution list | Exchange Online | Exchange Online | Exchange Online |
| Mail-enabled security | Exchange Online | Exchange Online | Exchange Online |

**The name and alias rules differ by backend, and the dialog re-checks both when you change the type** — a
value that was legal a moment ago can stop being legal without you touching it. An alias is required for
every kind, including a mail-disabled security group. The checks are client-side because the server-side
failures are unhelpful: **Exchange does not reject a bad alias, it silently rewrites it** (spaces stripped,
unsupported characters turned into `?`). Two rules worth knowing: the Exchange **Name** caps at **64**
characters where Graph allows 256, and an `&` is refused in an Exchange alias even though Exchange accepts
it — it isn't supported for directory synchronisation.

**Settings that can only ever be set at create time** are on the dialog for that reason:

- **Allow mail from external senders** — off by default, matching Exchange. A new distribution list otherwise
  **silently rejects all external mail**, so the dialog always sends the value explicitly rather than leaving
  it to the service default.
- **Hide the membership list (permanent)** — confirmed before it is applied: *"This cannot be changed later —
  the group would have to be deleted and recreated."*
- **Send a welcome email to the initial members** (Microsoft 365 only) — **off** by default. An admin
  building a group from a directory tool is not announcing it, and by the time anyone notices, the mail has
  reached real people.
- **Hide the group in Outlook** (Microsoft 365 only) — off by default.

**Owners** behave differently per backend, and the difference is visible. On the Graph path the signed-in
admin is **seeded** as owner, because an admin creating a security group with nobody picked produces an
**ownerless group** — Graph auto-assigns the creator only for Microsoft 365 groups or for non-admin callers.
On the Exchange path owners go **on** the create, where one unresolvable owner loses the whole group, and the
seeded value is a UPN that need not be a mail address — so switching to an Exchange type visibly drops the
**seeded** row (an owner you picked yourself is yours and stays). Exchange assigns an owner itself, so there
is no ownerless hazard on that side. Owners and members with no mail address are refused up front on the
Exchange path, marked *(no mail address)*.

After a create the app reloads the list with the new group's name **pre-seeded as a search**, then selects the
new row. A blind reload doesn't work — Graph pages, Exchange caps at 200 — and a group missing from an
arbitrary first page reads as a failed create. If the row still isn't listed, the app says so plainly rather
than leaving you to guess. The name **echoed back by the service** is used in preference to the one you
typed, because a tenant naming policy can rewrite it.

> **A tenant policy can block this, and only at write time.** Microsoft 365 group creation, security group
> creation and naming policies are all tenant settings, and **Global and User Administrators are exempt from
> naming policy** — so a create will test clean for an admin and fail for everyone else. The app shows the
> policy error **verbatim** rather than reinterpreting it as a permissions problem.

## In scenarios and at user creation

Exchange Online actions are also available away from this section — see [Scenarios](Scenarios):

- Convert to Shared / Regular; set / clear forwarding.
- **Delegate the mailbox to the user's manager** (Full Access, auto-mapped; skipped if there's no manager).
- **Cloud: remove from all groups** — that step routes distribution lists and mail-enabled security groups to
  Exchange Online, which is the only channel that can change their membership. (The *add / remove specific
  cloud groups* steps go through Graph, which can't.)

**The license-removal guardrail is not a scenario step** — it sits on the cloud pane's **Licenses** tab.
Removing a licence there warns first when the mailbox is still *regular*, so a departing user's mailbox
survives unlicensing (an unlicensed *shared* mailbox is retained, capped at 50 GB; an unlicensed *regular*
mailbox is deleted after ~30 days). See [Entra ID (Cloud)](Entra-ID-Cloud).

At **user creation**, a new user can be put into **Exchange distribution lists and mail-enabled security
groups** alongside on-prem and Entra groups, and those adds run post-sync. They reach the new user by four
routes: the unified group picker (**New User**, and a **template**), the memberships **Copy User** carries
over from the source user, and the group names in a **Bulk Create** CSV — or, where the CSV names none, the
selected template's. See [Templates & Bulk Create](Templates-and-Bulk-Create). *(New in 2.3.0.)* A brand-new user's
Exchange recipient can lag the Entra sync, and those adds now **retry automatically** when the failure means
"the directory hasn't caught up yet" — ten attempts, ten seconds apart by default, per group, and settable
under **Settings ▸ Retries** *(2.3.5)*. A **permissions** failure
is never retried: it is reported immediately, because a broad retry turns a real, permanent failure into a
long wait ending in the same error.

## How it works

ExOL actions run **out-of-process** in the machine's **PowerShell 7** using the
**`ExchangeOnlineManagement`** module. The app connects with an access token **borrowed from the Entra
sign-in** (scope `https://outlook.office365.com/.default`), so there's no second browser prompt. A single
`pwsh` session is kept warm and reused across operations.

> **Why out-of-process?** In-process hosting was tried first and abandoned: the EXO module bundles
> MSAL / Azure.Core versions that conflict with the Graph SDK's in a single process, and
> `Connect-ExchangeOnline` fails with *"Module could not be correctly formed."* A separate process gets
> clean assemblies and a correct module environment. The app therefore does **not** bundle PowerShell —
> it's a per-machine runtime prerequisite.

## Prerequisites

On each machine that will use ExOL features:

1. **PowerShell 7 (`pwsh`)** installed — found on `PATH` or at `%ProgramFiles%\PowerShell\7\pwsh.exe`.
2. The **`ExchangeOnlineManagement`** module:
   ```powershell
   Install-Module ExchangeOnlineManagement -Scope AllUsers   # or -Scope CurrentUser
   ```
3. In **Entra**, grant the app registration the **delegated `Exchange.Manage`** permission on
   *Office 365 Exchange Online*, **with admin consent**.
   - ⚠️ This is the permission the module's token flow needs. The REST-API permission **`Exchange.ManageV2`
     is NOT sufficient** — it can't convert mailboxes / set forwarding.
   - After granting it, **sign out and back in** to Entra in the app so the token is reissued with the new scope.

Creating **Entra security and Microsoft 365 groups**, and managing their membership, uses the delegated
**`Group.ReadWrite.All`** scope the app already requests — so there is **no scope change and no forced
re-consent** for existing users. (`Group.Create` is application-only and can't be requested as a delegated
scope, so `Group.ReadWrite.All` is the correct and only choice.)

If `pwsh` or the module is missing, the list pane and the ExOL tab show a clear message on first use. The
first mailbox look-up per session takes a few seconds while the Exchange Online session is established; it's
reused after that.

## Exchange RBAC

The roles the signing-in admin needs **differ per operation**, and 2.3.0 raised the bar because the app now
writes more than it used to:

| What you're doing | Role |
|---|---|
| **Reading** mailboxes and distribution groups | **Recipient Management** (or Exchange Administrator) |
| **Changing a distribution group** — its membership **or** its settings | additionally **Organization Management**, **or** the **Security Group Creation and Membership** role |
| **Creating** a distribution list or mail-enabled security group | the **Distribution Groups** management role — Recipient Management alone does not carry group creation |

Membership and settings writes pass `-BypassSecurityGroupManagerCheck`, which is what needs the extra role.
It is passed because **a group's owner is usually a role group that no individual is a "manager of"**, and
without it every edit fails for a reason unrelated to the edit. (That switch's role requirement is one of the
items the release plan flags for confirmation against a live tenant — so if a group edit fails on
permissions, it is the first thing to check.)

**How an RBAC failure is reported:** the app **keeps Exchange's own message** and appends a hint — *"…the
signed-in admin is probably missing the Exchange management role this particular action needs (they differ
per operation; see the README)."* An earlier version named a fixed role in a sentence of its own, which confidently sent
people to the wrong role and threw away the original text — which is exactly what a **tenant policy**
rejection needs surfaced word for word. For the same reason a bare *"insufficient"* in an error is not
treated as a permissions problem: policy rejections contain that word too.

## Notes & behavior

- **The Exchange session is shared, and a timeout destroys it.** Single-object operations get 90 seconds and
  list operations 180. An Exchange cmdlet can't be interrupted mid-run, so a timeout **kills the hosted
  `pwsh` process** — taking the ExOL tab, the licence guardrail and any scenario in flight with it. The next
  operation restarts the process and reconnects. This is the reason the lists are capped and the reason
  pasted lists are resolved in batches rather than in one call.
- **An expired session gets one automatic retry.** The app detects the expiry, reconnects and re-sends the
  operation once.
- **Boolean-ish EXO properties** are returned as the **strings** `"True"` / `"False"` by EXO v3. In
  PowerShell every non-empty string is truthy, so `-not "False"` is false — the app compares these as strings
  throughout rather than negating them, which is why delegate, forwarding and sync state display accurately.
- **Membership reads are not silently truncated.** The default page for a membership read is 1,000 and cuts
  off without saying so, which on a membership list would read as the complete membership. The app asks for
  all of it.
- **Adds and removes are one call per member.** That is what the cmdlets accept, and the channel runs one
  operation at a time regardless, so N members is N round trips. Each is reported individually, and the list
  is **re-read from the server** afterwards rather than patched locally — the server is the authority on what
  actually stuck. Both directions are idempotent: *already a member* on an add and *isn't a member* on a
  remove are treated as success.
- **Distribution / mail-enabled security group removal** addresses the member by UPN (or a group member's
  SMTP) and the group by its primary SMTP. Groups that are **on-prem-synced** aren't touched here — manage
  those on the AD side.
- **Owner and recipient names are resolved on a budget.** Every lookup is a round trip on a serialised
  channel, so each operation has a hard limit; past it the raw value is shown and the count is written to the
  log rather than a guess being cached. *Resolved*, *not found* (a deleted account) and *not looked up* (the
  budget ran out) are kept distinct throughout — reporting a long list as one full of deleted accounts would
  send you looking for a problem in your directory that is really this app's limit.
- **A new Microsoft 365 group's mailbox takes time to exist.** Microsoft documents typically under 30
  minutes, up to 24 hours, which is why the app never chains an Exchange cmdlet onto a Graph create. The lag
  runs the other way as well, and the create dialog says so: *"A new Exchange group appears here immediately,
  but can take a while to show up in the Entra ID list."*
- **Failure reporting in scenarios:** if a removal fails, the step is reported **failed** (not a false
  success), but the run **still continues** to later steps. The operation log records which groups **were**
  removed along with the identity needed to re-add them.

## Common errors

See [Troubleshooting](Troubleshooting) — including *"Module could not be correctly formed"* (almost always
the `Exchange.Manage` permission / re-sign-in) and the pwsh/module-missing message.

Related: [Entra ID (Cloud)](Entra-ID-Cloud) for the cloud sign-in and Entra group management,
[Users, Computers & Groups](Users-Computers-and-Groups) for on-premises groups and the pasted-member list.
