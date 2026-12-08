# Domain Joining and Active Directory Troubleshooting

## Overview

For this part of my home lab, I joined my Windows 11 workstation (CLIENT01) to the Active Directory domain I previously configured on Windows Server 2025.

I also encountered several issues along the way, which gave me an opportunity to practise troubleshooting rather than just following the setup instructions.

## Lab Environment

| Component | Configuration |
|---|---|
| Domain Controller | DC01 — Windows Server 2025 |
| Workstation | CLIENT01 — Windows 11 |
| Domain | ad.cyberlab.test |
| DC01 IP | 192.168.10.10 |
| CLIENT01 IP | 192.168.10.20 |
| Virtualization | VirtualBox |
| Networking | Internal Network |

## 1. Domain Controller Discovery Failure

When I initially attempted to discover my domain controller using:

```powershell
nltest /dsgetdc:ad.cyberlab.test
```

I received:

```text
ERROR_NO_SUCH_DOMAIN (1355)
```
<img width="948" height="172" alt="Screenshot 2026-12-04 004452" src="https://github.com/user-attachments/assets/75158c26-9bce-4d42-abb4-0faa618fd429" />


I attempted to investigate using DNS SRV records, but the DNS query timed out.

Eventually, I realized DC01 wasn't running.

After starting the domain controller, I repeated the checks and successfully located DC01.

**Lesson learned:** Before investigating complex networking or Active Directory problems, confirm that the required servers and services are actually available.

## 2. Joining CLIENT01 to the Domain

Once domain controller discovery succeeded, I joined CLIENT01 to:

`ad.cyberlab.test`

I then verified domain membership using:

```powershell
Get-CimInstance Win32_ComputerSystem |
Select-Object Name, Domain, PartOfDomain
```

The output confirmed:

```text
CLIENT01  ad.cyberlab.test  True
```

I also signed in using my domain Administrator account.

## 3. Secure Channel Failure

After joining the domain, I ran:

```powershell
Test-ComputerSecureChannel -Verbose
```

<img width="985" height="597" alt="Screenshot 2026-12-04 032742" src="https://github.com/user-attachments/assets/4a287754-2275-42ef-b402-dfaa62126a68" />


It returned `False`, reporting that the secure channel between CLIENT01 and the domain was broken.

I investigated several possible causes.

### Troubleshooting performed

- Confirmed CLIENT01 could communicate with DC01.
- Verified DNS resolution and domain controller discovery.
- Confirmed LDAP port 389 was reachable.
- Checked that Netlogon was running on both machines.
- Verified that the CLIENT01 computer account existed and wasn't disabled.
- Confirmed that SMB port 445 and Kerberos port 88 were reachable.

An earlier secure channel diagnostic returned:

```text
ERROR_NO_LOGON_SERVERS (1311)
```

I also encountered issues using `Get-Credential` while attempting a secure channel repair. I couldn't complete that repair through the credential prompt.

## 4. Successful Trust Verification

I later ran:

```powershell
nltest /sc_verify:ad.cyberlab.test
```

The command returned:

```text
Trusted DC Connection Status = 0 NERR_Success
Trust Verification Status = 0 NERR_Success
```

<img width="1017" height="706" alt="Screenshot 2026-12-08 024607" src="https://github.com/user-attachments/assets/4a4620dc-22c0-4af8-aa1c-ef6be186847b" />


I then repeated:

```powershell
Test-ComputerSecureChannel -Verbose
```

This time, it returned `True`.

The secure channel was functioning again.

I couldn't conclusively establish the original root cause. However, the verification process helped me understand the difference between network connectivity, domain discovery and workstation trust.

## 5. Organizing the Workstation in Active Directory

Using Active Directory Users and Computers (`dsa.msc`), I located CLIENT01 in the default Computers container.

I moved it into my existing organizational structure:

`CyberLab → Workstations`

This will allow me to target workstation-specific Group Policies later.

## 6. Creating a Domain User

I created a standard domain user account named Anthony Ugo in my existing Users OU.

This was my first practical exercise in provisioning an employee account using Active Directory.

My next objective is to test domain authentication using this account and explore how its permissions differ from an administrator account.

<img width="770" height="512" alt="Screenshot 2026-12-08 032824" src="https://github.com/user-attachments/assets/6074f3d6-7bb4-47cc-947d-4665d8349844" />


## Key Takeaways

- Domain membership does not automatically mean the secure channel is healthy.
- DNS is essential to Active Directory domain controller discovery.
- Successful TCP connectivity doesn't necessarily prove authentication is working.
- Local Administrator and Domain Administrator accounts serve different purposes.
- PowerShell syntax errors can be mistaken for infrastructure problems.
- Troubleshooting requires validating assumptions before changing configurations.

## Next Steps

- Test standard domain user authentication.
- Configure security groups and local administrative permissions.
- Apply and validate Group Policy.
- Simulate common Active Directory support incidents.
