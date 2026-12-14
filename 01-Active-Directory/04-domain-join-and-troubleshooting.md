# AD-04 — Domain join and Active Directory troubleshooting

[Main README](../README.md) | [Previous](03-client01-setup.md) | [Next](05-group-policy-management.md)

## 1. Objective

For this part of the lab, I joined CLIENT01 to ad.cyberlab.test and investigated issues involving domain controller discovery and workstation trust. Both machines are on the isolated network described in [NET-01](../02-Networking/01-network-baseline.md).

## 2. Incident 1 — Domain controller discovery failure

**Symptom:** Domain controller discovery returned ERROR_NO_SUCH_DOMAIN (1355).

```powershell
nltest /dsgetdc:ad.cyberlab.test
Resolve-DnsName -Name "_ldap._tcp.dc._msdcs.ad.cyberlab.test" -Type SRV -Server 192.168.10.10
```

The DNS query timed out. At first I thought something was wrong with my DNS configuration, but I realized DC01 wasn't running.

![Initial domain controller discovery error](https://github.com/user-attachments/assets/877d8843-abb6-4ebb-bcbb-4877f7add030)

![Additional domain discovery failure evidence](https://github.com/user-attachments/assets/75158c26-9bce-4d42-abb4-0faa618fd429)

**Confirmed cause and resolution:** DC01 was powered off. I started the VM, allowed services to initialize and repeated the checks. The DNS query returned the domain controller hostname and nltest succeeded.

![Successful domain discovery after DC01 started](https://github.com/user-attachments/assets/0431894a-10bc-410e-9481-111584f9d862)

## 3. Implementation — Domain join

Once discovery succeeded, I joined CLIENT01 to ad.cyberlab.test and verified membership:

```powershell
Get-CimInstance Win32_ComputerSystem |
    Select-Object Name, Domain, PartOfDomain
```

The output confirmed CLIENT01 was a member of the domain. I also signed in using the domain Administrator account.

## 4. Incident 2 — Secure channel verification failure

```powershell
Test-ComputerSecureChannel -Verbose
```

The command returned False. An earlier diagnostic returned ERROR_NO_LOGON_SERVERS (1311). A failed test alone does not establish that the machine account trust is broken.

![Failed secure channel verification](https://github.com/user-attachments/assets/4a287754-2275-42ef-b402-dfaa62126a68)

I checked network connectivity, DNS and domain discovery, Netlogon on both machines, whether the computer account existed and was enabled, and TCP reachability for LDAP (389), SMB (445) and Kerberos (88). I encountered a Get-Credential prompt issue while attempting a repair and couldn't complete that repair.

Later I ran:

```powershell
nltest /sc_verify:ad.cyberlab.test
Test-ComputerSecureChannel -Verbose
```

The trust verification reported NERR_Success and the secure channel test returned True.

![Successful secure channel verification](https://github.com/user-attachments/assets/4a4620dc-22c0-4af8-aa1c-ef6be186847b)

I couldn't conclusively establish the original root cause, so I am not claiming a successful trust repair. The checks confirmed the channel was functioning at the time of retesting.

## 5. Directory administration

I moved CLIENT01 from the default Computers container into CyberLab → Workstations. I also created a standard domain user in the Users OU.

![Standard domain user provisioning in Active Directory](https://github.com/user-attachments/assets/6074f3d6-7bb4-47cc-947d-4665d8349844)

## 6. Outcome

I learned to distinguish network connectivity, domain discovery and workstation trust. A reachable TCP port doesn't necessarily mean authentication is working. Checking server availability before changing settings also saves time.

The next exercise covers [Group Policy](05-group-policy-management.md).

[Main README](../README.md) | [Previous](03-client01-setup.md) | [Next](05-group-policy-management.md)
