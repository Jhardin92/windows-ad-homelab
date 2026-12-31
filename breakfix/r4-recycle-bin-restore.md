# R4: Accidental Deletion — Restore from the AD Recycle Bin

**Category:** Replication & FSMO
**Affected:** user dkim (David Kim)
**Date:** 2026-12-31

## Background
Without the **AD Recycle Bin**, a deleted user loses most of its attributes, including group memberships. Recreating the user with the same name doesn't help: the new account gets a **new SID**, so every permission granted to the old one is lost.

With the Recycle Bin enabled (Phase 5), a deleted object moves to the hidden **Deleted Objects** container with **all** its attributes intact (SID, group memberships, password) and can be restored with one command.

## Healthy state
| Item | Value |
|---|---|
| Recycle Bin | Enabled; `EnabledScopes` lists the forest Partitions container and both DCs |
| dkim location | `CN=David Kim,OU=Finance,OU=Users,OU=Lab,DC=corp,DC=jhlab,DC=internal` |
| SID | `S-1-5-21-1211379332-784404671-3987400834-1106` |
| ObjectGUID | `70860a7f-7843-4a87-a486-974def42ae82` |
| ProtectedFromAccidentalDeletion | False |
| Groups | Domain Users, GG_Finance |
| `auditpol` User Account Management | Success and Failure |

## Break (DC01)
```powershell
Remove-ADUser dkim -Confirm:$false
repadmin /syncall /AdeP
```

## Symptom
| Check | Result |
|---|---|
| `Get-ADUser dkim` | "Cannot find an object with identity: 'dkim'" |
| `Get-ADGroupMember GG_Finance` | Only Maria Lopez; dkim's membership disappeared |

The deletion replicated, so neither DC could serve the account.

## Investigation
**Where the account went:**
```powershell
Get-ADObject -Filter 'samAccountName -eq "dkim"' -IncludeDeletedObjects -Properties isDeleted, lastKnownParent, whenChanged, objectSid
```
| Field | Value | Meaning |
|---|---|---|
| Name | `David Kim` + `DEL:70860a7f-7843-4a87-a486-974def42ae82` | Renamed with `DEL:` + ObjectGUID so it can't clash with a new object |
| DistinguishedName | `…,CN=Deleted Objects,DC=corp,DC=jhlab,DC=internal` | Moved, not erased |
| isDeleted | True | Flagged as deleted |
| lastKnownParent | `OU=Finance,OU=Users,OU=Lab,DC=corp,DC=jhlab,DC=internal` | Original location, used by the restore |
| whenChanged | 12/31/2026 12:02:19 AM | Time of the delete |
| objectSid | `…-1106` | **Unchanged** |

**Who deleted it:** Security event **4726** ("A user account was deleted"):

| DC | Time | Deleted | Deleted by |
|---|---|---|---|
| DC01 | 12/31/2026 12:02:20 AM | dkim | JHLAB\administrator |

Only DC01 logged it because DC01 processed the delete; DC02 received it through replication.

## Fix (DC01)
```powershell
Get-ADObject -Filter 'samAccountName -eq "dkim"' -IncludeDeletedObjects | Restore-ADObject
repadmin /syncall /AdeP
```

## Verification
| Check | Result |
|---|---|
| Location | `CN=David Kim,OU=Finance,OU=Users,OU=Lab,DC=corp,DC=jhlab,DC=internal` |
| SID | `S-1-5-21-1211379332-784404671-3987400834-1106` (same as before) |
| Enabled | True |
| Groups | Domain Users, GG_Finance |
| GG_Finance members | Maria Lopez, David Kim |

## Lessons
- **Enable the AD Recycle Bin before you need it.** It's forest-wide and can't be turned off once enabled.
- **Restore, don't recreate.** A recreated account gets a new SID and none of the old access.
- **Audit User Account Management.** Event 4726 on the DC that processed the delete shows who deleted the account and when.
- **ProtectedFromAccidentalDeletion is set per object.** Protecting an OU stops the OU from being deleted, but not the users inside it. Users must be protected individually.

## Interview answer
**"Someone deleted a user by mistake. How do you get it back?"**
> If the AD Recycle Bin is enabled, the user is in Deleted Objects with its SID, group memberships and attributes intact, and `Get-ADObject -IncludeDeletedObjects | Restore-ADObject` brings it back exactly as it was. I wouldn't recreate the account, because a new account gets a new SID and loses every permission tied to the old one. I'd also check event 4726 on the DCs to find who deleted it. In my lab I deleted a Finance user, confirmed his group membership was gone, found him in Deleted Objects with the same SID, and restored him with his groups intact. Without the Recycle Bin, this would need an authoritative restore from backup.

## Screenshots
**Symptom:**
![breakfix-r4-symptom](../screenshots/breakfix-r4-symptom.png)

**Fixed:**
![breakfix-r4-fixed](../screenshots/breakfix-r4-fixed.png)
