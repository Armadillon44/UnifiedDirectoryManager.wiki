# Entra ID (Cloud)

For objects synced to **Entra ID (Microsoft 365)**, the app can manage the cloud twin alongside the
on-prem object. Sign in to Entra via **File ▸ Settings ▸ Cloud** (interactive browser sign-in — a public
client app registration, no client secret). The cloud layer uses the Microsoft Graph SDK.

## The sign-in is checked at startup

*(New in 2.3.4.)* When the app opens it checks whether the saved Entra ID sign-in still works, and
shows a yellow bar with a **Sign in…** button if it does not. **Tools ▸ Sign in to Entra ID…** does
the same thing deliberately.

It checks by **actually asking for a token**, not by looking at whether a sign-in was once saved. The
saved sign-in outlives the token it was saved with — `graph-auth.bin` stays on disk after the refresh
token ages out (roughly 90 days idle), after consent is withdrawn, and after the account is disabled.
Reporting from the saved record would say “signed in” for an account that stopped working months ago,
and you would find out at the first cloud operation of the day instead.

**It never opens a sign-in window by itself.** Opening the app to look up an on-prem user does not put
a browser in front of you.

Three things it deliberately does not do:

- **Nothing at all if Entra ID was never set up on the machine.** No tenant, no warning.
- **It does not say “signed out” when it could not tell.** If the token endpoint is unreachable, the
  bar says the check could not be completed and quotes why — and offers **no** Sign in button, because
  signing in cannot fix a network that is down.
- **It does not hold up startup.** The check runs after the on-prem connection attempt, and a failure
  inside the check never stops the app opening.

## Cloud tab

On a synced user, computer or group, the **Cloud** tab resolves the Entra twin — a user by its UPN, a group
by its on-prem SID, a computer by its name — and then shows the **same pane** the Entra lists show, with the
same tabs (below).

Which tab carries the group information depends on what you selected, because those are two different
questions. A **user** or a **computer** gets **Member Of** — the cloud groups it belongs to, each classified
by kind:

- **Microsoft 365** groups
- **Security** groups
- **Mail-enabled security** groups
- **Distribution** lists

…and by membership (**Assigned** vs **Dynamic**) and **Origin** (**Cloud-only** vs **Synced** from on-prem).

A **group** gets **Members** instead — what is in it, rather than what it is in.

## What you can do

- **Account state** — enable / disable the Entra account, revoke sign-in sessions.
- **Cloud groups** — add / remove the object from cloud groups. Note the limits:
  - **Dynamic** memberships are rule-managed and can't be edited directly.
  - **Synced** groups are on-prem-mastered — manage their membership on the AD side.
  - **Distribution lists / mail-enabled security groups** can't be modified through Graph at all — the app
    routes those to the **Exchange Online** module instead (see [Exchange Online](Exchange-Online)).
- **Create a cloud group** — security, Microsoft 365, distribution or mail-enabled security (below).
- **Licenses** — assign and remove them on a cloud user (below).

## Creating a cloud group

*(New in 2.3.0.)* Right-click **Entra ID (cloud) ▸ Groups** or **Exchange Online ▸ Distribution groups** in
the tree and choose **New Cloud Group…**, or use **Action ▸ New ▸ Cloud Group…**, which appears while a cloud
list is in the pane. A cloud group has no container to be created in, which is why the entry hangs off the
group **lists** rather than off a container node; the node you start from preselects the type — *Security*
from the Entra Groups node, *Distribution list* from the Exchange one.

### Which kind goes through which backend

| Group type | Created through | Membership and settings afterwards |
|---|---|---|
| **Security (Entra ID)** | Microsoft Graph | Graph |
| **Microsoft 365 (Entra ID)** | Microsoft Graph | Graph |
| **Distribution list (Exchange Online)** | Exchange Online | Exchange Online |
| **Mail-enabled security (Exchange Online)** | Exchange Online | Exchange Online |

