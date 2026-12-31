# Windows Server & Active Directory Home Lab (AWS)

A hands-on lab where I build, configure, deliberately break, and troubleshoot a Windows Server 2022 Active Directory environment in AWS. Each phase is documented with the commands I ran, why I ran them, and screenshots proving the result.

## Architecture

| Host | Private IP | Role | Status |
|---|---|---|---|
| DC01 | 10.10.1.10 | Forest root domain controller, DNS, PDC emulator | Built |
| SRV01 | 10.10.1.20 | Member server, file shares | Built |
| CLIENT01 | 10.10.1.50 | Domain-joined client | Built |
| DC02 | 10.10.1.11 | Second DC for replication and FSMO practice | Built |

- **Domain:** `corp.jhlab.internal` (NetBIOS `JHLAB`)
- **Network:** AWS VPC `10.10.0.0/16`, single subnet `10.10.1.0/24`, RDP restricted to one /32 source address
- **Why AWS:** Windows Server has no supported ARM64 build for Apple Silicon, and a single VPC keeps all lab traffic on private IPs without a VPN

## Progress

- [x] Phase 0: VPC, subnet, security group, key pair, cost alert
- [x] [Phase 1: Build DC01 and the forest](docs/phase1-build-dc01.md)
- [x] [Phase 2: Join member server and client, OUs, users, groups, file shares](docs/phase2-members-ous-share.md)
- [x] [Phase 3: Group Policy and delegation](docs/phase3-group-policy-delegation.md)
- [x] [Phase 4: Second DC, replication, FSMO roles](docs/phase4-second-dc-replication-fsmo.md)
- [x] [Phase 5: Password policies, auditing, LAPS](docs/phase5-accounts-security.md)
- [ ] Break/fix scenarios: DNS, GPO, replication, accounts and security

## Highlights so far

- Converted an AWS-assigned address to a static IP in a single command so the remote session could not drop mid-change
- Promoted DC01 with `Install-ADDSForest` and configured DNS forwarding, a reverse lookup zone, and Amazon Time Sync as the domain time source
- Investigated a failed `dcdiag` DFSREvent test by reading the DFS Replication log and confirmed it was boot-time noise, not a replication fault

## Tools

Windows Server 2022, Active Directory Domain Services, DNS, PowerShell, AWS EC2 and VPC, Git

## Break/Fix Scenarios
| # | Scenario | Status |
|---|---|---|
| 00 | [Pre-flight: expired admin password and replication error 8524](breakfix/00-preflight-health-check.md) | ✅ Resolved |
| D1 | [Client pointed at the wrong DNS server](breakfix/d1-client-wrong-dns-server.md) | ✅ Fixed |
| 00b | [Unplanned: DNS Server role missing on DC02](breakfix/00b-dc02-missing-dns-role.md) | ✅ Fixed |
| D2 | [DC locator (SRV) records deleted](breakfix/d2-dc-srv-records-deleted.md) | ✅ Fixed |
| D3 | [Broken secure channel (trust relationship failed)](breakfix/d3-broken-secure-channel.md) | ✅ Fixed |
| D4 | [Clock skew vs. Kerberos](breakfix/d4-clock-skew-kerberos.md) | ✅ Fixed |
| G1 | [GPO linked to the wrong OU](breakfix/g1-gpo-wrong-ou.md) | ✅ Fixed |
| G2 | [Security filtering locks the computer out (MS16-072)](breakfix/g2-security-filtering-ms16-072.md) | ✅ Fixed |
| G3 | [Block Inheritance hides a domain security policy](breakfix/g3-block-inheritance.md) | ✅ Fixed |
| G4 | [Share permission tighter than NTFS](breakfix/g4-share-vs-ntfs.md) | ✅ Fixed |
| G5 | [Group change does not take effect](breakfix/g5-group-change-token.md) | ✅ Fixed |
| R1 | [Firewall blocks replication (error 1722)](breakfix/r1-firewall-blocks-replication.md) | ✅ Fixed |
| R2 | [DC cannot resolve its replication partner (error 8524)](breakfix/r2-dc-cannot-resolve-partner.md) | ✅ Fixed |
| R4 | [Accidental deletion: restore from the AD Recycle Bin](breakfix/r4-recycle-bin-restore.md) | ✅ Fixed |
