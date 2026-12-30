# R2: DC Can't Resolve Its Replication Partner (Error 8524)

**Category:** Replication & FSMO
**Affected:** DC01 → DC02 replication
**Date:** 2026-12-30

## Background
A domain controller finds its replication partner through a DNS **CNAME** named after the partner's **DSA GUID**, stored in the `_msdcs` zone:

`<DSA GUID>._msdcs.corp.jhlab.internal → dc01.corp.jhlab.internal`

If the DC's **DNS client** asks a server that doesn't host `_msdcs`, the lookup fails and replication fails with **8524, "The DSA operation is unable to proceed because of a DNS lookup failure."** It's the same mistake as D1, but on a domain controller instead of a client.

## Healthy state
| Item | Value |
|---|---|
| `repadmin /replsummary` | 0 fails |
| DC02 DNS client (Ethernet 3, index 7) | `10.10.1.10, 127.0.0.1` (DC01 first, then itself) |
| DC01's DSA GUID | `ec502a87-21e8-4ac8-a2ed-4ca1328e999d` |
| CNAME lookup from DC01 | `ec502a87-…._msdcs.corp.jhlab.internal` → `dc01.corp.jhlab.internal` |

## Break (from DC01, applied to DC02)
```powershell
Invoke-Command -ComputerName DC02 {
  Set-DnsClientServerAddress -InterfaceIndex 7 -ServerAddresses 10.10.0.2
  Clear-DnsClientCache
}
```
DC02's DNS client now asked only the AWS VPC resolver, which doesn't host `corp.jhlab.internal` or `_msdcs`.

## First attempt: the break was hidden
| Test | Result |
|---|---|
| CNAME lookup through DC02's DNS client | **DNS name does not exist** |
| Same lookup against DC02's own DNS server (`-Server 127.0.0.1`) | Resolves to `dc01.corp.jhlab.internal` |
| `repadmin /replicate DC02 DC01 "DC=corp,DC=jhlab,DC=internal"` | **Succeeded** |
| Directory Service events 1925, 2087, 2088 | None |

DNS was broken, yet replication still worked, and no fallback event (2088) was logged. Most likely DC02 **reused its existing connection** to DC01 from a sync a few minutes earlier, so it never needed a new DNS lookup.

To drop any cached connections, I restarted AD DS on DC02:
```powershell
Invoke-Command -ComputerName DC02 { Restart-Service NTDS -Force; Clear-DnsClientCache }
```

## Symptom
A new test user created on DC01 didn't replicate, and DC02 logged **event 2087**:

| Field | Value |
|---|---|
| Time | 12/30/2026 3:53:08 AM |
| Message | "Active Directory Domain Services could not resolve the following DNS host name of the source domain controller to an IP address." |
| Source DC | DC01 |
| Failing DNS host name | `ec502a87-21e8-4ac8-a2ed-4ca1328e999d._msdcs.corp.jhlab.internal` |
| Error value | **11001: No such host is known** |

Event **2087** means the GUID CNAME lookup **and** every fallback name failed. (Event **2088** would mean a fallback succeeded and replication still worked.) `repadmin /replsummary` showed **3 of 5** partitions failing from DC01 to DC02 with **8524**.

## Root cause
DC02's DNS client pointed only at the AWS resolver. The record DC02 needed existed, in DC02's own DNS server, but DC02 wasn't asking that server. Same record, different server asked.

**8524 vs. 1722 (R1):** 1722 means the DC found its partner but **couldn't connect** (network or firewall). 8524 means it **couldn't find** the partner at all (DNS). Name resolution comes first, so 8524 points to DNS and 1722 to the network path.

## Fix (from DC01)
```powershell
Invoke-Command -ComputerName DC02 {
  Set-DnsClientServerAddress -InterfaceIndex 7 -ServerAddresses 10.10.1.10, 127.0.0.1
  Clear-DnsClientCache
  ipconfig /registerdns
}
repadmin /replicate DC02 DC01 "DC=corp,DC=jhlab,DC=internal"
```
The test user arrived on DC02, but `replsummary` **still showed 3 of 5 failing with 8524**. The replicate command had synced only the **domain** partition; the other partitions still reported their **last attempt**. Syncing every partition cleared them:
```powershell
repadmin /syncall /AdeP
```
All five partitions (ForestDnsZones, DomainDnsZones, Schema, Configuration and the domain) completed successfully.

## Verification
| Check | Result |
|---|---|
| DC02 DNS client | `10.10.1.10, 127.0.0.1` |
| CNAME lookup through DC02's DNS client | Resolves to `dc01.corp.jhlab.internal` |
| Test user on DC02 | Present |
| `repadmin /replsummary` | **0 fails** on all links |

The test users were then deleted and the deletion replicated.

## Lessons
- **8524 is a DNS problem, not an AD data problem.** Check the destination DC's DNS client settings first.
- **Resolve the partner's GUID CNAME from the destination DC.** Event 2087 names the exact record that failed.
- **A DNS break on a DC may not show immediately.** An existing connection can hide it until a restart or timeout, which is why these errors can appear hours after the change that caused them.
- **`replsummary` reports the last attempt per partition.** After a fix, sync all partitions (`/syncall /AdeP`) before judging the result.

## Interview answer
**"Replication fails with error 8524. How do you troubleshoot?"**
> 8524 is a DNS lookup failure. Each DC finds its partner through a GUID-based CNAME in `_msdcs`, so I check the destination DC's DNS client settings, resolve that CNAME from the destination DC, and look for event 2087, which names the exact record that failed. In my lab I pointed a DC's DNS client at a cloud resolver. At first replication kept working because the DC reused an existing connection. After restarting AD DS, it logged 2087 for the partner's `_msdcs` CNAME. Restoring the DNS settings and syncing all partitions brought replication back to zero failures.

## Screenshots
**Symptom (event 2087):**
![breakfix-r2-symptom](../screenshots/breakfix-r2-symptom.png)

**Fixed:**
![breakfix-r2-fixed](../screenshots/breakfix-r2-fixed.png)

