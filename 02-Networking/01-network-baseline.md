# NET-01 — Network baseline and DNS validation

[Main README](../README.md) | [Previous](../01-Active-Directory/05-group-policy-management.md)

## 1. Objective

I wanted both VMs to communicate on an isolated network without exposing the lab directly to my home network. This exercise covers the network configuration used throughout the Active Directory projects.

## 2. Environment

| Setting | DC01 | CLIENT01 |
|---|---|---|
| OS | Windows Server 2025 | Windows 11 |
| Network | VirtualBox Internal Network | Same Internal Network |
| Adapter | Ethernet | Ethernet |
| IPv4 | 192.168.10.10/24 | 192.168.10.20/24 |
| Subnet mask | 255.255.255.0 | 255.255.255.0 |
| Gateway | None | None |
| DNS | Local DNS service | 192.168.10.10 |

## 3. Implementation and troubleshooting

DC01 initially had an APIPA address (169.254.251.47) because there was no DHCP server. CLIENT01 initially had 10.0.2.15 while attached to VirtualBox NAT.

I switched the client adapter to the same Internal Network as DC01 using VirtualBox Manager → CLIENT01 → Settings → Network → Adapter 1. CLIENT01 then had an APIPA address (169.254.27.204).

![Initial automatic IP addressing evidence](https://github.com/user-attachments/assets/71ee6a2f-1e18-451f-9a72-5195fc7852af)

![Additional addressing evidence from the client setup notes](https://github.com/user-attachments/assets/8b9675ee-2a93-42c0-916f-3223291df8da)

I inspected the adapters:

```powershell
Get-NetAdapter
Get-NetIPAddress -AddressFamily IPv4
```

On DC01:

```powershell
New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress 192.168.10.10 -PrefixLength 24
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 192.168.10.10
```

On CLIENT01:

```powershell
New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress 192.168.10.20 -PrefixLength 24
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 192.168.10.10
```

After DC promotion, I also observed the server using 127.0.0.1 for its local DNS service. Both VMs are on the same subnet, so no default gateway is required for their communication.

I encountered a PowerShell syntax error while entering the DNS command. Removing the unintended space between Set and -DnsClientServerAddress fixed it.

![PowerShell DNS configuration syntax error evidence](https://github.com/user-attachments/assets/b96b61b1-6635-4792-974d-ffbb01aef870)

## 4. Validation and evidence

```powershell
Get-NetIPConfiguration
Get-NetIPAddress -InterfaceAlias "Ethernet" -AddressFamily IPv4
Get-DnsClientServerAddress -InterfaceAlias "Ethernet" -AddressFamily IPv4
```

From CLIENT01:

```powershell
Test-NetConnection 192.168.10.10 -Port 53
Test-NetConnection 192.168.10.10 -Port 389
Resolve-DnsName DC01.ad.cyberlab.test
```

Both TCP tests succeeded. The hostname resolved to 192.168.10.10; an AAAA record was also observed during server-side validation. TCP port 53 connectivity alone doesn't validate UDP DNS or every DNS operation.

![Static IP configuration evidence](https://github.com/user-attachments/assets/7a6cc9ee-1957-48ab-a24f-9b3ef19d9980)

![DNS hostname resolution evidence](https://github.com/user-attachments/assets/df4f5d0c-8a62-4b8d-a8dd-164c5a571b33)

## 5. Outcome

Both machines have verified static addresses and CLIENT01 can reach the tested services on DC01. I learned to distinguish virtual adapter configuration, addressing, DNS resolution and service connectivity.

Further DNS health checks are in [AD-01](../01-Active-Directory/01-domain-controller-setup.md); discovery and trust incidents are in [AD-04](../01-Active-Directory/04-domain-join-and-troubleshooting.md). I plan to expand into DHCP, segmentation and deliberate DNS faults.

[Main README](../README.md) | [Previous](../01-Active-Directory/05-group-policy-management.md)
