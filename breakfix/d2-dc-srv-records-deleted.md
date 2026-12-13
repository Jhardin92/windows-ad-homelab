# D2: DC Locator (SRV) Records Deleted

**Category:** DNS & domain join
**Affected:** `_msdcs.corp.jhlab.internal` zone (DC01 and DC02)
**Date:** 2026-12-13

## Break (DC01)
Deleted every DC locator SRV record, both the general and the site-specific versions:
```powershell
Get-DnsServerResourceRecord -ZoneName '_msdcs.corp.jhlab.internal' -RRType Srv |
  Where-Object HostName -match '\.dc$' |
  Remove-DnsServerResourceRecord -ZoneName '_msdcs.corp.jhlab.internal' -Force
repadmin /syncall /AdeP
```
This removes `_ldap._tcp.dc`, `_kerberos._tcp.dc` and the matching records under `AWS-Lab._sites`. Clients look up the site-specific record first, so deleting only the general record would not have broken anything.

## What happened
| Attempt | Result |
|---|---|
| 1 | Records were deleted at about 3:48. Within about 12 minutes they were all back, with registration timestamps in the 3:00 hour. CLIENT01 kept working normally. |
| 2 | **DC01's records stayed deleted.** DC02's were re-registered within minutes. |

## Symptom (attempt 2, CLIENT01)
| Command | Result | What it told me |
|---|---|---|
| `nltest /dsgetdc:corp.jhlab.internal /force` | Found **DC02**, not DC01 | The locator can only find DC02 |
| `Resolve-DnsName -Type SRV _ldap._tcp.dc._msdcs.corp.jhlab.internal` | Only `dc02` | DC01's locator record is missing |
| `gpupdate /force`, `Test-Path \\SRV01\Finance` | Both succeeded | Clients quietly moved to DC02 |

This is the realistic version of the fault: **one DC's records are missing**, so it gets no client traffic. Nothing looks broken, but every client depends on the remaining DC. If that DC fails, it becomes an outage.

## Investigation
- **DNS client settings were correct** (10.10.1.10 and 10.10.1.11). Unlike D1, the client asks the right server, but the server is missing data.
- **`netlogon.dns`** (`C:\Windows\System32\config\netlogon.dns`) lists every record a DC should register, including DC01's `_ldap` and `_kerberos` entries under `dc._msdcs`. This shows the **Netlogon service owns these records**.
- **Record timestamps** (`Get-DnsServerResourceRecord ... | Format-Table HostName, Timestamp`) show when records were registered. DNS timestamps are rounded down to the hour.

## Root cause
The DC locator SRV records were deleted from the `_msdcs` zone. Clients use these records to find a domain controller. Without a DC's records, clients can't find that DC, even though the DC itself is healthy.

## Self-healing
Netlogon re-registers its records when it starts and on a regular refresh cycle, so deleted records come back on their own. That's why attempt 1 healed and DC02's records returned in attempt 2.

In production, **SRV records that keep disappearing** point to something actively deleting them, such as aggressive scavenging settings or a script, not a one-time mistake.

## Fix (DC01)
```powershell
nltest /dsregdns
```
This tells Netlogon to re-register every record in `netlogon.dns` immediately. The correct fix is to use the service that owns the records, not to recreate them by hand.

## Verification (CLIENT01)
```powershell
ipconfig /flushdns
Resolve-DnsName -Type SRV _ldap._tcp.dc._msdcs.corp.jhlab.internal
```
Both `dc01.corp.jhlab.internal` and `dc02.corp.jhlab.internal` are returned on port 389.

## Lessons
- **Confirm the break landed before observing symptoms.** My first symptom test ran before the delete and showed no problem.
- **Check which DC you got, not just whether you got one.** A "working" `nltest` that always returns the same DC can hide a missing DC.
- This scenario also uncovered a **missing DNS role on DC02**; see [00b](00b-dc02-missing-dns-role.md).

## Interview answer
**"Clients always authenticate against the same DC, and the other one gets no traffic. What do you check?"**
> I'd check whether the idle DC's locator records exist in the `_msdcs` zone, comparing `nltest /dsgetdc /force` with an SRV lookup like `Resolve-DnsName -Type SRV _ldap._tcp.dc._msdcs.<domain>`. If its records are missing, clients can't find it even though it's healthy. Netlogon owns those records, listed in `netlogon.dns`, so I fix it with `nltest /dsregdns` or a Netlogon restart instead of creating records by hand. If they keep disappearing, I look for scavenging settings or anything else deleting them.

## Screenshots
**Symptom:**
![breakfix-d2-symptom](../screenshots/breakfix-d2-symptom.png)

**Fixed:**
![breakfix-d2-fixed](../screenshots/breakfix-d2-fixed.png)