**The routing is a requirement, not an optimisation.** Graph refuses to create the bottom two outright, and
it stays read-only for them afterwards — it answers a distribution list's membership with **403**. So
everything about those two kinds runs through the Exchange Online module (see
[Exchange Online](Exchange-Online)), which addresses people by **email address** rather than by directory
object id. That is also why an owner or member with no mail address is refused up front on those two types:
the picker itself lets you choose them, and the create dialog then declines to take the row, naming it on its
status line — *"Skipped: Jane Doe (no mail address)"*. Better there than in a create Exchange rejects whole.

### The dialog

| Field | Notes |
|---|---|
| **Group type** | Picks the backend, per the table above. |
| **Name** | Up to 256 characters through Graph, but only **64** through Exchange, which is where `New-DistributionGroup` caps. |
| **Mail nickname** / **Alias** | The label changes with the type. It follows the name until you edit it, and it is **required for both backends** — including a security group that isn't mail-enabled. |
| **Description** | Optional. |
| **Visibility** | Private / Public. Microsoft 365 only; it means nothing for the other kinds. |
| **Owners** | Optional, picked from the directory. |
| **Members** | Optional initial members. |

**Names and aliases are validated here, before the call, against the rules of the backend you picked** —
because the server-side failures are unhelpful. Exchange in particular does not reject a bad alias: it
silently rewrites it, stripping spaces and turning unsupported characters into `?`.

- **Mail nickname** (Graph): ASCII only, 64 characters, and none of `@ ( ) \ [ ] " ; : < > , .` or space.
  The period is excluded because Graph's *update group* documentation forbids it even though *create*
  doesn't — the safe intersection of the two.
- **Alias** (Exchange): letters, digits and ``! # $ % & ' * + - / = ? ^ _ ` { | } ~ .`` only, no spaces, no
  leading or trailing period, no `..`, ASCII only — and **no `&`**. Exchange accepts an ampersand;
  directory synchronisation breaks on it.

Changing the **Group type** re-validates a name and alias you have already typed, because a value that was
legal a moment ago can stop being legal without you touching it — Exchange's 64-character name is usually
the one that bites.

### Settings that can only be chosen as the group is created

These are on the dialog because there is no second chance at them:

| Option | Offered for | Why it's here |
|---|---|---|
| **Allow mail from external senders** | the two Exchange kinds | **Off by default, matching Exchange.** A new distribution group accepts mail only from authenticated (internal) senders and silently rejects everything from outside, so the app always sends the value explicitly rather than leaving it to that default. |
| **Send a welcome email to the initial members** | Microsoft 365 | **Off by default.** Microsoft 365 emails everyone you add unless that is suppressed *as the group is created*, and suppressing it is only possible then. An admin building a group from a directory tool isn't announcing it — and by the time anyone notices, the mail has reached real people. |
| **Hide the group in Outlook** | Microsoft 365 | Same footing: keeps the group out of Outlook's group list and address-book experiences, and can only be set while the group is being created. |
| **Hide the membership list (permanent)** | every kind except plain security | Confirmed before it is applied. It can **never** be undone — revealing the membership again means deleting and recreating the group — and for an Entra ID group this is the only chance to set it at all. |

### Owners

For the two **Graph** kinds the dialog seeds the **signed-in admin** as owner, because an *admin* who
creates a security group and picks nobody produces an **ownerless group**: Graph assigns the creator
automatically only for Microsoft 365 groups, or for callers who aren't admins.

Switching to an Exchange type visibly **drops that seeded row** — only the seeded one; an owner you picked
is yours. Exchange puts owners **on** the create, where one it can't resolve loses the whole group, and the
seeded value is a user principal name, which need not be a mail address. There is no ownerless hazard on the
Exchange side: Exchange assigns an owner itself.

On the Graph path **nothing is bound into the create itself** — not owners, not members. Any principal
reference is a property of the request body, so one stale id would fail the whole create with an error
naming no principal at all. Each is bound afterwards in its own call, so a bad one degrades to a **warning
naming it**, against a group that exists.

