# Cybersecurity & Systems Administration Home Lab

I work in IT support, and I started this lab to get more hands-on experience with the systems I encounter at work. I wanted to understand what happens behind the scenes when a computer joins a domain, a user authenticates, or a network or Group Policy issue affects a workstation.

I'm building a small Windows environment from scratch, configuring its services and working through problems as they come up. My current focus is Windows Server, Active Directory, networking, PowerShell and infrastructure troubleshooting. Security monitoring is a future phase.

## Lab architecture

```mermaid
flowchart TB
    subgraph HOST[Physical host - 32 GB RAM]
        subgraph VBOX[Oracle VirtualBox]
            DC["DC01<br/>Windows Server 2025<br/>AD DS and DNS<br/>192.168.10.10/24"]
            LAN["Isolated internal network<br/>192.168.10.0/24<br/>No default gateway"]
            PC["CLIENT01<br/>Windows 11<br/>Domain joined<br/>192.168.10.20/24"]
            DC --- LAN --- PC
        end
    end
    PC -. DNS and domain services .-> DC
```

| Component | Configuration |
|---|---|
| Hypervisor | Oracle VirtualBox |
| Domain | ad.cyberlab.test |
| Domain controller | DC01 — Windows Server 2025 Evaluation |
| Workstation | CLIENT01 — Windows 11 |
| DNS | DC01 (192.168.10.10) |
| Network | VirtualBox Internal Network, 192.168.10.0/24 |

## Project index

| Project | What I worked on | Status |
|---|---|---|
| [AD-01 — Domain controller deployment](01-Active-Directory/01-domain-controller-setup.md) | AD DS, DNS, validation | Completed |
| [AD-02 — Organizational units](01-Active-Directory/02-organizational-units.md) | OU structure and PowerShell verification | Completed |
| [AD-03 — Windows 11 deployment](01-Active-Directory/03-client01-setup.md) | VM setup and connectivity | Completed |
| [AD-04 — Domain join and troubleshooting](01-Active-Directory/04-domain-join-and-troubleshooting.md) | Domain discovery, trust and account provisioning | Completed |
| [AD-05 — Group Policy management](01-Active-Directory/05-group-policy-management.md) | Workstation lock policy and policy verification | Initial exercise completed |
| [NET-01 — Network baseline](02-Networking/01-network-baseline.md) | Static addressing, DNS, network isolation | Completed |
| [AD-06 — Infrastructure health validation](01-Active-Directory/06-infrastructure-health-validation.md) | Service diagnostics, event-log investigation, domain password recovery and client validation | Completed |

## Progress and next steps

- [x] Deploy Windows Server and configure AD DS and DNS.
- [x] Validate DNS and domain controller discovery.
- [x] Create an OU structure and standard domain user.
- [x] Deploy and join Windows 11 to the domain.
- [x] Investigate domain discovery and secure channel failures.
- [x] Configure an initial workstation Group Policy and verify application.
- [x] Establish an infrastructure health baseline and validate domain password recovery.
- [ ] Validate standard-user access and group permissions in more detail.
- [ ] Simulate additional DNS, authentication and network faults.
- [ ] Expand into DHCP, routing and network segmentation.
- [ ] Introduce security monitoring and investigate security events.

## Where to start

[AD-04](01-Active-Directory/04-domain-join-and-troubleshooting.md) covers the troubleshooting side of the lab. [NET-01](02-Networking/01-network-baseline.md) explains how the environment is connected.

I'm documenting both the successful configurations and the issues I encounter. Where I haven't confirmed a root cause, I make that distinction rather than assuming a fix worked.
