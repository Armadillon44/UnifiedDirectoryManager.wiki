# Deleted Objects (AD Recycle Bin)

*(New in 2.3.4.)* **Tools ▸ Deleted Objects…** shows what has been deleted from the domain and is still
recoverable: what it was called, what type it was, which container it was deleted from, and when.

It is **read-only**. Nothing here can be restored from the app yet — use Active Directory Administrative
Center, or `Restore-ADObject`, for that.

## The window

| Column | What it is |
|---|---|
| **Name** | The name the object had *before* it was deleted. |
| **Type** | User, Group, Computer, and so on. |
| **Logon name** | `sAMAccountName`, where the object had one. |
| **Was in** | The container it was deleted from, shortened to a path like `Sales/Users`. |
| **Deleted** | When, as far as AD recorded it. |
| **State** | Deleted (recoverable) or Recycled (not). |

**Filter** matches the name, the logon name, or where the object used to live. Newest deletions are
listed first, because that is almost always what you opened the window for.

**Include recycled** also lists objects past the recoverable window — see below. It is off by default.

## The line above the list

Four different situations all produce an empty list, and they mean entirely different things. The window
tells you which one you are in rather than leaving you to guess:

- **"The AD Recycle Bin is enabled…"** — normal. It also tells you how long deletions stay recoverable.
- **"The AD Recycle Bin is NOT enabled…"** — you are looking at **tombstones**. See below.
- **"You do not have permission to read Deleted Objects"** — see below. This is the most common one.
- **"The domain controller would not honour the Show Deleted Objects control"** — the DC refused the
  request. The app asks in a way the DC must either honour or reject, so that it can never quietly
  answer "nothing has been deleted" when the truth is "I did not look".

An empty list under the first message genuinely means nothing has been deleted in that window.

## You will probably need Domain Admin

Reading the `CN=Deleted Objects` container is a **Domain Admin** right by default. It is not granted to
account operators or to delegated OU admins, and it is not implied by being able to delete things.

If your account has not been granted it, the window says so instead of showing an empty list — which
would read as "nothing has been deleted" and be wrong.

The right can be delegated without making someone a Domain Admin, with `dsacls` on the Deleted Objects
container. That is a change to the directory, not something the app does; ask whoever owns AD.

## Deleted, recycled, and tombstones

Three different things, often all called "deleted":

- **Deleted** — the Recycle Bin is on and the object is inside the deleted-object lifetime. Most of its
  attributes, including group memberships, are still attached. This is what can be fully restored.
- **Recycled** — the lifetime has passed. AD has stripped nearly every attribute. The object is still
  listed, but the Recycle Bin cannot bring it back in any useful state. Hidden unless you tick
  **Include recycled**, because a list that mixes them in invites trying.
- **Tombstone** — what you get when the Recycle Bin was never enabled at all. Same stripping, same
  limitation: you can see that something was deleted and roughly what it was, and not much else.

The lifetime is whatever `msDS-deletedObjectLifetime` says, falling back to `tombstoneLifetime`, falling
back to **180 days**. The window states the figure it actually found.

## Names look right here, and AD does not store them that way

A deleted object's `cn` is rewritten by AD to `Jane Doe\0ADEL:<guid>`, so that two objects deleted from
different places cannot collide inside one flat container. The window shows the name the object actually
had, from `msDS-LastKnownRDN`, and falls back to stripping the suffix when that attribute is missing —
which is the case for tombstones created before the Recycle Bin was enabled.

The same applies to **Was in**: if the parent OU was itself deleted, its name carries the same
uniquifier, and it is cleaned up the same way.

## Is the Recycle Bin on?

The window tells you, but if you want to check independently it is a forest-wide optional feature:

```powershell
Get-ADOptionalFeature -Filter 'Name -like "Recycle Bin Feature"' |
    Select-Object Name, EnabledScopes
```

An empty `EnabledScopes` means it is not enabled. **Enabling it is irreversible**, affects the whole
forest, and is not something this app does.

---

See also: [Users, Computers & Groups](Users-Computers-and-Groups) for deleting objects in the first
place, and [Security](Security) for what rights the app needs generally.
