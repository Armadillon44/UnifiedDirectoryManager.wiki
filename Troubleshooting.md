# Troubleshooting

## Connecting

**Can't connect / tree won't populate (Entra-joined-only client).**
Enter a DC **hostname or IP** in **Primary DC** — DNS-SRV *Discover* only works if your client can reach the
domain's DNS. Confirm network line-of-sight to a domain controller (LDAP 389 / LDAPS 636).

**LDAPS certificate errors.**
The DC's certificate must be trusted and match the host/IP you connect to. On a trusted network you can
tick **"Ignore cert errors (insecure)"** in the connection dialog — this disables MITM protection, so use
it sparingly.

**Password reset / user-create leaves the account disabled.**
Setting a password tries ADSI `SetPassword` first and, when that fails — usually because the DC has no LDAPS
listener — falls back to writing `unicodePwd` over the connection already in hand. That fallback is why a
missing LDAPS listener **on its own isn't fatal**: AD accepts a `unicodePwd` write on any *encrypted* channel,
and the non-LDAPS bind here is already signed and sealed. So an account that ends up disabled means **both**
attempts failed — an unencrypted channel, a password the domain's policy rejects, or no right to set one. The
user is still created, left disabled, and the result says so; the log carries both failures and the line
`Created user … (enabled=False, passwordSet=False)`.

## Exchange Online — connecting and waiting

**"Module could not be correctly formed. Please run Connect-ExchangeOnline again."**
Almost always a **permission/token** issue, not a code issue:
- The Entra app registration needs the **delegated `Exchange.Manage`** permission with **admin consent** —
  `Exchange.ManageV2` is **not** sufficient.
- After granting it, **sign out and back in** to Entra in the app so the token is reissued with the new scope.

**"Couldn't start PowerShell 7 (pwsh)" / module not found.**
Install **PowerShell 7** and the **`ExchangeOnlineManagement`** module on the machine
(`Install-Module ExchangeOnlineManagement`). The app looks for `%ProgramFiles%\PowerShell\7\pwsh.exe` first
and falls back to whatever `pwsh.exe` is on `PATH`. See [Exchange Online](Exchange-Online).

**"The Exchange Online operation timed out."**
Single-object operations get **90 seconds** and list operations **180**; the host gets 60 seconds to start
and 150 to connect. An Exchange cmdlet **can't be interrupted mid-run**, so a timeout doesn't fail politely —
it **kills the hosted `pwsh` process**, because abandoning the process is the only way to stop waiting on it.
That process holds the one Exchange session the whole app shares, so a timeout pulls that session out from
under everything using it — the **ExOL tab**, the **licence-removal mailbox guardrail**, and any **scenario in
flight**. The next Exchange operation restarts the process and reconnects, which is why the action after a
timeout is slow but works. The guardrail deserves a second look here: it is **best-effort and skipped
silently** when Exchange can't be reached, so a licence removal confirmed in that window carries no *"this
mailbox will be DELETED after ~30 days"* caution — the confirm dialog simply doesn't mention the mailbox. The
log records that the check was skipped and why.

**A timeout is not proof the change didn't happen.** It says the app stopped waiting for an answer, not that
Exchange stopped working — a write that had already reached the service may well have applied. Re-read the
object before you retry a write that timed out.

What to do about it: **ask for less**. Narrow a list search rather than sweeping the tenant, and use
**Export all** (5,000) rather than trying to make the list itself return everything. A pasted member list is
already resolved 20 entries at a time for exactly this reason — a whole paste in one call would run at the
90-second budget.

**A session that has simply expired is retried for you.** The app recognises an expired/reconnect error,
restarts the host, reconnects and re-sends the operation **once**. You see a pause, not a failure.

**First ExOL action of a session is slow.**
The first mailbox look-up establishes the Exchange Online session (a few seconds); it's reused after that.
The same delay reappears after a timeout, because the session it was reusing is gone.

## Exchange Online — lists

**A list says "capped at 200".**
The status line reads *"{n} object(s) — capped at 200; narrow the search to see the rest"*, and there is no
**Load more** button on an Exchange list. That isn't an oversight: **Exchange PowerShell has no continuation
token**, so there is nothing to continue *from* — the choice is a capped list that says so, or an unbounded
sweep that times out and takes the shared session with it. The Entra ID lists page properly and do offer
*Load more*; the Exchange ones can't.

