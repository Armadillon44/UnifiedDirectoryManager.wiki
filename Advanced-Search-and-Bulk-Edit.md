# Advanced Search & Bulk Edit

## Advanced search

Build conditions by **friendly attribute name + operator** (equals / contains / starts-with / present / …),
combine them with **ALL / ANY**, and choose a search scope — or drop to a **raw LDAP filter** when you need
full control. Results land in the center list pane.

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
