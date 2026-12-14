# D3: Broken Secure Channel ("Trust Relationship Failed")

**Category:** DNS & domain join
**Affected host:** CLIENT01
**Date:** 2026-12-13

## Background
Every domain-joined computer has a **machine account password** that it shares with AD. The Netlogon service uses that password to build the **secure channel**, an authenticated connection to a DC that passes domain sign-in requests and proves the computer is a real domain member. If the two copies of the password stop matching, the secure channel fails and domain sign-ins fail with it.

## Break
1. Signed out of CLIENT01.
2. On DC01, in Active Directory Users and Computers, right-clicked the CLIENT01 computer object and chose **Reset Account**. This changed the password in AD only.
3. Rebooted CLIENT01 from the EC2 console to force it to build a new secure channel.

## Symptom
Signing in to CLIENT01 over RDP as `JHLAB\Administrator` failed. The error message suggested a password problem, not a trust problem, which is misleading. The domain password was valid.

## Getting in
A domain account can't sign in without a working secure channel, so I used CLIENT01's **local** Administrator account. Its password is managed by **Windows LAPS** and retrieved from DC01:
```powershell
Get-LapsADPassword CLIENT01 -AsPlainText
```
Then I signed in as `.\Administrator`. The `.\` means "this computer's local account".

## Investigation
| Command | Result | What it told me |
|---|---|---|
| `Test-ComputerSecureChannel -Verbose` (CLIENT01) | **False** | The secure channel is broken |
| `nltest /sc_verify:corp.jhlab.internal` (CLIENT01) | `Trust Verification Status = 5 0x5 ERROR_ACCESS_DENIED` | The DC rejects CLIENT01's credentials |
| `Get-WinEvent` System log, **Event ID 3210** (CLIENT01) | 11:41:10 PM (DC01) and 11:41:19 PM (DC02): "This computer could not authenticate with … the password for this computer account is not recognized" | The failure started right after the reset and reboot, against both DCs |
| `Get-ADComputer CLIENT01 -Properties PasswordLastSet` (DC01) | 3:33:57 AM before, **11:40:17 PM** after | AD's copy of the password changed at the reset |

## Root cause
CLIENT01's machine account password in AD no longer matched the copy stored on CLIENT01. CLIENT01 presented the old password, and both DCs rejected it.

**Why the local account still worked:** `.\Administrator` is checked against CLIENT01's own local account database, so no DC is involved. `JHLAB\Administrator` has to be verified by a DC through the broken secure channel.

**Real-world causes:** restoring a VM or snapshot older than the last machine password change, or two computers using the same name.

## Fix (CLIENT01, signed in as `.\Administrator`)
```powershell
Test-ComputerSecureChannel -Repair -Credential JHLAB\Administrator
```
This uses domain admin credentials to set a **new** machine password on both CLIENT01 and AD, so the two copies match again. The first attempt returned False because of a typo in the credential prompt; the retry returned True: "The secure channel … was successfully repaired."

**Why not unjoin and rejoin:** that takes two reboots and risks creating a **new** computer object if the old one is deleted. A new object means a new SID, which loses group memberships and permissions tied to the old one. The repair keeps the same computer object and needs no reboot.

## Verification
| Check | Result |
|---|---|
| `Test-ComputerSecureChannel` | **True** |
| `nltest /sc_verify:corp.jhlab.internal` | `Trust Verification Status = 0 0x0 NERR_Success` (via DC02) |
| `PasswordLastSet` in AD | **12:10:04 AM**, the new password set by the repair |
| Domain sign-in | `JHLAB\Administrator` signs in to CLIENT01 again |

## Follow-up
- Rotated CLIENT01's LAPS password with `Reset-LapsPassword` after using it. A local admin password that has been seen should be changed.

## Interview answer
**"A user gets 'The trust relationship between this workstation and the primary domain failed.' What do you do?"**
> That means the computer's machine account password no longer matches AD, often after restoring an old snapshot. I sign in with a local admin account, ideally the LAPS-managed one, and confirm with `Test-ComputerSecureChannel` and `nltest /sc_verify`. Event ID 3210 in the System log shows when it started. Then I run `Test-ComputerSecureChannel -Repair` with domain admin credentials, which resets the password on both sides without a reboot. I avoid unjoining and rejoining, because that can create a new computer object and lose its group memberships. Afterwards I rotate the LAPS password I used.

## Screenshots
**Symptom:**
![breakfix-d3-symptom](../screenshots/breakfix-d3-symptom.png)

**Fixed:**
![breakfix-d3-fixed](../screenshots/breakfix-d3-fixed.png)
