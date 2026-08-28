# Navigation & Favourites

## The tree

The left pane is the navigation tree. It holds up to four roots, in this order:

| Root | Holds | Shown when |
|---|---|---|
| **Favourites** | Your pinned containers and saved searches | Something is pinned for the connected domain |
| The **domain root** | The OU / container structure, lazy-loaded on expand | Connected to on-prem Active Directory |
| **Entra ID (cloud)** | Users, Groups, Devices | Signed in to Entra ID |
| **Exchange Online** | Mailboxes, Distribution groups | Signed in to Entra ID |

Both cloud roots hang off the same Entra sign-in — Exchange **borrows its access token** from it, so there is
no second sign-in to do. The **Exchange Online** root appears whenever you're signed in even if Exchange isn't
configured, or PowerShell 7 or the `ExchangeOnlineManagement` module is missing: those failures are only
discoverable on first use, and **a missing section is indistinguishable from a bug**. The list pane explains
what to fix instead. See [Exchange Online (ExOL)](Exchange-Online).

## Pinned favourites

*(New in 2.3.0.)* Pin the OUs and saved searches you use most to the **top** of the tree, so reaching them is
one click instead of a drill-down through the OU structure. This closes [issue #7](../../issues/7).

There are exactly **two kinds** of favourite:

| Kind | What you pin | Clicking it does |
|---|---|---|
| **Container** | An OU, a container (e.g. `CN=Users`), or the domain root | Lists its contents — the same load selecting it in the tree performs |
| **Saved search** | A saved advanced search or raw LDAP query | Runs the query and shows the results in the list pane |

Nothing else can be pinned. The **Entra ID (cloud)** and **Exchange Online** sections deliberately can't be:
they are already top-level and one click away, so pinning one would only add a second route to the same place.
**Individual users, groups and computers** can't be either — objects were out of scope for this pass. Neither
the Favourites row nor a pin already in it can be pinned again.

### Pinning a container

Right-click the node in the tree and choose **Pin to Favourites**, which sits beside *Create OU here…*,
*New Group here…* and *Properties*. The entry appears only on an on-prem OU, container or domain node, so
you won't find it on a cloud node, on a *Loading…* placeholder, or on a favourite.

Pinning the same container twice is a **no-op**, not a second row — the status bar says it's already pinned
and nothing changes.

### Pinning a saved search

Open **Edit ▸ Advanced Search…**, pick a saved search in the **Saved search** bar at the top, and click
**Pin**. See [Advanced Search & Bulk Edit](Advanced-Search-and-Bulk-Edit) for the details, including why the
button isn't offered at all until you've connected to a domain.

A search has to be **saved** — named, via *Save current as:* in the same dialog — before it can be pinned,
because the pin stores its name.

### The Favourites row

The **Favourites** row is inserted at the top of the tree, above the domain root and the cloud sections, and
starts expanded. It exists **only while something is pinned**: unpin the last favourite and the row goes,
rather than leaving an empty expander to open and find nothing in. Selecting the row itself navigates
nowhere — it holds pins, it isn't a place.

Because favourites are filed per domain (below), a **cloud-only session** — signed in to Entra ID with no
on-prem connection — has no Favourites row and no Pin button.

### Reordering

**Move up** and **Move down**, on a favourite's own right-click menu, swap it with its neighbour. The order
is yours and is **stored**, not derived from pin time or from the name. A move that can't happen — a row
already at the top, or already at the bottom — changes nothing.

Two details you'll notice in use:

- The row you moved **stays selected**, so a second **Move up** moves the same favourite again rather than
  whatever has taken its place.
- Moving a pin **doesn't re-open it**. Reordering isn't a request to reload the container or re-run the
  search, and doing so on every move would be a directory round trip per keystroke.

New pins are appended at the end. Reordering is the only way to change the order.

### Unpinning

**Unpin**, on the favourite's own right-click menu. Only the shortcut goes — the OU or the saved search it
pointed at is untouched.

### A favourite is a reference, not a copy

A favourite stores **what it points at**, and resolves it at the moment you click it. Nothing about the
target is copied into the pin — no display name, no column set, no copy of the query. Anything copied at pin
time would be a second source of truth that goes quietly stale, and **a favourite that disagrees with the
tree is worse than no favourite**.

| | Container favourite | Saved-search favourite |
|---|---|---|
| **Stored** | The distinguished name | The saved search's **name** |
| **Name shown** | The leftmost RDN of the stored DN, so `OU=Sales,DC=contoso,DC=net` shows as `Sales` | The saved search's name |
| **If you change the target** | An OU whose contents change is simply listed as it now is | **Editing the saved search changes what the favourite does** — the query is read from the store on click, never from the pin |

A favourite **can't be renamed** and there are no custom labels; the name is recomputed from the stored entry
every time the row is drawn, so it can't drift from what's stored. Be precise about what that means for a
container, though: the label comes from the **stored DN**, not from a fresh read of the object — which is why
a renamed OU keeps showing its old name.

### One list per domain

Favourites are kept in **one list per domain**, keyed on the domain FQDN. Connecting to a different domain
shows that domain's own pins; connect back and the first domain's are there again. They were never lost.

The reason is that **a distinguished name only means something in the domain it came from**. One global list
would show entries that fail the moment you click them. The same reason is why nothing can be pinned before
you've connected: with no domain there's nowhere to file the pin and nothing for a DN to be relative to.

A saved search pinned in one domain is pinned **only** there. The search itself lives in the one search
store, which is not split by domain, and is unaffected — pin it again in the other domain if you want it in
both.

The domain key is stored **lower-cased**, and that isn't tidiness. The favourites dictionary is rebuilt by the
JSON reader with a default, case-sensitive comparer, so `CONTOSO.NET` would come back as a different domain
from `contoso.net` and your favourites would appear to vanish after a restart. Normalising the key on the way
in is the only thing that survives the round trip.

Pins are de-duplicated **without regard to case or surrounding whitespace**, because AD treats a DN that way
and pinning one target twice over a casing difference would put two rows in the list for one thing. A
container and a saved search that happen to share a string stay distinct.

### When the target is gone

An OU gets renamed, moved or deleted; a saved search gets deleted. The pin then points at nothing, and it is
**shown as unavailable and left in place** — greyed, with a ⚠ glyph and the tooltip *"This is pinned to
something that could not be found — it may have been renamed, moved or deleted. Unpin it from its right-click
menu."* The status bar names the failure and tells you the same thing. You remove it.

**It is not removed for you, and that's deliberate.** Dropping your pin because one lookup failed is the
worse of the two errors: a domain controller being briefly unreachable is not evidence that an OU no longer
exists, and a silently shorter list is not something anyone notices in time to object.

Two consequences worth knowing:

- **The check runs when you click a favourite, not when the tree is drawn.** A pin to a deleted OU looks
  perfectly normal until you use it, and then greys out. Click it again once the target is back and the
  greyed state clears.
- **A rename doesn't follow.** Renaming an OU changes its DN, so a renamed OU reads as unavailable rather
  than quietly following the rename. Following it would mean resolving by GUID, which is a bigger change than
  this feature took on. Unpin it and pin it again in its new place.

The existence check is there because the list pane swallows its own load errors. Without it, a pin to a
deleted OU would simply show an empty list — which reads as *"that OU is empty now"*, not *"that OU is gone"*.

### Row glyphs

| Glyph | Row |
|---|---|
| ★ | The **Favourites** row itself |
| ⚠ | A pin whose target couldn't be found — shown **instead of** either glyph below |
| 🔎 | A pinned saved search |
| 📌 | A pinned container |

The ordinary tree glyphs are unchanged: 🌐 domain, 📁 OU, 🗂 container, ☁ / 👤 / 👥 / 💻 Entra ID,
✉ / 📬 / 📢 Exchange Online.

### Where the pins are stored

Pins live in `%APPDATA%\UnifiedDirectoryManager\settings.json`, under `favorites`, keyed by the lower-cased
domain FQDN — the same per-user file that already holds your window layout and column choices. They are
written **immediately on every change** (pin, unpin, reorder), because a pin lost to a crash is one you have
to notice was lost. Unpinning a domain's last favourite removes that domain's section rather than leaving an
empty one behind.

The saved searches themselves are **not** stored there. They stay in the search store
(`%APPDATA%\UnifiedDirectoryManager\Searches`) — the pin holds only the name, which is exactly why editing a
saved search changes what its favourite does.