The search box on both Exchange lists is **server-side**, so narrowing it genuinely fetches different rows
rather than filtering the 200 you already have. The drop-down filters beside it are client-side and act only
on what's loaded.

**"Export all" says "capped at 5000".**
*Export all* runs under its own, much higher cap and appends *"— capped at 5000; narrow the search for a
complete export"* when it hits it, rather than letting "Exported all" imply completeness. Export files from
the Exchange lists are prefixed `exchange-`.

## Exchange Online — editing

**Every setting on a distribution group is read-only, and the reason says "synchronized from on-premises".**
Exchange Online **rejects every write against a synced object**, and in a hybrid org that is the *default*
case, not an edge case. You'll meet it in four places, all saying the same thing: the properties rows are
read-only with that reason, the membership window replaces its buttons with *"This group is synchronized from
on-premises Active Directory. Its membership is mastered there and can't be changed in Exchange Online — edit
it in Active Directory instead."*, the write itself refuses by name if it is ever reached, and Exchange's own
refusal is translated the same way if the sync state changes underneath you.

Make the change in **Active Directory**, then run a delta sync. To see at a glance which groups you *can*
edit here, use the distribution-group filter **Cloud-only (editable here)** or turn on the **Directory sync**
column.

**An Exchange write fails on permissions.**
The app **keeps Exchange's own message** and appends *"— the signed-in admin is probably missing the Exchange
management role this particular action needs (they differ per operation; see the README)."* They really do
differ, and **Recipient Management alone is not enough for the writes 2.3.0 added**:

- **Reading** mailboxes and distribution groups — **Recipient Management** (or Exchange Administrator).
- **Changing a distribution group**, its membership or its settings — additionally **Organization
  Management**, or the **Security Group Creation and Membership** role.
- **Creating** a distribution list or mail-enabled security group — the **Distribution Groups** management
  role.

See [Exchange Online](Exchange-Online) for what those writes do and why. Note the deliberate non-behaviour
here: a bare *"insufficient"* in an error is **not** treated as a permissions problem, because tenant
**policy** rejections (group-creation policy, naming policy) contain that word too, and rewriting one of
those as a role problem sends you to the wrong place. A policy rejection is passed through word for word.
Remember that Global and User Administrators are **exempt from the naming policy**, so a create can test
clean for you and fail for everyone else.

**"Why can't I change this setting?" — use the "?" beside the label.**
*(New in 2.3.0.)* Every property row in the Entra / Exchange detail pane that has an explanation carries a
small grey **?** circle next to its label. Hover it, or click it if you'd rather. It tells you what the
setting is and, underneath, the reason it can't be changed when it can't — synced from on-premises,
system-managed, changed through the mailbox's own actions, changed in the Exchange admin center, on-premises
only, or a one-way switch Exchange can turn on but not off. A row with **no ?** simply has no explanation
written for it; an absent explanation is better than a guessed one. The **?** is in the cloud pane only — the
on-premises AD edit pane doesn't have it.

**An owner I didn't touch is still listed after I edited the Owners row.**
That is intended. The six recipient lists — Owners, Send on behalf, Accept only from, Reject from,
Moderators, Bypass moderation — are saved as a **difference** (what you added, what you removed), never as a
whole-list replacement, so **an entry the app can't name is neither added nor removed**. The usual such entry
is a **role group** like *Organization Management*: Exchange will report it as an owner but never accept it
back, because `ManagedBy` requires a mailbox, mail user or mail-enabled security group. Replacing the list
would therefore be the same as deleting that owner. It stays put, and it stays visible in the row, because a
pane that hid it would be lying about who owns the group.

One refusal you may still meet: a list with **more entries than can be resolved in one read** can't be edited
here, because the picker would show you only part of it. Change those in the Exchange admin center.

