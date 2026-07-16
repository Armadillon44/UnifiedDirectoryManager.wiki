# Exchange Online (ExOL)

**New in 2.0.0.** For pure-cloud tenants, Unified Directory Manager can perform the mailbox operations
Microsoft Graph **can't** do — mailbox type conversion, forwarding, delegation, and distribution-group
member removal — both as interactive actions (the **ExOL** tab on a user) and as [Scenario](Scenarios) steps.

## What it can do

On the **ExOL** tab of a synced/cloud user:

- **Convert** the mailbox **Regular ↔ Shared** — so a departing user's mailbox survives unlicensing
  (an unlicensed *shared* mailbox is retained, capped at 50 GB; an unlicensed *regular* mailbox is deleted
  after ~30 days).
- **Forwarding** — set or clear **internal** forwarding to another recipient, with an optional
  "also deliver to the mailbox" copy. (External SMTP forwarding is intentionally out of scope.)
- **Delegation** — grant / change / remove **Full Access**, **Send As**, and **Send on Behalf** for other
  recipients, with auto-mapping for Full Access and a recipient picker (search by name or address).

As **scenario steps** (see [Scenarios](Scenarios)):

- Convert to Shared / Regular; set / clear forwarding.
- **Delegate the mailbox to the user's manager** (Full Access, auto-mapped; skipped if there's no manager).
- **License-removal guardrail** — warns before removing a license from a mailbox that's still *regular*.
- **Remove members from cloud distribution lists / mail-enabled security groups** — memberships Graph can't
  modify — via `Remove-DistributionGroupMember`.

At **user creation** *(new in 2.1.0)*: the unified group picker in templates / New User / Copy User / Bulk
Create can add a new user to **Exchange distribution lists / mail-enabled security groups** via
`Add-DistributionGroupMember`, applied post-sync alongside cloud groups. See
[Templates & Bulk Create](Templates-and-Bulk-Create). (A brand-new user's Exchange recipient can lag the Entra
sync, so this occasionally needs the **Retry cloud** step.)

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
4. The signing-in admin holds an Exchange **RBAC role** — **Recipient Management** (or Exchange Administrator).

If `pwsh` or the module is missing, the ExOL tab shows a clear message on first use. The first mailbox
look-up per session takes a few seconds while the Exchange Online session is established; it's reused after that.

## Notes & behavior

- **Boolean-ish EXO properties** are returned as strings (`"True"`/`"False"`) by EXO v3 — the app compares
  them correctly, so delegate/forwarding state displays accurately.
- **Distribution / mail-enabled security group removal:** the member identity used is the user's UPN (or a
  group member's SMTP); the group is addressed by its primary SMTP. `-BypassSecurityGroupManagerCheck` lets
  an Exchange admin who isn't the group's owner make the change; removal is **idempotent** (a member already
  gone is treated as success). Groups that are **on-prem-synced** aren't touched here (manage those on the
  AD side).
- **Failure reporting:** if a removal fails, the scenario step is reported **failed** (not a false success),
  but the run **still continues** to later steps. The operation log records which groups **were** removed
  along with the identity needed to re-add them.

## Common errors

See [Troubleshooting](Troubleshooting) — including *"Module could not be correctly formed"* (almost always
the `Exchange.Manage` permission / re-sign-in) and the pwsh/module-missing message.