### After the create

- The list reloads with the new group's name **pre-seeded as a server-side search**, and the new row is
  selected. A blind reload doesn't work: neither backend returns a brand-new object on an arbitrary first
  page, so the group you had just made would be missing and would read as a failed create. If the row still
  isn't listed, the app says so rather than leaving you to conclude the create failed.
- The name **the service echoes back** is preferred over the one you typed, because a tenant naming policy
  can rewrite it.
- An Exchange create reloads only the **Exchange** list, and a Graph create only the **Entra** list. The
  dialog warns about the same thing: *"A new Exchange group appears here immediately, but can take a while
  to show up in the Entra ID list."* A new Microsoft 365 group's mailbox takes roughly 20–30 minutes to
  provision, so don't expect an Exchange operation against one to work straight away.

**Tenant policy can block a create invisibly, and only at write time.** Microsoft 365 group creation is
governed by `EnableGroupCreation`, security group creation by the authorization policy's
`allowedToCreateSecurityGroups`, and a naming policy can rewrite or reject the name outright. **Global and
User Administrators are exempt from naming policy**, so it will test clean for an admin and fail for
everyone else. The app shows the policy error the way the service worded it rather than reinterpreting it,
because a rejection reworded as a permissions problem sends you to fix the wrong thing.

## Adding many members by pasting a list

