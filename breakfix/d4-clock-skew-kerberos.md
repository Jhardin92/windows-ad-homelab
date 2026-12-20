# D4: Clock Skew vs. Kerberos

**Category:** DNS & domain join
**Affected host:** CLIENT01
**Date:** 2026-12-20

## Background
Every Kerberos request carries a **timestamp**. A domain controller rejects any request whose time is more than **5 minutes** off from its own clock, which stops an attacker from capturing a request and replaying it later. Domain members are supposed to get their time through the **domain hierarchy**: members sync from DCs, DCs sync from the **PDC emulator**, and the PDC syncs from a reliable outside source.

## Findings before the break
Checking the time configuration before breaking anything turned up two things:

| Host | Time source | Type | Assessment |
|---|---|---|---|
| DC02 (**PDC emulator**, RID, Infrastructure) | `169.254.169.123` (AWS time service) | NTP | ✅ Correct: the PDC uses an outside source |
| DC01 (Schema, Domain Naming) | DC02 | Domain hierarchy | ✅ Correct: other DCs follow the PDC |
| SRV01 | `time.windows.com` | **AllSync** | ⚠️ AWS AMI default |
| CLIENT01 | `time.windows.com` | **AllSync** | ⚠️ AWS AMI default |

- **The PDC role is on DC02** because the domain-level FSMO roles were transferred there in Phase 4. Time authority moves with the PDC role, so DC01 correctly follows DC02.
- **SRV01 and CLIENT01 still had AWS's default time settings** (`AllSync`, set locally, not by a GPO). AllSync lets a machine pick the domain *or* a public server; both members had picked `time.windows.com`. For a domain member, best practice is `NT5DS`, which follows the domain hierarchy only.

Healthy baseline: CLIENT01 was **0.026 seconds** off from DC02.

## Break (CLIENT01)
```powershell
Set-Service W32Time -StartupType Disabled; Stop-Service W32Time
Set-Date (Get-Date).AddMinutes(10)
klist purge; klist purge -li 0x3e7
```
This stops the time service so the clock can't self-correct, moves the clock **10 minutes ahead** (twice the Kerberos limit), and purges both the user's and the computer's cached tickets so new ones must be requested.

## What happened: nothing visibly broke
| Check | Expected | Actual |
|---|---|---|
| `klist get krbtgt` | Error | **New TGT issued** |
| `gpupdate /force` | Failure | **Succeeded** |
| `Test-Path \\SRV01\Finance` | False | **True** |

`klist` showed `cifs/SRV01` and `LDAP/DC02` tickets, so both checks used **Kerberos**, not an NTLM fallback. Every ticket's start time matched the **DC's** clock (about 21:56), not CLIENT01's shifted clock (about 22:06).

## Investigation
| Evidence | Result |
|---|---|
| `w32tm /stripchart /computer:DC02` | CLIENT01 about **+600 seconds** (10 minutes) ahead |
| DC01 Security log, **event 4771** | **Failure code 0x25** (`KRB_AP_ERR_SKEW`, "clock skew too great") at **9:56:22 PM** (`Administrator`) and **9:57:28 / 9:57:29 PM** (`CLIENT01$`) |
| CLIENT01 ticket start times | **21:56:22** (TGT) and **21:57:29** (LDAP), the same seconds as the rejections |

## Root cause and explanation
The DC **did** enforce the 5-minute rule: it rejected every request from CLIENT01 with 0x25. But the rejection includes the DC's current time, and the **Windows Kerberos client uses it to calculate the offset and retries immediately** with an adjusted timestamp. The retry succeeds in the same second, so users see nothing. The only trace is a 4771 / 0x25 event on the DC.

**Why this still matters:**
- **Non-Windows clients** (Linux with SSSD, appliances, Java applications) generally don't retry this way, so they fail outright.
- **Logs stop lining up.** CLIENT01's events were stamped 10 minutes off from the rest of the domain, which makes incident investigation unreliable.
- **Certificates, scheduled tasks and time-based codes** all depend on correct time.

## Fix (CLIENT01)
```powershell
Set-Service W32Time -StartupType Automatic; Start-Service W32Time
w32tm /config /syncfromflags:domhier /update
w32tm /resync /force
```
This re-enables the time service, switches the type from `AllSync` to **`NT5DS`** (domain hierarchy only), and resyncs immediately. The same `/config` and `/resync` commands were applied to **SRV01** from DC01 with `Invoke-Command`.

## Verification
| Check | Result |
|---|---|
| CLIENT01 `w32tm /query /source` | `DC02.corp.jhlab.internal` (the PDC) |
| CLIENT01 offset to DC02 | **+0.0016 s** |
| `klist get krbtgt` | New TGT from DC02, start time matching CLIENT01's own clock (22:17:51) |
| New 0x25 events after the fix | **None** |
| SRV01 `w32tm /query /source` | `DC02.corp.jhlab.internal` |

## Lessons
- **"It works" doesn't mean "it's healthy."** Windows quietly recovered from the skew; only the DC's security log showed the problem.
- **Read the 4771 failure code.** `0x25` means clock skew; `0x18` means bad password (the D3 secure-channel break left a trail of `CLIENT01$` 0x18 events on both DCs).
- **Check time sources after domain-joining cloud VMs.** Cloud images ship with standalone time settings that don't follow the domain.

## Interview answer
**"How does time affect Active Directory, and how would you troubleshoot clock skew?"**
> Kerberos rejects requests more than 5 minutes off from the DC's clock. Members sync from DCs, DCs sync from the PDC emulator, and the PDC syncs from a reliable outside source, so if the PDC role moves, the new PDC needs that outside source. In my lab I moved a client's clock 10 minutes ahead and nothing visibly broke: the DC rejected each request with event 4771, failure code 0x25, and the Windows client retried with the DC's time. Users saw nothing, but non-Windows systems would fail and logs no longer lined up. I confirmed the offset with `w32tm /stripchart` and fixed it with `w32tm /config /syncfromflags:domhier /update` and a forced resync. I also found that my cloud-based members were using the image's default time settings instead of the domain hierarchy, so I corrected those too.

## Screenshots
**Symptom:**
![breakfix-d4-symptom](../screenshots/breakfix-d4-symptom.png)

**Investigation:**
![breakfix-d4-investigation](../screenshots/breakfix-d4-investigation.png)

**Fixed:**
![breakfix-d4-fixed](../screenshots/breakfix-d4-fixed.png)