**"Load size and usage" fails, or reports statistics for a different mailbox.**
That button reads the **mailbox store** rather than the directory, and `Get-EXOMailboxStatistics` returns
none of the usual identity fields — only a display name, a MailboxGuid, counts and sizes. There is nothing in
the answer to match against a UPN or an address, so the app addresses the read by **ExchangeGuid**, captured
when the properties loaded, and checks the MailboxGuid that comes back against it. A mismatch is refused
outright — *"Could not read size and usage: Exchange returned statistics for a different mailbox than …"* —
because figures from the wrong mailbox are worse than no figures at all.

**Where there is no Exchange GUID in hand, the read still runs — addressed by identity — and nothing checks
the answer.** The pane doesn't flag that, so treat the **Exchange GUID** row in the Identity section as the
tell: if it is empty, it's the properties read that needs fixing, not the button.

The read stays behind a button, on one mailbox at a time, and is never fanned out across a list: it takes one
mailbox per call, and piping a list into it is the documented way to exhaust the Exchange throttling budget
and earn a *Micro Delay Applied*.

**After a mailbox action the pane jumps to another tab and my size figures are gone.**
Both are expected. Any mailbox action that commits — convert, set or clear forwarding, or a delegate change —
makes the pane **re-read the mailbox** and copy the new values back into the list row, so the properties
sections and the list's **Mailbox type** column can't go on asserting the state you just changed. Rebuilding
those sections costs two things: the tab strip lands back on the first properties tab (one click back to
**Actions**), and any **size and usage** figures are cleared, so press **Load size and usage** again if you
still need them.

**Delegates show "none configured" but the portal shows some.**
Fixed in 2.0.0 — EXO v3 returns some properties as strings (`"True"`/`"False"`) and the app now compares
them correctly. If you still see this, confirm you're on 2.0.0 or later.

**A distribution-list / mail-enabled-security-group removal failed.**
The scenario step is now reported **failed** (the run still continues to later steps), and the log shows the
specific Exchange error per group. Common causes: the group is **on-prem-synced** (manage it on the AD side,
not in the cloud), EXO isn't connected/consented, or the identity couldn't be resolved. The log still records
which groups **were** removed, with the SMTP needed to re-add them.

## Settings and favourites

