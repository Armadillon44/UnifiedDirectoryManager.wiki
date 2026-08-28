# Advanced Search & Bulk Edit

## Advanced search

Build conditions by **friendly attribute name + operator** (equals / contains / starts-with / present / …),
combine them with **ALL / ANY**, choose a search scope, and optionally pick the OUs to search under — or drop
to a **raw LDAP filter** when you need full control. A live **Effective filter** box shows the LDAP that will
run. Results land in the center list pane.

## Saved searches & LDAP queries

*(New in 2.1.0.)* The **Saved search** bar at the top of the Advanced Search window saves the whole query —
object type, conditions, match mode, scope, base OUs, **and any raw LDAP filter** — so common lookups are one
click away:

- **Save current as:** type a name and click **Save** (re-using a name overwrites, with a confirmation).
- **Load** repopulates the builder from a saved search — review it, then click **Search** to run it (loading
  never runs the query on its own).
- **Delete** removes a saved search.
- **Pin** *(New in 2.3.0.)* pins the selected saved search to the **Favourites** at the top of the tree, so
  it's one click away. Its label flips to **Unpin** once that search is pinned — one button, saying which way
  it goes.
- **Export… / Import…** share one as a `.json` file. Importing over an existing name asks first.

Saved searches are JSON files under `%APPDATA%\UnifiedDirectoryManager\Searches`, so they persist across
restarts. That folder is **not configurable** — unlike the operation-log folder, there is no Settings option
to point it at a share, so *Export…* / *Import…* is how a search moves between people. The first run seeds a few examples — including raw-LDAP ones like **Disabled users** and **Users
with password set to never expire** — to show the feature.

### Pinning a saved search

The **Pin** button sits beside *Load* and *Delete*, and it behaves in two ways worth knowing before you go
looking for it:

- It's **disabled until you select a saved search** in the drop-down. There's nothing to pin until then, and
  an enabled button that does nothing when it's pressed reads as broken.
- It **isn't shown at all until you've connected to a domain**. Favourites are filed **per domain**, because
  a distinguished name only means something in the domain it came from — so before a connection there is
  nowhere to file the pin. A cloud-only session (signed in to Entra ID, no on-prem connection) has no Pin
  button for the same reason.

A pinned search stores only its **name**. The query is read back out of the search store at the moment you
click the favourite, so **editing a saved search changes what its favourite does** — which is what you'd
expect having just edited it. Delete the saved search and the favourite is marked unavailable rather than
quietly running nothing. See [Navigation & Favourites](Navigation-and-Favourites).

## Bulk Edit

Multi-select rows in the list (from a normal browse or from search results) and run **Bulk Edit** to apply
one change set across every selected object:

- **Set / clear attributes** (by friendly name),
- **Enable / disable** accounts,
- **Add / remove group** membership.

Bulk operations report **per-object success/failure** and **never abort the batch** on a single failure —
you get a result summary listing which objects succeeded and which didn't, and why.

## Add Selected to Groups

For the common "add these people to these groups" task, **Edit ▸ Add Selected to Groups…** (or the toolbar
button) lets you pick multiple groups and add every selected object to all of them in one confirmed batch,
with a per-object result report.

## Tip: search → act

The intended flow is **Advanced Search → select results → Bulk Edit / Add to Groups**. For repeatable,
ordered, multi-step operations across many objects (e.g. onboarding or termination), use
[Scenarios](Scenarios) instead.
