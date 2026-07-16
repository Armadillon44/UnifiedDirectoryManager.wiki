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
- **Delete** removes a saved search; **Export… / Import…** share one as a `.json` file (or point the folder
  at a share for the whole team).

Saved searches are JSON files under `%APPDATA%\UnifiedDirectoryManager\Searches`, so they persist across
restarts. The first run seeds a few examples — including raw-LDAP ones like **Disabled users** and **Users
with password set to never expire** — to show the feature.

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
