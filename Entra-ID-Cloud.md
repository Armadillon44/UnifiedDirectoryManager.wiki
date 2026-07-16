# Entra ID (Cloud)

For objects synced to **Entra ID (Microsoft 365)**, the app can manage the cloud twin alongside the
on-prem object. Sign in to Entra via **File ▸ Settings ▸ Cloud** (interactive browser sign-in — public
client, PKCE, no secret). The cloud layer uses the Microsoft Graph SDK.

## Cloud tab

On a synced user/computer/group, the **Cloud** tab shows the Entra object and its cloud group memberships,
classified by kind:

- **Microsoft 365** groups
- **Security** groups
- **Mail-enabled security** groups
- **Distribution** lists

…and by membership (**Assigned** vs **Dynamic**) and **Origin** (**Cloud-only** vs **Synced** from on-prem).

## What you can do

- **Account state** — enable / disable the Entra account, revoke sign-in sessions.
- **Cloud groups** — add / remove the object from cloud groups. Note the limits:
  - **Dynamic** memberships are rule-managed and can't be edited directly.
  - **Synced** groups are on-prem-mastered — manage their membership on the AD side.
  - **Distribution lists / mail-enabled security groups** can't be modified through Graph at all — the app
    routes those to the **Exchange Online** module instead (see [Exchange Online](Exchange-Online)).

## Entra Connect delta sync

**Tools ▸ Entra Connect Delta Sync…** runs `Start-ADSyncSyncCycle -PolicyType Delta` on your Entra Connect
(Azure AD Connect) server via PowerShell remoting (WinRM). Enter the server (remembered for next time) and
either use your current logged-in user or supply credentials. Output is shown in the dialog.

> WinRM must be enabled on the Connect server and the account must be allowed to run the ADSync cmdlet.
> From an Entra-only client the "current user" option typically won't authenticate — supply on-prem
> credentials.

## Requirements

- An Entra **app registration** the app signs into (public client / interactive).
- Graph delegated permissions for the cloud reads/writes you use (user, group, and directory management).
- For **Exchange Online** actions specifically, additional permissions apply — see
  [Exchange Online](Exchange-Online).
