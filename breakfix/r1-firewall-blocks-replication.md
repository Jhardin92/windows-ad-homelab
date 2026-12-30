# R1: Firewall Blocks Replication (Error 1722)

**Category:** Replication & FSMO
**Affected:** DC02 → DC01 replication
**Date:** 2026-12-30

## Background
Domain controllers replicate using **RPC**. The destination DC first contacts the source DC's **endpoint mapper on TCP 135** to find which port the replication service is listening on, then connects to that **dynamic port (49152–65535)**. If either connection is blocked, replication fails with **error 1722, "The RPC server is unavailable."**

Replication is **pull-based**: the destination DC connects to the source DC. So blocking **inbound** RPC on DC02 stops **DC01 from pulling changes from DC02**, while DC02 can still pull from DC01. That's why the test change was made **on DC02**.

## Healthy state
| Check | Result |
|---|---|
| `repadmin /replsummary` | 0 fails |
| `Test-NetConnection DC02 -Port 135` | True |

## Break (from DC01, applied to DC02)
```powershell
Invoke-Command -ComputerName DC02 {
  New-NetFirewallRule -DisplayName 'LAB-BREAK RPC' -Direction Inbound -Protocol TCP -LocalPort 135,49152-65535 -Action Block
}
```
WinRM (TCP 5985) is outside the blocked range, so DC02 could still be managed remotely.

## Symptom
A test user created on DC02 never reached DC01:
```powershell
New-ADUser -Name 'R1 Test' -SamAccountName r1test -Path "OU=Users,$base" -Server DC02
Get-ADUser r1test -Server DC01     # ObjectNotFound
```

## Investigation (DC01)
| Test | Result | What it told me |
|---|---|---|
| `repadmin /replicate DC01 DC02 "DC=corp,DC=jhlab,DC=internal"` | **DsReplicaSync() failed with status 1722 (0x6ba): The RPC server is unavailable** | DC01 can't open an RPC connection to DC02 |
| `Test-NetConnection DC02 -Port 135` | **False** (TCP connect to 10.10.1.11:135 failed) | The RPC endpoint mapper is unreachable |
| `Test-NetConnection DC02 -Port 5985` | **True** | DC02 is up and reachable, so this isn't a down server, routing or the AWS security group |
| `Get-NetFirewallRule -Direction Inbound -Action Block -Enabled True` on DC02 | **LAB-BREAK RPC**, Profile Any, Block | The cause: a host firewall block rule |

## Root cause
An inbound **block** rule on DC02 covered TCP 135 and the dynamic RPC range. In Windows Firewall, **block rules override allow rules**, so the built-in Active Directory allow rules no longer applied. DC01 couldn't connect to DC02 to pull changes.

## Fix (DC01)
```powershell
Invoke-Command -ComputerName DC02 { Remove-NetFirewallRule -DisplayName 'LAB-BREAK RPC' }
repadmin /replicate DC01 DC02 "DC=corp,DC=jhlab,DC=internal"
```
Result: **"Sync from DC02 to DC01 completed successfully."**

## Verification
| Check | Result |
|---|---|
| `Test-NetConnection DC02 -Port 135` | True |
| `Get-ADUser r1test -Server DC01` | Found: `CN=R1 Test,OU=Users,OU=Lab,DC=corp,DC=jhlab,DC=internal` |
| `repadmin /replsummary` | 0 fails on all links (largest delta about 18 minutes, covering the blocked period) |

The test user was then deleted and the deletion replicated.

## Lessons
- **Error 1722 is a connectivity problem,** not an AD data problem. Start with the network path.
- **Compare ports on the same server.** If 135 fails but another port succeeds, the server is up and something is filtering RPC specifically.
- **Replication is pull-based.** Test the direction that matters: the destination must be able to reach the source.
- **Block rules override allow rules** in Windows Firewall.

## Interview answer
**"Replication fails with error 1722. How do you troubleshoot?"**
> 1722 means "The RPC server is unavailable," so it's a network or RPC problem, not AD data. AD replication uses TCP 135 for the endpoint mapper and then a dynamic port in 49152–65535. I test 135 from the destination DC to the source with `Test-NetConnection`, then test another port on the same server. If that works, the server is up and something is filtering RPC. Then I check host firewall block rules, network firewalls and cloud security groups. In my lab, an inbound block rule on one DC stopped the other DC from pulling changes. Removing it and forcing a sync with `repadmin /replicate` brought replication back to zero failures.

## Screenshots
**Symptom:**
![breakfix-r1-symptom](../screenshots/breakfix-r1-symptom.png)

**Fixed:**
![breakfix-r1-fixed](../screenshots/breakfix-r1-fixed.png)
