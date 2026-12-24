# Scenarios

A **scenario** is a saved, ordered list of steps that runs against one or many target objects. It's the
tool for repeatable multi-step operations — most notably **onboarding** and **termination** — where order
matters and you want a consistent, logged result every time.

## How a run works

- Each **target** runs **every step in order**.
- Each step is **isolated**: if a step fails, that failure is recorded and the run **continues** with the
  remaining steps for that target (AD has no transactions, so earlier steps stay committed). The target is
  reported failed if one or more of its steps failed.
- A **Cancel** button stops a run cleanly, returning the partial results completed so far.
- A per-object result summary reports success/failure counts.

## Available step types

**On-prem (AD):**
- Enable / Disable / Unlock account
- Remove from **all** groups, or add/remove specific groups. Each group is stored with its **GUID** as well
  as its DN *(2.3.10)*, and a run finds it by the GUID, so a group renamed or moved (here or in ADUC) is still
  the one acted on, and a deleted group fails the step by name instead of being swapped for whatever now has
  its old name.
- Set / clear an attribute, set description
- Move to an OU

**Cloud (Entra ID):**
- Enable / disable the Entra account, revoke sign-in sessions
- Add / remove specific cloud groups
- Remove from **all** removable cloud groups — distribution lists / mail-enabled security groups are
  removed via [Exchange Online](Exchange-Online); Microsoft 365 / pure security groups via Graph;
  dynamic and on-prem-synced groups are skipped.

**Exchange Online:**
- Convert mailbox to Shared / Regular
- Set / clear internal forwarding
- **Delegate the mailbox to the user's manager** (Full Access, auto-mapped)

## Example: Terminate User

A typical ordered flow:

1. **Disable** the AD account
2. **Convert mailbox to Shared** (so it survives unlicensing)
3. **Set forwarding** (or **delegate to manager**)
4. **Remove from all groups** (on-prem and cloud, incl. distribution lists via ExOL)
5. **Move to a Disabled Users OU**
6. **Remove the Microsoft 365 license** — guarded: you're warned first if the mailbox isn't yet Shared

Because steps are isolated, a hiccup in one (e.g. a group that can't be removed) doesn't abort the rest —
it's recorded and the flow proceeds.

## Operation log

Add a **Save operation log** step and the run writes a detailed, human-readable log: each target, each
step's concrete result, and — for group removals — the **names and identifiers** of the groups removed, so
the record is **re-addable** later (to restore access, or to copy a set of memberships to another user).
Removed distribution/mail-enabled groups record the SMTP identity a re-add needs.

*(2.3.11.)* An ordinary save can leave the same kind of record, with previous values as well: see
[A log of the changes](Users-Computers-and-Groups#a-log-of-the-changes).

## Editing scenarios

Build and edit scenarios in the scenario editor: pick step types, configure each (target OU, attribute,
forwarding target via a recipient picker, cloud/on-prem groups), and reorder. Scenarios are saved so you
can rerun them consistently.

*(2.3.10.)* Saved scenarios keep up with renames made in this app: a forwarding target follows a user's or
distribution list's new primary address, and the group names shown for cloud groups follow theirs. Older
scenarios get their group GUIDs the next time the app connects to Active Directory.
