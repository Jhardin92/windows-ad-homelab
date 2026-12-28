# G4: Share Permission Tighter Than NTFS

**Category:** GPO & permissions
**Affected:** `\\SRV01\Finance` share, mlopez on CLIENT01
**Date:** 2026-12-28

## Background
A Windows file share has two permission layers:
- **Share permissions:** checked only for access **over the network**.
- **NTFS permissions:** checked on the folder itself, over the network and locally.

Over the network, Windows applies **both** and the **more restrictive** result wins. Best practice is to keep share permissions broad and control access with NTFS, so there's only one place to manage and troubleshoot.

## Healthy state
| Layer | Trustee | Permission |
|---|---|---|
| Share | Authenticated Users | **Change** |
| Share | Domain Admins | Full |
| NTFS (`C:\Shares\Finance`) | `DL_FinanceShare_RW` | **Modify** (inherited by subfolders and files) |
| NTFS | Administrators, SYSTEM | Full |

mlopez gets Modify through AGDLP: **mlopez → GG_Finance → DL_FinanceShare_RW → Modify**. As mlopez on CLIENT01, writing `\\SRV01\Finance\g4-test.txt` succeeded.

**Note:** when share permissions are read through `Invoke-Command`, they come back as numbers (AccessControlType 0 = Allow; AccessRight 0 = Full, 1 = Change, 2 = Read). Piping through `Format-Table ... | Out-String` inside the remote script returns readable names.

## Break (DC01, against SRV01)
```powershell
Invoke-Command -ComputerName SRV01 { Revoke-SmbShareAccess -Name Finance -AccountName 'Authenticated Users' -Force }
Invoke-Command -ComputerName SRV01 { Grant-SmbShareAccess -Name Finance -AccountName 'Authenticated Users' -AccessRight Read -Force }
```
Authenticated Users went from **Change** to **Read** on the share. NTFS was not touched.

## Symptom (CLIENT01, as mlopez)
| Action | Result |
|---|---|
| `Get-Content \\SRV01\Finance\g4-test.txt` | Works |
| `Add-Content` to the existing file | **Access to the path is denied** |
| `Out-File` to create a new file | **Access to the path is denied** |

Read works and every kind of write is denied, even though mlopez has Modify in NTFS.

## Root cause
| Layer | mlopez's access |
|---|---|
| NTFS | **Modify** (through `DL_FinanceShare_RW`) |
| Share | **Read** (through Authenticated Users) |
| **Effective over the network** | **Read**, the more restrictive of the two |

NTFS would allow the write, but the share caps network access at Read. If mlopez signed in to SRV01 and opened `C:\Shares\Finance` locally, she could write, because local access skips the share layer.

## Fix (DC01, against SRV01)
```powershell
Invoke-Command -ComputerName SRV01 { Revoke-SmbShareAccess -Name Finance -AccountName 'Authenticated Users' -Force }
Invoke-Command -ComputerName SRV01 { Grant-SmbShareAccess -Name Finance -AccountName 'Authenticated Users' -AccessRight Change -Force }
```

## Verification (CLIENT01, as mlopez)
| Check | Result |
|---|---|
| Share permissions | Authenticated Users → Change, Domain Admins → Full |
| `Add-Content` | Succeeded; the file contains both lines |
| `Out-File` | Succeeded; `g4-new.txt` created |
| Cleanup | Test files removed |

## Lessons
- **Effective network access = the more restrictive of share and NTFS.**
- **If NTFS says yes but the network says no, check the share.**
- **Keep shares broad (Authenticated Users: Change) and control access with NTFS groups,** so permissions live in one place.

## Interview answer
**"A user has Modify on a folder but can't save files to the share. Why?"**
> Over the network, Windows applies both share and NTFS permissions, and the more restrictive one wins. If the share only grants Read, it caps access even when NTFS grants Modify. I'd compare `Get-SmbShareAccess` with `icacls` on the folder. In my lab, changing the Finance share from Change to Read let the user open files but denied every write, while NTFS still showed Modify. Restoring the share to Change fixed it. I keep shares broad and manage access through NTFS groups, so there's one place to troubleshoot.

## Screenshots
**Symptom:**
![breakfix-g4-symptom](../screenshots/breakfix-g4-symptom.png)

**Fixed:**
![breakfix-g4-fixed](../screenshots/breakfix-g4-fixed.png)
