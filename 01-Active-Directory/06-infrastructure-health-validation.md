# AD-06 — Infrastructure health validation

[Main README](../README.md) | [Previous](../02-Networking/01-network-baseline.md)

Completed: December 24, 2026

## 1. Objective

Before expanding into routing and network segmentation, I wanted to establish a healthy infrastructure baseline and practise interpreting diagnostic results rather than assuming that every logged error represents an Active Directory outage.

## 2. Environment

An isolated virtual Windows Server 2025 and Windows 11 domain lab. Network addressing, domain identifiers and account details are omitted from this project.

## 3. Domain controller validation

I inspected the local IP configuration and ran the following diagnostic commands:

```powershell
Get-Service NTDS,DNS,Netlogon,KDC,DFSR,ADWS
dcdiag /q
dcdiag /test:DNS /DnsBasic
dcdiag /test:Advertising
dcdiag /test:NetLogons
```

All six essential services were running. The initial diagnostic reported a SystemLog failure, so I investigated the event descriptions instead of making unnecessary changes.

| Finding | Assessment |
|---|---|
| KDC Event ID 7 with a blank account name and lookup type 0x108 | Matches a documented Windows Server 2025 issue that Microsoft says does not impact functionality when the account name is blank. |
| Secure Boot Event ID 1796 (DBX and SBAT) | Firmware security update errors; deferred for a later security-hardening exercise. |

The targeted DNS, Advertising and NetLogons tests passed. The SystemLog finding was investigated, not recorded as a clean pass.

References:
- [Microsoft — Windows Server 2025 KDC Event ID 7](https://learn.microsoft.com/en-us/troubleshoot/windows-server/windows-security/event-id-7-on-domain-controllers)
- [Microsoft — Secure Boot update events](https://support.microsoft.com/en-gb/servicing/os/windows/2022/06/secure-boot-db-and-dbx-variable-update-events)

## 4. Client validation and troubleshooting

During validation, I recovered access to a lab domain account by resetting its password through Active Directory Users and Computers. I confirmed successful sign-in and validated the workstation's trust relationship, network configuration, DNS resolution and Group Policy.

```powershell
whoami
Test-ComputerSecureChannel -Verbose
ipconfig /all
gpresult /r
```

I also verified DNS hostname resolution. No domain rejoin was necessary.

## 5. Validation and evidence

| Check | Result |
|---|---|
| Six essential AD services | Running |
| DCDIAG SystemLog | Exceptions reviewed |
| DNS, Advertising and NetLogons | Passed |
| Domain authentication after password recovery | Passed |
| Client secure channel | Passed |
| Client network configuration and DNS resolution | Passed |
| Group Policy application | Passed |

Screenshots to be added (with account identifiers and other personal details redacted):

- Domain controller service status.
- Targeted diagnostic results.
- Client trust and DNS validation.

## 6. Outcome

Established an operational infrastructure baseline before network segmentation. Practised differentiating service health from event-log findings, researching known Windows Server issues, recovering domain access and validating authentication after a password reset.

Next: virtual networking, routing and VLAN segmentation.

[Main README](../README.md) | [Previous](../02-Networking/01-network-baseline.md)