*(New in 2.3.0.)* An Entra group's **Members** tab carries **Paste a list…** beside **Add members…**. Paste
addresses, logon names or names, press **Resolve**, and review what each line found before anything is
added. The formats it accepts, how each line is resolved, the review grid and what stops a commit are
documented once, on
[Users, Computers & Groups](Users-Computers-and-Groups#adding-many-members-by-pasting-a-list).

Four things are specific to the Entra path:

- Entries are resolved against **Entra ID users** — the directory that owns this group's membership. Only
  users are searched, so an Entra group or a device pasted by name is reported as **Not found**.
- **A bare logon name can't settle a line by itself here.** `jdoe` is compared whole against the full user
  principal name and the display name, so it lands in *Close match — confirm* even when the right person is
  the only hit. Paste the full UPN or address if you want lines to settle themselves. (On the Active
  Directory and Exchange paths the same text matches a logon name or an alias exactly, and does settle.)
- The button row is **hidden entirely** on a **synced** group and on a **dynamic** group — their membership
  is mastered on-prem or by a rule, so there is nothing here to add to.
- A **distribution list or mail-enabled security group** shown in the cloud pane does not use this path. Its
  membership belongs to Exchange (see [Exchange Online](Exchange-Online)).

## Licenses and Member Of

*(New in 2.3.0.)* The cloud object pane's tabs are **flat** — each group of properties is a tab of its own,
alongside the tabs that apply to that kind of object, rather than being nested inside a single *Properties*
tab:

| Tab | Shown on |
|---|---|
| **Licenses** | users |
| **Member Of** | users and devices |
| **Members** | **Entra** groups only — a distribution list's membership is Exchange's, and opens in its own editor |
| **Actions** | mailboxes — see [Exchange Online](Exchange-Online) |

It is the same pane in two places: beside the Entra lists in the tree, and on the **Cloud** tab of a synced
on-prem object once you press **Look up in Entra ID**.

*(2.3.10.)* A group's pane beside the Entra lists has a **Rename…** button under its name. It renames a
security group or a Microsoft 365 group (and its Team) through Graph; a distribution list or mail-enabled
security group through Exchange Online; and a synced group in Active Directory, since Microsoft 365 refuses
changes to a synced group. On the **Cloud** tab of an on-prem group the button is not shown: use **Rename…** in
that group's own pane, which then shows the new name.
In this list, a distribution list's or mail-enabled security group's name rows are read-only, because Graph
cannot change those groups. See [Rename](Users-Computers-and-Groups#rename).

A **synced user** in the Entra list has a **Rename…** button too. Its names are mastered in Active
Directory, so the dialog finds the user's AD account by its SID and renames it there; a cloud-only user has no
**Rename…**. See [Renaming users](Users-Computers-and-Groups#renaming-users).

### Licenses

Three columns — **License** (the product name, e.g. *Office 365 E3*), **SKU** (the native part number, e.g.
`ENTERPRISEPACK`) and **Assigned via** (*Direct*, *Group: &lt;name&gt;*, or both).

**Assign license…** lists the tenant's SKUs the user doesn't already hold directly. Two guardrails sit in
front of it:

- **A usage location is required first.** Without one the app says so and stops, because Microsoft won't
  assign a licence to a user who has none. Set it in the properties above and Save.
- **Group-based licensing is preferred over a direct assignment.** When a SKU is already granted by a group,
  the app names the assigning groups and asks whether you really want a direct assignment. Declining skips
  that SKU: it appears in the results window with *"Skipped — use group membership instead"* as its reason,
  and counts toward that window's failed total — so read the reason rather than the tally.

**Remove selected** acts on the rows you have highlighted, and **only a direct assignment can be removed
here.** Select one that is inherited from a group and you're told to change the group instead — group-based
licensing is undone by changing membership, not by removing the licence from the user. Select a mixture and
the confirmation counts the group-inherited ones as being skipped, alongside the licences it will remove.

Removing a licence is checked against the user's mailbox first: if they still have a **regular** mailbox the
confirmation carries a prominent caution, because an unlicensed regular mailbox is deleted after ~30 days
while a **shared** one survives. The check is best-effort and is skipped silently when Exchange can't be
reached — see [Exchange Online](Exchange-Online) for converting the mailbox first.

### Member Of

Four columns — **Group**, **Kind**, **Membership** (*Assigned* / *Dynamic*) and **Origin** (*Cloud-only* /
*Synced*) — with **Add to groups…** and **Remove selected**.

Both write paths route each group to whichever backend owns it, and refuse rather than attempt what can't
work, naming the reason per group in the result:

- **Dynamic** — membership is rule-managed by Entra and can't be changed directly.
- **Synced** — the group is mastered in on-prem Active Directory; manage the membership there.
- **Distribution lists and mail-enabled security groups** go to Exchange Online, which addresses both sides
  by email address. A member with no mail address — and a device, which can never be a member of a
  distribution group — is refused with that reason.

**Remove selected** names those limits in its confirmation before you commit, so a batch that will partly
refuse says so first. **Add to groups…** confirms the list of groups only — a dynamic group it cannot add to
is reported per group in the result afterwards.

## Notes

- **Remove selected** on the pane's **Members**, **Licenses** and **Member Of** tabs acts on the rows you
  have highlighted, one or several. *(Fixed in 2.3.0.)*

## How long it keeps asking

*(2.3.5.)* Creating a user on-prem and then using it in the cloud is a race against replication. Entra
Connect has to sync the object, Entra has to make it visible to Graph, and Exchange Online has to provision
a recipient for it. Until each of those finishes, the service answers "cannot find it", which means *not
yet* rather than *never* — so the app keeps asking.

**Settings ▸ Retries** sets how many attempts each service gets and how long to wait between them.

| | Governs | Default | Range |
|---|---|---|---|
| **Entra ID** | cloud group adds, Temporary Access Pass | 10 attempts, 10 s apart | 5–50 attempts, 5–60 s |
| **Exchange Online** | distribution group adds | 10 attempts, 10 s apart | 5–50 attempts, 5–60 s |

**They are set separately on purpose.** A Graph failure comes back in well under a second, so an attempt
costs little more than the wait itself. An Exchange call that *hangs* rather than answering costs the full
90-second Exchange operation budget **before** the wait even starts — so the same numbers mean about ninety
times as much wall-clock on the Exchange side. One knob for both would be too impatient for Exchange or
needlessly slow for Entra.

The page shows what the numbers cost **as you type them**, because "50 attempts, 60 seconds apart" is not
something anyone can weigh up:

```
Entra ID (cloud groups, Temporary Access Pass)
  Attempts [ 10 ]   waiting [ 10 ] seconds between them
  → Up to 1 min 30 s of waiting per group. A Graph failure returns almost at once, so this is nearly all of it.

Exchange Online (distribution groups)
  Attempts [ 10 ]   waiting [ 10 ] seconds between them
  → Up to 1 min 30 s of waiting per group, or 16 min 30 s if Exchange stops answering.
```

Three things worth knowing:

- **The gap stops at a minute, not five.** At 50 attempts a five-minute gap is over four hours of waiting on
  a single group. A minute keeps the worst case under an hour and still rides out the lag this exists for.
- **An out-of-range number is clamped, not refused.** These live in `settings.json`, which a newer build or
  a text editor may have put anything into; refusing to provision a user over a bad number would be the
  worse failure. Zero means "never set" and clamps *up*, so an old settings file cannot silently switch
  retries off.
- **Changes apply to the next creation.** The settings are re-read per operation — no restart, and no need
  to close the New User window.

This only changes **how long** the app waits. It does not change **what** gets retried: still only the five
wordings that mean "not visible yet" or "the tenant is busy". A permissions failure or a group that genuinely
does not exist still fails on the first attempt. See
[Troubleshooting](Troubleshooting#new-users-and-provisioning) for the list.

### Cancel cloud steps

*(2.3.5.)* **New User** and **Copy user** have a **Cancel cloud steps** button beside the progress pane,
enabled only while cloud work is running. Without it a longer retry would be a trap rather than a setting:
the only way out of a 50-attempt wait would be killing the app.

It interrupts the **wait** as well as the attempts. A cancel that only took effect between attempts would
leave you watching a full gap finish first, which does not read as cancelling.

> **The account is not undone.** Cancelling reports what actually happened — the user exists, and any groups
> added before the stop are still added. Finish the remaining groups from the user's **Cloud** tab
> (**Member Of ▸ Add to groups…**); do not recreate the user.

## Entra Connect delta sync

> *(2.3.2.)* The sync now gives up after **five minutes** and stops the helper process it started. It used
> to wait indefinitely, so an unresponsive Connect server stalled New User, Copy User and Bulk Create until
> the app was killed; Bulk Create's own **Cancel** can reach it now too.
>
> Either way the report says the sync **may already have started on the server** rather than calling it a
> failure. `Start-ADSyncSyncCycle` only asks for a cycle to be queued and returns immediately, so a sync
> can well be running by the time the app stops waiting. **Check Entra Connect before starting another
> one.**

**Tools ▸ Entra Connect Delta Sync…** runs `Start-ADSyncSyncCycle -PolicyType Delta` on your Entra Connect
(Azure AD Connect) server via PowerShell remoting (WinRM). Enter the server (remembered for next time), then
pick how to authenticate: **Use my current logged-in user**, **Specify credentials**, or **Use saved sync
account (…)** — the third appears only when a sync account is stored for *that* server under
**File ▸ Settings ▸ Entra Connect**, so it comes and goes as you change the server name. Output is shown in
the dialog.

> WinRM must be enabled on the Connect server and the account must be allowed to run the ADSync cmdlet.
> From an Entra-only client the "current user" option typically won't authenticate — supply on-prem
> credentials.

## Requirements

- An Entra **app registration** the app signs into (public client / interactive).
- Graph delegated permissions for the cloud reads/writes you use (user, group, and directory management).
  Creating groups and managing their membership uses delegated **`Group.ReadWrite.All`**, which the app
  already requests — there is no scope change and no fresh consent for that. (`Group.Create` is
  application-only and can't be requested as a delegated scope, so it isn't an alternative.)
- For **Exchange Online** actions specifically, additional permissions apply — see
  [Exchange Online](Exchange-Online).
