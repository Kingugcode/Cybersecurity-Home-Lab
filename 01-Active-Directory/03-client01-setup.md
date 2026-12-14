# AD-03 — Windows 11 workstation deployment

[Main README](../README.md) | [Previous](02-organizational-units.md) | [Next](04-domain-join-and-troubleshooting.md)

## 1. Objective

After setting up DC01, I wanted to deploy a Windows workstation that could communicate with the server before attempting a domain join. The idea was to simulate a small company environment with centrally managed workstations.

## 2. Environment

| Component | Configuration |
|---|---|
| VM | CLIENT01 |
| OS | Windows 11 |
| Resources | 4 GB RAM, 2 vCPUs, approximately 60 GB disk |
| Virtual hardware | EFI and TPM support |
| Local administrator | LabAdmin |
| IPv4 | 192.168.10.20/24 |
| DNS | 192.168.10.10 |

Both VMs run on my personal laptop, which I upgraded to 32 GB RAM to support virtualization.

## 3. Implementation

I installed Windows 11 in VirtualBox and created a local administrator account during setup. At this point the workstation was not domain joined.

CLIENT01 initially used VirtualBox NAT. I changed its adapter to the same Internal Network as DC01, then configured static IPv4 addressing and DNS. The complete network setup is in [NET-01](../02-Networking/01-network-baseline.md).

## 4. Validation and evidence

```powershell
Get-NetIPConfiguration
Get-NetIPAddress -InterfaceAlias "Ethernet" -AddressFamily IPv4
Test-NetConnection 192.168.10.10 -Port 53
Test-NetConnection 192.168.10.10 -Port 389
Resolve-DnsName DC01.ad.cyberlab.test
```

The client had the expected static IP and DNS server. Both TCP port tests succeeded, and the server hostname resolved to 192.168.10.10.

![Lab configuration evidence from the workstation exercise](https://github.com/user-attachments/assets/b42491ff-b4ac-49c5-95e4-fcd8d83bec86)

![Additional workstation setup evidence](https://github.com/user-attachments/assets/9a499c5b-9974-4dcc-a85d-8e9a666b8bec)

## 5. Troubleshooting and outcome

I initially confused the VirtualBox adapter configuration with the IP settings inside Windows. Working through that helped me understand that the hypervisor controls the virtual network connection while Windows manages its own IP configuration.

CLIENT01 was installed and could reach the tested services on DC01. Those tests did not prove domain authentication was working, so I continued with domain discovery and the domain join in [AD-04](04-domain-join-and-troubleshooting.md).

[Main README](../README.md) | [Previous](02-organizational-units.md) | [Next](04-domain-join-and-troubleshooting.md)