**"The saved settings file could not be read, so this session is starting from defaults."**
*(2.3.2.)* Shown at startup when `settings.json` could not be parsed. The unreadable file is **kept** as
`settings.bad-1.json` in `%APPDATA%\UnifiedDirectoryManager\` rather than overwritten, so pinned
favourites and saved connection details can usually be read out of it by hand. Numbered, so a second bad
start cannot destroy the evidence from the first.

Before 2.3.2 this happened without a word: the app started from defaults, which looks exactly like a first
run, and the next save replaced the damaged file. Settings are now written to a temporary file and renamed
into place, so a crash or a full disk cannot leave one half-written.

## Group membership

**Adding somebody who is already a member, or removing somebody who is not one.**
*(2.3.2.)* Both succeed quietly. The change is handed to the domain controller rather than worked out
first, and the directory saying "already there" or "not there" is treated as the job being done. Re-running
a scenario that partly applied is therefore safe.

If part of a batch genuinely fails — a permissions problem, say — the others still apply, and the message
names how many succeeded alongside what did not.

> **A note for anyone comparing against an older build.** Before 2.3.2, a removal whose distinguished name
> differed only in **casing** from what AD stores would silently do nothing and report success. If you have
> lists or scenarios built from CSVs, Entra's `onPremisesDistinguishedName`, or old exports, memberships
> you believe were removed may still be in place. Worth spot-checking.

## Favourites

**`0000208F: NameErr: DSID-…, problem 2006 (BAD_NAME) … best match of: 'fav:root'` in the status bar, and
pinned favourites disappear when the row is collapsed and re-expanded.**
A 2.3.0 bug, fixed in **2.3.1** ([issue #8](../../issues/8)). Favourites only arrived in 2.3.0, so no earlier
version is affected. The Favourites row carries a synthetic internal name (`fav:root`), and the tree asked a
domain controller to enumerate it as though it were a container. The row's children were cleared before that
call failed, so the pins went with them and stayed gone until something rebuilt the row — pinning, unpinning
or reordering a favourite, or restarting the app.

Nothing was damaged: the pins live in `%APPDATA%\UnifiedDirectoryManager\settings.json` and the objects they
point at were never touched. Upgrade to 2.3.1; in the meantime, pin or unpin anything to redraw the row.
**Reconnecting is not the workaround** — it rebuilds the tree from scratch and the Favourites row is not put
back until the app restarts.

**A folder in the tree went empty after a refresh.**
Also fixed in 2.3.1. A failed child load used to clear the folder first, so a transient domain-controller
error read as "this OU is empty now". Children are now swapped in only when the load succeeds, and a folder
whose first load fails keeps showing **Loading…** rather than claiming to be empty.

## Cloud (Entra) groups

**"Remove selected" says *"Select one or more … to remove"*.**
On the cloud object pane's **Members**, **Licenses** and **Member Of** tabs, that message means the list's
selection really was empty when the button was pressed — highlight the rows you want gone first. Each of the
three buttons acts on the list beside it, and each removal is confirmed before anything is written.

**A group won't come off the Member Of tab.**
(This is about removing a *membership*. There is no delete-a-cloud-group command anywhere in the app —
create one, edit it, manage its members, yes; delete it, no. Delete it in the Entra admin centre.)
- **Dynamic** membership is rule-managed — edit the rule, not the membership.
- **Synced** groups are on-prem-mastered — manage them in AD.
- **Distribution lists / mail-enabled security groups** can't be changed through Graph at all — Graph answers
  a membership write on one with a 403. From 2.3.0 the app **routes each group to the backend that owns it**,
  so these go to Exchange Online (which needs the ExOL prerequisites). Two cases are refused with an
  explanation rather than attempted: a group with **no mail address**, because Exchange addresses a member by
  address, and a **device** as the prospective member.

**Copying groups to a user failed because the source belonged to a distribution list.**
Fixed in 2.3.0. **Copy groups to user** sent every cloud group through Graph, so copying anyone who was in
**any** distribution list failed on that one group. Each group now goes to its owning backend, and the target
is resolved to an SMTP address alongside its Entra object id, because Exchange addresses a member by address
rather than by directory object id. Exchange-managed groups are labelled **Exchange** rather than **Cloud**
in the list so you can see which is which.

## New users and provisioning

**A new user was created but the group adds or the Temporary Access Pass failed.**
*(New in 2.3.0.)* The three post-sync cloud steps — **Entra group adds**, **Exchange distribution group
adds**, and **issuing a Temporary Access Pass** — now retry when the failure means *"the directory hasn't
caught up yet"*. Each wait writes a line into the progress log:
`… <group>: the directory hasn't caught up yet — retrying in 10s (1 of 10)`. The retry is per item, so one
group exhausting its attempts doesn't stop the rest. It applies to **New User**, **Copy user** and **Bulk
create**, because all three share the same provisioning steps.

