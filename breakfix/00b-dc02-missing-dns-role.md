# Unplanned Finding: DNS Server Role Missing on DC02

**Date:** 2026-12-13
**Found during:** D2 setup
**Affected host:** DC02

## Symptom
While running D2, two commands that targeted DC02 failed:
- `Clear-DnsServerCache` was **not recognized** on DC02.
- `Get-DnsServerResourceRecord -ComputerName DC02 ...` failed with **WIN32 1753** ("There are no more endpoints available from the endpoint mapper").

## Investigation
| Command (run from DC01) | Result | What it told me |
|---|---|---|
| `Invoke-Command -ComputerName DC02 { Get-WindowsFeature DNS, RSAT-DNS-Server }` | Both **Available** | Neither the role nor its tools are installed ("Installed" would mean present) |
| `Invoke-Command -ComputerName DC02 { Get-Service DNS }` | Cannot find any service named DNS | No DNS service exists on DC02 |
| `Resolve-DnsName DC01.corp.jhlab.internal -Server 10.10.1.11 -DnsOnly` | **Timeout** | DC02 does not answer DNS queries |

**Reading error 1753:** DC02 answered the RPC call, but nothing was registered to handle DNS management. A blocked connection would have returned **1722** (RPC server unavailable). 1753 points to a missing or stopped service, not a firewall.

## Root cause
DC02 was promoted to a domain controller in Phase 4 without the DNS Server role. The AD role was installed, but DNS was not.

The problem stayed hidden because every machine had a working fallback:
- DC01 lists DC02 as its **preferred** DNS server, then itself.
- DHCP hands out DC02 as the **second** DNS server to SRV01 and CLIENT01.
- When DC02 didn't answer, each machine failed over to DC01, so nothing visibly broke.

**Impact:**
- There was **no DNS redundancy**. If DC01 had gone down, the domain would have lost DNS.
- DC01's first lookups at every boot went to a server that never answers. This is a likely contributor to the 8524 replication errors seen after each startup. That link is unconfirmed; the next boot will show whether the errors stop.

## Fix (run from DC01)
```powershell
Invoke-Command -ComputerName DC02 { Install-WindowsFeature DNS -IncludeManagementTools }
Add-DnsServerForwarder -ComputerName DC02 -IPAddress 10.10.0.2
```
- No zones had to be created. DC02 already replicated the AD partitions that store the DNS zones, so once the DNS service started it loaded them automatically.
- Forwarders are a per-server setting and don't replicate, so DC02 needed its own forwarder to the AWS VPC resolver.

## Verification
| Check | Result |
|---|---|
| `Get-DnsServerZone -ComputerName DC02` | `corp.jhlab.internal`, `_msdcs.corp.jhlab.internal` and `1.10.10.in-addr.arpa` loaded, all AD-integrated |
| `Resolve-DnsName DC01.corp.jhlab.internal -Server 10.10.1.11` | 10.10.1.10 |
| `Resolve-DnsName aws.amazon.com -Server 10.10.1.11` | Resolves, so the forwarder works |

## Follow-up
- Check the next startup for 8524 errors to confirm or rule out the link.
- When promoting a DC, include `-InstallDns` (or confirm the DNS role afterward) and test each DNS server directly with `Resolve-DnsName -Server`.

## Interview answer
**"Tell me about a problem you found that nobody had noticed."**
> While testing a DNS scenario in my AD lab, a command against my second DC failed with RPC error 1753. I traced it to the DNS Server role never being installed when that DC was promoted. Clients and the first DC listed it as a DNS server, but every query just timed out and failed over to the healthy DC, so nothing looked broken. Meanwhile there was no DNS redundancy, and it was a likely cause of the replication errors I'd been seeing at every boot. I installed the role and added a forwarder; the AD-integrated zones loaded automatically. The lesson: redundancy you never test isn't redundancy. I now check each DNS server directly instead of trusting that failover works.

## Screenshot
![breakfix-00b-dc02-dns-installed](../screenshots/breakfix-00b-dc02-dns-installed.png)

## Update (2026-12-13): hypothesis tested
At the next startup, with DNS running on **both** DCs, `repadmin /replsummary` **still** showed one 8524 failure per direction, which cleared with a manual sync. So DC02's missing DNS role was **not** the cause of the startup 8524 errors.

The more likely explanation: at boot, each DC tries to replicate as soon as AD starts, but its DNS server can't load AD-stored zones until AD is up. That leaves a short window where lookups fail. The failure stays in the summary until the next successful sync. It's harmless as long as it clears and doesn't come back.

The missing DNS role was still a real problem, because it removed all DNS redundancy. It just wasn't this one.
