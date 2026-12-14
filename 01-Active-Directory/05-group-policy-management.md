# AD-05 — Group Policy management

[Main README](../README.md) | [Previous](04-domain-join-and-troubleshooting.md) | [Next](../02-Networking/01-network-baseline.md)

## 1. Objective

I wanted to see how a workstation setting could be managed centrally through Group Policy. At work I've come across gpupdate /force when troubleshooting network drive access, and I wanted to understand what it actually does rather than just running it.

## 2. Environment

- DC01 — Windows Server 2025, Active Directory and DNS.
- CLIENT01 — Windows 11, joined to ad.cyberlab.test.
- Workstation OU — CyberLab → Workstations.

## 3. Implementation

I configured a workstation lock policy in the lab and applied it through Group Policy.

## 4. Validation

On CLIENT01 I ran a policy refresh and checked the resulting policy information:

```cmd
gpupdate /force
gpresult /r
```

The policy appeared in the Group Policy results, confirming application. The gpresult /r command is an example of how to review the summary; the exact original switches were not recorded here.

The exact policy name, timeout and screenshots still need to be recorded. A timed test of the actual lock behaviour is not documented, so I am distinguishing policy application from verification of the lock behaviour.

## 5. Outcome

I now understand why we run a policy refresh during support troubleshooting. gpupdate /force reapplies policy settings, while gpresult helps check which policies were applied. A policy refresh does not automatically grant access to a share; group membership, authentication and file or share permissions may also need checking.

For a future exercise, I want to work with security groups and drive mapping to connect the lab more closely to the access issues I encounter at work.

[Main README](../README.md) | [Previous](04-domain-join-and-troubleshooting.md) | [Next](../02-Networking/01-network-baseline.md)
