# G2: Security Filtering Locks the Computer Out (MS16-072)

**Category:** GPO & permissions
**Affected:** `USR - Finance Drive` GPO, mlopez on CLIENT01
**Date:** 2026-12-26

## Background
Whether a GPO applies depends on two things: **where it's linked** (G1) and **who has permission to read and apply it** (security filtering). By default, **Authenticated Users** has Read + Apply. That group includes **every signed-in user and every computer account**.

Since the **MS16-072** security update (June 2016), Windows reads **user** GPOs using the **computer's** account. If the computer can't read a user GPO, the GPO is skipped before the user's own permissions are even checked.

## Before the scenario: expired test passwords
Signing in as mlopez failed with **error 0xf07** ("the password associated with the user account has expired"). Both test users' passwords had passed the domain's 42-day maximum age. Network Level Authentication checks the password before the session starts, so there's no chance to change it at sign-in. I reset both passwords from DC01:
```powershell
Set-ADAccountPassword -Identity mlopez -Reset -NewPassword (Read-Host -AsSecureString 'New password')
```

## Healthy state
| Item | Value |
|---|---|
| GPO link | `Lab/Users/Finance` OU (where mlopez lives) |
| Permissions | Authenticated Users → **GpoApply**; Domain Admins, Enterprise Admins, SYSTEM → edit; Enterprise Domain Controllers → Read |
| Domain Computers | No entry |
| GG_Finance members | mlopez, dkim |
| mlopez on CLIENT01 | `USR - Finance Drive` applied; **F:** → `\\SRV01\Finance` |

## Break (DC01)
An admin wants the drive map to apply only to Finance staff, and filters it the obvious way:
```powershell
Set-GPPermission -Name 'USR - Finance Drive' -TargetName 'Authenticated Users' -TargetType Group -PermissionLevel None -Replace
Set-GPPermission -Name 'USR - Finance Drive' -TargetName 'GG_Finance' -TargetType Group -PermissionLevel GpoApply
repadmin /syncall /AdeP
```

## Symptom (CLIENT01, signed in as mlopez)
`gpresult /r /scope user` showed **Applied Group Policy Objects: N/A**. `USR - Finance Drive` wasn't listed as applied **or** as filtered out. It had become invisible, even though mlopez's groups clearly included **GG_Finance**, which has Apply. The drive map was no longer delivered.

## Root cause
Removing **Authenticated Users** removed two things:
1. mlopez's Apply permission, which GG_Finance replaced.
2. **CLIENT01's Read permission**, which nothing replaced.

Because of MS16-072, CLIENT01 reads the user GPO with its own computer account. It could no longer read `USR - Finance Drive`, so the GPO was skipped entirely, before mlopez's permissions were checked.

## Fix (DC01)
```powershell
Set-GPPermission -Name 'USR - Finance Drive' -TargetName 'Domain Computers' -TargetType Group -PermissionLevel GpoRead
repadmin /syncall /AdeP
```
**Domain Computers** gets **Read only**, not Apply. Computers can read the GPO again, but it still only **applies** to GG_Finance members, so the Finance-only filtering is preserved.

## Verification (CLIENT01, as mlopez, after `gpupdate /force`)
| Check | Result |
|---|---|
| `gpresult /r /scope user` | `USR - Finance Drive` under Applied Group Policy Objects |
| `net use` | **F:** → `\\SRV01\Finance`, status OK |

## Final configuration (kept)
| Trustee | Permission |
|---|---|
| GG_Finance | GpoApply (Read + Apply) |
| Domain Computers | GpoRead |
| Domain Admins, Enterprise Admins, SYSTEM | Edit |
| Enterprise Domain Controllers | GpoRead |

This is a least-privilege improvement over the default: only Finance staff receive the drive map.

## Lessons
- **Authenticated Users includes computers.** Removing it from a GPO removes the computers' access too.
- **For user GPOs, computers need Read.** Grant Apply to the target group and Read to Domain Computers.
- **A GPO the computer can't read doesn't show as "filtered out."** It simply disappears from `gpresult`, which makes this hard to spot.

## Interview answer
**"You filtered a user GPO to one group, and now it doesn't apply to anyone. Why?"**
> Most likely the MS16-072 behavior. Since 2016, the computer account reads user GPOs, so when you remove Authenticated Users from the GPO's permissions, the computers lose Read as well. The GPO doesn't even appear as filtered in `gpresult`; it just vanishes. The fix is to give Domain Computers Read and keep Apply only for the target group. In my lab I filtered a Finance drive-map GPO to GG_Finance, the Finance user lost her drive, and granting Domain Computers Read brought it back while keeping the filtering.

## Screenshots
**Symptom:**
![breakfix-g2-symptom](../screenshots/breakfix-g2-symptom.png)

**Fixed:**
![breakfix-g2-fixed](../screenshots/breakfix-g2-fixed.png)
