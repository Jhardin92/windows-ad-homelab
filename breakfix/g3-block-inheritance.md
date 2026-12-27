# G3: Block Inheritance Hides a Domain Security Policy

**Category:** GPO & permissions
**Affected:** Workstations OU, CLIENT01
**Date:** 2026-12-27

## Background
GPOs apply in layers (Local → Site → Domain → OU), and an OU inherits every GPO linked above it. **Block Inheritance** on an OU stops all of those parent GPOs, unless a parent link is **Enforced**, which overrides the block.

`DOM - Disable LLMNR` is a domain-level security baseline. LLMNR is a fallback name-resolution protocol that attackers abuse (for example with Responder) to capture NTLMv2 password hashes when a name lookup fails.

## Healthy state
| GPO | Linked at | Enforced | Reaches Workstations by |
|---|---|---|---|
| `WKS - Logon Banner` | Workstations OU | No | Direct link |
| `WKS - LAPS` | Computers OU (one level up) | No | Inheritance |
| `Default Domain Policy` | Domain root | No | Inheritance |
| `DOM - Disable LLMNR` | Domain root | No | Inheritance |

CLIENT01 applied all four GPOs, and `EnableMulticast` was `0x0` (LLMNR off).

## Break (DC01)
```powershell
Set-GPInheritance -Target "OU=Workstations,OU=Computers,$base" -IsBlocked Yes
```
A team managing workstations turns on Block Inheritance to keep "other teams'" policies off their machines.

## Symptom (CLIENT01, after `gpupdate /force`)
| GPO | Result |
|---|---|
| `WKS - Logon Banner` | Applied (direct link) |
| `Default Domain Policy` | Not Applied **(Unknown Reason)** |
| `WKS - LAPS` | Not Applied **(Unknown Reason)** |
| `DOM - Disable LLMNR` | Not Applied **(Unknown Reason)** |

`gpresult` didn't say "blocked by inheritance", only "Unknown Reason". The cause was only visible on the DC side: `Get-GPInheritance` showed `GpoInheritanceBlocked : True`, and the inherited list contained only the Logon Banner.

## Impact
Two security controls silently disappeared from every computer in the OU:
1. **LLMNR re-enabled.** The `EnableMulticast` policy value was removed, so Windows fell back to its default. Machines became exposed to Responder-style hash capture.
2. **LAPS stopped applying.** The local Administrator password was no longer managed by policy.

## Fix, part A: enforce the security baseline
```powershell
Set-GPLink -Name 'DOM - Disable LLMNR' -Target 'DC=corp,DC=jhlab,DC=internal' -Enforced Yes
```
With Block Inheritance **still on**, CLIENT01 applied `DOM - Disable LLMNR` again and `EnableMulticast` returned to `0x0`, while LAPS and the Default Domain Policy stayed blocked. **Enforced overrides Block Inheritance for that one GPO only.** The Enforced link also took top precedence, so it's listed first.

## Fix, part B: remove Block Inheritance, and a fix that didn't take
```powershell
Set-GPInheritance -Target "OU=Workstations,OU=Computers,$base" -IsBlocked No
```
The command **reported** `GpoInheritanceBlocked : No` and listed all four inherited GPOs. But CLIENT01 still received only two GPOs, and a few minutes later both DCs reported the OU as **blocked**.

**Investigation:**
| Evidence | Result |
|---|---|
| `Get-History` | Only one block (7:57:50 PM) and one unblock (8:23:46 PM). No accidental re-run. |
| `gPOptions` on DC02 | **1**, `whenChanged` **7:57:50 PM** |
| `gPOptions` on DC01 | **1**, `whenChanged` **7:58:05 PM** |

Block Inheritance is stored in the OU's **`gPOptions`** attribute (1 = blocked, 0 = not blocked). The break was written on **DC02**, the PDC emulator, where the Group Policy cmdlets write by default, and replicated to DC01 15 seconds later. Neither DC recorded **any change after 7:58 PM**, so the 8:23 PM unblock **was never written to AD**, despite its output. I didn't determine why the cmdlet didn't write.

**Working fix:** set the attribute directly on the PDC:
```powershell
Set-ADOrganizationalUnit "OU=Workstations,OU=Computers,$base" -Server DC02 -Replace @{gPOptions=0}
repadmin /syncall /AdeP
```

## Verification
| Check | Result |
|---|---|
| DC02 `gPOptions` | **0**, changed 8:35:56 PM |
| DC01 `gPOptions` | **0**, changed 8:36:11 PM (replicated) |
| `GpoInheritanceBlocked` | False |
| CLIENT01 Applied GPOs | DOM - Disable LLMNR, WKS - Logon Banner, WKS - LAPS, Default Domain Policy |
| `EnableMulticast` | `0x0` |

## Final configuration (kept)
- Block Inheritance **off** on the Workstations OU.
- `DOM - Disable LLMNR` link **Enforced** at the domain root, so no OU owner can opt out of the security baseline again.

## Lessons
- **Block Inheritance removes everything above the OU,** including security baselines, and `gpresult` only says "Unknown Reason."
- **Enforce security-baseline links.** Enforced overrides Block Inheritance and takes top precedence.
- **Verify a fix independently.** A command's own output isn't proof. Reading the raw attribute and its change time on each DC showed the unblock had never happened.
- **Group Policy cmdlets write to the PDC emulator,** so check that DC first when a change doesn't seem to apply.

## Interview answer
**"Some GPOs stopped applying to one OU. How do you troubleshoot?"**
> I run `gpresult` on an affected machine, and if inherited GPOs show "Unknown Reason", I check the OU with `Get-GPInheritance` for Block Inheritance. Block Inheritance stops every GPO linked above the OU unless its link is Enforced. In my lab it silently removed LLMNR hardening and LAPS from every workstation. I enforced the security baseline link so it can't be blocked again, then removed the block. When the unblock didn't take effect, I read the OU's `gPOptions` attribute and `whenChanged` on each DC and found the change had never been written, despite the cmdlet reporting success. Setting the attribute directly on the PDC emulator fixed it.

## Screenshots
**Symptom:**
![breakfix-g3-symptom](../screenshots/breakfix-g3-symptom.png)

**Enforced link overrides Block Inheritance:**
![breakfix-g3-enforced](../screenshots/breakfix-g3-enforced.png)

**Fixed:**
![breakfix-g3-fixed](../screenshots/breakfix-g3-fixed.png)

**DC verification (gPOptions = 0 on both DCs):**
![breakfix-g3-verify-dc](../screenshots/breakfix-g3-verify-dc.png)
