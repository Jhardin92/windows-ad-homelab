# G1: GPO Linked to the Wrong OU

**Category:** GPO & permissions
**Affected host:** CLIENT01
**Date:** 2026-12-25

## Background
A GPO applies to objects in the OU it's **linked** to, and in every OU below it (inheritance). Its two halves target different objects:
- **Computer Configuration** applies to **computer** objects.
- **User Configuration** applies to **user** objects.

The `WKS - Logon Banner` GPO holds a Computer Configuration setting (the sign-in legal notice), so it must be linked where the computers are.

## Healthy state
| Check | Result |
|---|---|
| `WKS - Logon Banner` links | Linked to `OU=Workstations,OU=Computers,OU=Lab` |
| CLIENT01 location | `CN=CLIENT01,OU=Workstations,OU=Computers,OU=Lab,DC=corp,DC=jhlab,DC=internal` |
| `gpresult /r /scope computer` on CLIENT01 | `WKS - Logon Banner` under Applied GPOs |

`WKS - LAPS` also applied to CLIENT01 without being linked to Workstations, because it's inherited from an OU higher up.

## Break (DC01)
```powershell
$base = 'OU=Lab,DC=corp,DC=jhlab,DC=internal'
Remove-GPLink -Name 'WKS - Logon Banner' -Target "OU=Workstations,OU=Computers,$base"
New-GPLink    -Name 'WKS - Logon Banner' -Target "OU=Users,$base"
repadmin /syncall /AdeP
```
This moves the link from the Workstations OU to the Users OU, the classic mistake of linking a computer policy where the users are. `repadmin /syncall` pushes the change to DC02, which CLIENT01 had last received its policy from.

## Symptom (CLIENT01)
After `gpupdate /force`:
- `WKS - Logon Banner` was **missing** from Applied Group Policy Objects.
- After signing out and back in, **no logon banner** appeared.

## Investigation
| Command | Result | What it told me |
|---|---|---|
| `Get-GPInheritance -Target "OU=Users,$base"` (DC01) | `WKS - Logon Banner` linked, order 1 | The GPO is now linked to the Users OU |
| `Get-ADComputer -Filter * -SearchBase "OU=Users,$base"` (DC01) | **0** computers | No computer objects are in scope of the new link |
| `reg query ...\Policies\System /v legalnoticetext` (CLIENT01) | Value not found | Group Policy removed the banner setting when the GPO went out of scope |

## Root cause
The GPO was linked to an OU that contains users but **no computers**. Computer Configuration settings only apply to computer objects in the linked OU and the OUs below it, and user objects never receive them. So the policy silently applied to nothing, and CLIENT01 lost its banner.

## Fix (DC01)
```powershell
Remove-GPLink -Name 'WKS - Logon Banner' -Target "OU=Users,$base"
New-GPLink    -Name 'WKS - Logon Banner' -Target "OU=Workstations,OU=Computers,$base"
repadmin /syncall /AdeP
```

## Verification (CLIENT01, after `gpupdate /force`)
| Check | Result |
|---|---|
| `gpresult /r /scope computer` | `WKS - Logon Banner` under Applied GPOs |
| `legalnoticetext` | "This system is for authorized JHLAB users. Activity may be monitored." |
| Sign-in | The logon banner appears again |

## Lessons
- **Link computer policies where the computers are.** Check which OU the target object actually lives in with its distinguished name.
- **Check the real setting, not just `gpresult`.** Here Windows removed the setting when the GPO stopped applying. Some settings instead stay behind (tattooing), so `reg query` or the actual behavior is the final word.
- **Inheritance can hide where a GPO comes from.** A GPO can apply without being linked to the computer's own OU.

## Interview answer
**"A GPO isn't applying to a computer. Where do you start?"**
> I run `gpresult /r /scope computer` on the machine to see whether the GPO is applied or filtered out. If it's missing entirely, I compare where the GPO is linked with where the computer object actually lives. Computer settings follow the computer object and user settings follow the user object, so a computer policy linked to a users OU silently does nothing. In my lab I moved a logon-banner GPO to the Users OU, which held zero computers, and the banner disappeared. Relinking it to the Workstations OU fixed it, and I confirmed with `gpresult` and the registry value.

## Screenshots
**Symptom:**
![breakfix-g1-symptom](../screenshots/breakfix-g1-symptom.png)

**Fixed:**
![breakfix-g1-fixed](../screenshots/breakfix-g1-fixed.png)