*(2.3.5.)* The default is **10 attempts, 10 seconds apart** — up from four attempts eight seconds apart,
which was not enough for Exchange on a slow tenant. Both numbers are now set per service under
**Settings ▸ Retries**; see [Entra ID (Cloud)](Entra-ID-Cloud#how-long-it-keeps-asking).

*(2.3.5.)* **New User** and **Copy user** have a **Cancel cloud steps** button that works while the app is
waiting, not only between attempts. Cancelling does **not** undo the account: the user exists and any groups
already added stay added, so finish the rest from the user's **Cloud** tab rather than recreating anyone.

**Exactly five failures are retried**, matched on the wording Microsoft returns:

| The error contains | What it means |
|---|---|
| `queried reference-property objects are not present` | Graph: the user exists but isn't yet valid as a membership reference |
| `Couldn't find object` | Exchange: no recipient provisioned for the user yet |
| `couldn't be found` | Exchange: same family of "not visible yet" |
| `concurrent requests` | the tenant is refusing concurrent writes |
| `Please wait briefly and retry` | the tenant is refusing concurrent writes |

**Nothing else is retried, and that is deliberate** — a broad retry turns a real, permanent failure into a
long wait ending in the same error. A **permissions or RBAC failure**, a missing consent, a bad identity, a
licensing failure or a policy rejection fails on the **first attempt** and is reported immediately. So if a
step failed *instantly*, treat it as real: re-running it without fixing the account's roles will fail
identically. Note that a bare HTTP 429 or "too many requests" is **not** one of the five wordings, so the
catch-up retry doesn't cover it: the match is on the message text, and neither phrase appears in the list.

Two things this doesn't cover: **licence assignment**, which runs from the cloud detail pane rather than
through provisioning, and the separate **"wait for the user to appear in Entra ID"** poll that runs before
these steps.

If a step still fails after the retries, the error you're looking at is the real one. **The user account
already exists — don't recreate it.** Run a delta sync, then add the remaining groups or issue the TAP from
the user's **Cloud** tab.

**Copying an error out of a progress log.**
*(New in 2.3.0.)* Every line of a progress log — **New User**, **Bulk create**, **Copy user**, **Copy
groups** and the scenario runner — can be selected with the mouse and copied with right-click ▸ **Copy**. The
scenario progress window also has a **Copy log** button that puts every line on the clipboard at once. Attach
that text to the ticket instead of a screenshot.

## Renaming users and groups

*(2.3.10.)* Rename has been tested successfully on a live domain. The problems below come from Microsoft's
documentation, not from having been hit, so read them as what to check first.

**Microsoft 365 still shows the old name or address.** A synced user or group is renamed in AD, and Microsoft
365 takes the change at the next Entra Connect sync, every 30 minutes by default. Press **Sync now** in the
rename dialog when an Entra Connect server is set up (Settings ▸ Entra Connect). Entra Connect reads from a
domain controller of its own choosing, so a sync started straight after the rename can miss it until
replication catches up; run it again a few minutes later.

**Everything changed except the user's sign-in name (UPN) in Microsoft 365.** For a licensed user, Entra
Connect only syncs a UPN change when the tenant setting **SynchronizeUpnForManagedUsers** is on. The dialog
warns about this when it changes a synced user's UPN. Ask whoever manages Entra Connect to check it.

**The user got an `…onmicrosoft.com` sign-in name, or a number was added to it.** Either the UPN's domain is
not verified in the tenant (for a synced user the dialog refuses an unverified domain, when it can read the
tenant's domains), or
a cloud-only object already held that UPN or address and sync set the value aside (*duplicate attribute
resiliency*). The dialog checks Microsoft 365 and Exchange Online for clashes first, but only when someone is
signed in to Entra ID, and mail contacts only when Exchange Online is connected. The conflict shows on the
cloud user's `onPremisesProvisioningErrors`.

**The Cloud or Exchange tab can't find a user just renamed.** It finds the user's cloud account by SID first,
so it should. If it still can't, the user may not be synced at all; **Look up in Entra ID** says so.

**"The other names were changed, but the … name in Active Directory was not."** The names, logon names and
address went in as one write and succeeded; renaming the object in the tree was refused (most often a missing
right to rename, or a name taken in the OU since the check). Fix the cause and press **Rename** again: only
the remaining step runs.

**A rename is refused with an access error.** Renaming needs the right to rename the object in its OU as well
as write access to the attributes being changed; see [Security](Security#renaming).

## Building

**`wpftmp` `CS2001` / `CS1504` errors.**
Run `dotnet build-server shutdown`, then rebuild with `-nodeReuse:false`. Cleaning `obj/` + `bin/` also helps.

**Rebuilt but the app still runs old behavior.**
The running app **locks its DLL/exe**, so a build can't overwrite the deployed binary. **Close the app**,
rebuild, and confirm the deployed file's timestamp is fresh before testing.

**A test suite fails with "The calling thread must be STA".**
The suites that render WPF have to run on an STA thread. See
[Building & Releasing](Building-and-Releasing) for the exact commands.

## Logs

The rolling daily log is under `%APPDATA%\UnifiedDirectoryManager\Logs\` (open via **Help ▸ View Log File…**
or **Help ▸ Open Logs Folder**). It captures connection attempts/outcomes, every write, warnings, and
unhandled errors — the first place to look when something misbehaves. Passwords and TAPs are never logged.

Exchange operations add their own trail: a partially resolved field (owner or recipient names the lookup
budget ran out on) writes its counts and any lookup errors to the log, **so a partial answer leaves a trace
instead of looking like fact**.
