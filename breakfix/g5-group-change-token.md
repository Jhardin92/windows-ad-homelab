# G5: Group Change Doesn't Take Effect

**Category:** GPO & permissions
**Affected:** dkim on CLIENT01, `\\SRV01\Finance`
**Date:** 2026-12-30

## Background
When a user signs in, Windows builds an **access token**: a list of every group the user belongs to, taken from their **Kerberos ticket**. Permission checks use that token, not AD directly. A group change made while the user is signed in isn't reflected in their current session.

## Preparation
- dkim's password had expired (12/23/2026, the 42-day maximum age), so it was reset from DC01.
- Remote Desktop access to CLIENT01 comes from **Domain Users** (CLIENT01's local Remote Desktop Users group), so removing dkim from GG_Finance wouldn't block his sign-in.

## Healthy state
| Item | Value |
|---|---|
| dkim's groups | Domain Users, GG_Finance |
| Access chain | dkim → **GG_Finance** → **DL_FinanceShare_RW** → Modify on `C:\Shares\Finance` |

## Break (DC01)
```powershell
Remove-ADGroupMember GG_Finance -Members dkim -Confirm:$false
repadmin /syncall /AdeP
```
dkim then signed in to CLIENT01 (no Finance groups, access denied, as expected) and **stayed signed in**. While he was still signed in, he was added back:
```powershell
Add-ADGroupMember GG_Finance -Members dkim
repadmin /syncall /AdeP
```

## Symptom
| Source | Result |
|---|---|
| DC01: `Get-ADGroupMember GG_Finance` | Lists **mlopez and dkim** |
| dkim's session: `whoami /groups` | **No** Finance groups |
| dkim's session: `Get-ChildItem \\SRV01\Finance` | **Access denied** |

AD said he was a member; his session said he wasn't.

## Root cause
dkim's access token was built at **sign-in**, when he wasn't in GG_Finance. Adding him back changed AD, but the token in his running session still held the old group list. `whoami /groups` reads that token, and permission checks use it too.

## Experiment: `klist purge`
```powershell
klist purge
Get-ChildItem \\SRV01\Finance
```
Still **access denied**, and `whoami` still showed no Finance groups. Purging deletes CLIENT01's Kerberos tickets, which only helps for brand-new connections. dkim already had a connection open to SRV01 from his earlier attempts, and SRV01 most likely kept using the token it built for that connection. The local token on CLIENT01 is never affected by a purge.

## Fix
dkim **signed out and back in**, which built a new token from current AD data and closed his old network connections.

## Verification
| Check | Result |
|---|---|
| `whoami /groups` | `JHLAB\GG_Finance` (Group) and `JHLAB\DL_FinanceShare_RW` (Alias, Local Group) |
| `Get-ChildItem \\SRV01\Finance` | Folder contents listed |
| `net use` | **F:** → `\\SRV01\Finance` (mapped by the G2 drive GPO, which applies to GG_Finance) |

## Lessons
- **Group changes take effect at the next sign-in,** because that's when the token is built.
- **`whoami /groups` shows what the session actually has,** which can differ from AD.
- **`klist purge` isn't a reliable shortcut;** an existing connection can keep the old token. Sign-out is the reliable fix (a reboot for computer-account group changes).

## Interview answer
**"A user says IT added them to a group, but they still can't access the share."**
> Group memberships are captured in the user's access token when they sign in, so a change made while they're signed in doesn't apply to that session. I'd confirm with `whoami /groups`, which shows what the session actually has, and compare it with the group in AD. The fix is to sign out and back in. In my lab, a user added back to the Finance group stayed denied in his existing session, and even `klist purge` didn't help because his connection to the file server was already open. After signing out and in, his token showed the group, the share opened and his mapped drive returned.

## Screenshots
**Symptom (same session, before and after being re-added):**
![breakfix-g5-symptom](../screenshots/breakfix-g5-symptom.png)

**Fixed (after sign-out and sign-in):**
![breakfix-g5-fixed](../screenshots/breakfix-g5-fixed.png)

**AD shows dkim is a member:**
![breakfix-g5-ad-member](../screenshots/breakfix-g5-ad-member.png)
