# AD-01 — Windows Server 2025 domain controller deployment

[Main README](../README.md) | [Next](02-organizational-units.md)

## 1. Objective

I wanted to build a domain controller from scratch as the foundation for user administration, workstation management and authentication troubleshooting.

## 2. Environment

| Component | Configuration |
|---|---|
| Hypervisor | Oracle VirtualBox |
| OS | Windows Server 2025 Evaluation (Desktop Experience) |
| Hostname | DC01 |
| Resources | 4 GB RAM, 2 vCPUs, 50 GB dynamically allocated disk |
| IPv4 | 192.168.10.10/24 |
| Domain | ad.cyberlab.test |
| NetBIOS | AD |
| Forest/domain functional levels | Windows Server 2025 |

See [NET-01](../02-Networking/01-network-baseline.md) for network configuration.

## 3. Implementation

I created the VM, attached the Windows Server evaluation ISO and installed Desktop Experience. After signing in as the local Administrator, I opened Server Manager and renamed the server to DC01.

![Windows Server installation environment](https://github.com/user-attachments/assets/9944bf01-5a63-442f-aec3-6336376aa5a2)

I verified the hostname using `hostname` and configured a static IP before installing AD DS.

![Server hostname configuration evidence](https://github.com/user-attachments/assets/a2574e00-2891-4003-9b5c-bb688c8de792)

In Server Manager I selected **Manage → Add Roles and Features → Active Directory Domain Services**. After installing the role, I launched the promotion wizard and selected **Add a new forest**, using `ad.cyberlab.test` as the root domain.

I enabled DNS and Global Catalog functionality, selected Windows Server 2025 functional levels, retained the default database and SYSVOL paths and restarted the server after promotion.

![AD DS deployment wizard configuration](https://github.com/user-attachments/assets/286a1a0b-a1ec-4c81-b2c4-817612ff9f6c)

![Domain controller promotion configuration](https://github.com/user-attachments/assets/ef86a349-85c9-4359-86ca-ed623a305f91)

The wizard generated a PowerShell deployment script using `Install-ADDSForest`. I used the GUI, but seeing the generated script helped me understand how deployment could be automated later.

## 4. Validation and evidence

```powershell
Get-ADDomain
Get-ADForest
Resolve-DnsName DC01.ad.cyberlab.test
```

The hostname resolved to 192.168.10.10.

![Active Directory deployment validation evidence](https://github.com/user-attachments/assets/0016f826-c5d8-4e23-933c-8acfd8d931b7)

![DNS resolution validation evidence](https://github.com/user-attachments/assets/b44157b9-a939-4456-a835-7f738c70ed55)

Before moving on to OUs, I also ran:

```powershell
dcdiag /test:DNS
Resolve-DnsName -Type SRV _ldap._tcp.dc._msdcs.ad.cyberlab.test
```

DC01 passed the DNS tests, including the domain-level DNS check, and the SRV query returned dc01.ad.cyberlab.test. This verifies DNS health and domain controller advertisement, not every AD service.

## 5. Troubleshooting and outcome

The isolated network initially produced an APIPA address because there was no DHCP server. I configured a static IP; the details are in [NET-01](../02-Networking/01-network-baseline.md). I later encountered a domain discovery failure while preparing the client, documented in [AD-04](04-domain-join-and-troubleshooting.md).

DC01 now provides directory and DNS services for the lab. One thing that stood out to me was how much Active Directory depends on DNS, particularly service records used for locating domain controllers.

[Main README](../README.md) | [Next](02-organizational-units.md)
