# 03 — Windows 11 Client Setup and Network Configuration

## Overview

After setting up my Windows Server 2025 domain controller (DC01) and configuring Active Directory, my next step was to create a Windows 11 client machine that could communicate with the server.

The idea was to simulate a basic company environment where employees use Windows workstations connected to a central Active Directory domain.

I wanted to understand the process beyond just following installation steps, especially how the networking works between a workstation and a domain controller.

I ran into a few issues while configuring CLIENT01, particularly with VirtualBox networking and some PowerShell commands. Working through them helped me understand why certain configurations are necessary.

## Lab Environment

| Component | Configuration |
|---|---|
| Virtualization platform | Oracle VirtualBox |
| Domain Controller | DC01 — Windows Server 2025 |
| Client Machine | CLIENT01 — Windows 11 |
| Domain | ad.cyberlab.test |
| DC01 IP Address | 192.168.10.10 |
| CLIENT01 IP Address | 192.168.10.20 |
| Subnet Prefix | /24 |
| CLIENT01 DNS Server | 192.168.10.10 |
| Network Type | VirtualBox Internal Network |

Both virtual machines are running on my personal laptop, which I previously upgraded to 32 GB RAM to support virtualization.

## 1. Creating CLIENT01

I started by creating a new virtual machine in VirtualBox and installing Windows 11.

For the client machine, I allocated:

- 4 GB RAM
- 2 virtual CPUs
- Approximately 60 GB of virtual disk space
- EFI and TPM support

During the Windows installation, I created a local administrator account called `LabAdmin`.

At this stage, CLIENT01 was still a standalone Windows computer. It wasn't connected to my Active Directory domain.

I wanted to get the workstation configured properly and confirm network communication with DC01 before attempting to join the domain.

## 2. Understanding the VirtualBox Network Configuration

This was one of the parts that initially confused me.

When I checked the network configuration on CLIENT01, I noticed that the machine had an IP address of:

`10.0.2.15`

I learned that this address was being assigned through VirtualBox's NAT network configuration.

NAT allows a virtual machine to access external networks through the host computer, but that wasn't the network setup I wanted for this lab.

My goal was to have DC01 and CLIENT01 communicate through an isolated virtual network.

### The issue I encountered

I initially struggled to find the Internal Network setting.

I was looking around the Windows network settings and couldn't find the option I needed.

I eventually realized that this wasn't a setting I needed to change inside Windows. I had to configure it through VirtualBox Manager.

The correct location was:

`VirtualBox Manager → CLIENT01 → Settings → Network → Adapter 1`

I changed the adapter from NAT to Internal Network and made sure CLIENT01 was connected to the same internal network as DC01.

### What I learned

VirtualBox controls how the virtual machine is connected to the network, while Windows manages the IP configuration inside the machine.

These are two different things.

I also learned that Internal Network allows virtual machines attached to the same named virtual network to communicate without placing them directly on my home network.

This gives me a safer environment for practising network configuration and troubleshooting.

## 3. Configuring CLIENT01's Static IP Address

After switching CLIENT01 to the Internal Network, I checked its network settings again.

This time, the workstation had an address beginning with:

`169.254.x.x`

I learned that this was an APIPA address.

Windows can assign an Automatic Private IP Address when it cannot obtain an address from a DHCP server.

Since I hadn't configured DHCP for my lab, this made sense.

I needed to assign CLIENT01 a static IP address manually.

### IP configuration

I used the following settings:

| Setting | Value |
|---|---|
| IP Address | 192.168.10.20 |
| Subnet Prefix | /24 |
| Subnet Mask | 255.255.255.0 |
| DNS Server | 192.168.10.10 |
| Default Gateway | Not configured |

I opened PowerShell as Administrator and configured the IP address:

```powershell
New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress 192.168.10.20 -PrefixLength 24
```

Then I configured CLIENT01 to use DC01 as its DNS server:

```powershell
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 192.168.10.10
```

This was important because DC01 was hosting the DNS service for my Active Directory domain.

I also learned that a default gateway wasn't necessary for communication between these two machines because they were on the same subnet.

## 4. PowerShell Command Issues

I made a few mistakes while entering the configuration commands.

For example, when configuring the DNS server, I initially entered the command incorrectly by putting a space between `Set` and `-DnsClientServerAddress`.

PowerShell interpreted this differently and returned an error.

The correct command was:

```powershell
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 192.168.10.10
```

This reminded me that PowerShell commands follow a specific structure and that even small syntax mistakes can change what a command does.

Another thing I ran into was the PowerShell continuation prompt (`>>`).

While trying to run multiple network tests, I accidentally included the `>>` characters as part of my commands.

That produced parser and redirection errors.

I eventually understood that `>>` wasn't something I was supposed to type as part of the command in that situation.

Running the commands individually made it easier to see what each one was doing and identify mistakes.

## 5. Verifying the IP Configuration

After configuring the IP address and DNS server, I checked the network settings using:

```powershell
Get-NetIPConfiguration
```

The output confirmed:

- CLIENT01 IP address: `192.168.10.20`
- DNS server: `192.168.10.10`
- Network adapter: Ethernet

I also used:

```powershell
Get-NetIPAddress -InterfaceAlias "Ethernet" -AddressFamily IPv4
```

This allowed me to confirm that the subnet prefix was `/24`.

One thing I learned was that `/24` represents the subnet mask `255.255.255.0`.

With DC01 using `192.168.10.10/24` and CLIENT01 using `192.168.10.20/24`, both machines were configured within the same IPv4 subnet.

## 6. Testing Connectivity Between CLIENT01 and DC01

Once the IP configuration was complete, I wanted to make sure the two machines could actually communicate.

Having the correct IP settings doesn't automatically prove that network communication is working.

I used PowerShell to test connectivity to the DNS and LDAP services running on DC01.

### DNS connectivity

```powershell
Test-NetConnection 192.168.10.10 -Port 53
```

Result:

```text
RemoteAddress    : 192.168.10.10
RemotePort       : 53
SourceAddress    : 192.168.10.20
TcpTestSucceeded : True
```

### LDAP connectivity

```powershell
Test-NetConnection 192.168.10.10 -Port 389
```

Result:

```text
RemoteAddress    : 192.168.10.10
RemotePort       : 389
SourceAddress    : 192.168.10.20
TcpTestSucceeded : True
```

Both tests were successful.

This confirmed that CLIENT01 could reach the tested TCP services on DC01.

I learned that port 53 is used by DNS, while port 389 is commonly used by LDAP, which Active Directory uses for directory operations.

## 7. Testing DNS Resolution

I also wanted to confirm that CLIENT01 could resolve DC01's hostname rather than relying only on its IP address.

I ran:

```powershell
Resolve-DnsName DC01.ad.cyberlab.test
```

The command returned:

```text
Name       : DC01.ad.cyberlab.test
QueryType  : A
IPAddress  : 192.168.10.10
```

This confirmed that DNS resolution was functioning.

CLIENT01 could resolve the domain controller's hostname to the correct IP address.

It also helped me understand why DNS configuration is so important in Active Directory environments.

A workstation needs to be able to locate the domain controller and the services associated with the domain.

## 8. Key Takeaways

This part of the lab helped me better understand some of the networking concepts I've encountered while working in IT support.

A few things stood out to me:

- VirtualBox network configuration and Windows IP configuration are different.
- NAT and Internal Network serve different purposes.
- An APIPA address can indicate that a computer hasn't received an IP address from DHCP.
- Computers on the same subnet can communicate without a default gateway, provided the network path and required services are available.
- Active Directory relies heavily on DNS.
- Successful network configuration should always be followed by connectivity testing.
- PowerShell syntax matters, and error messages can sometimes point to a simple typing mistake rather than a bigger technical issue.

I also got more comfortable using commands like `Get-NetIPConfiguration`, `Get-NetIPAddress`, `Test-NetConnection` and `Resolve-DnsName`.

Rather than just memorizing the commands, I'm trying to understand when and why I would use them during troubleshooting.

<img width="972" height="617" alt="Screenshot 2026-11-10 222723" src="https://github.com/user-attachments/assets/b42491ff-b4ac-49c5-95e4-fcd8d83bec86" />

<img width="965" height="513" alt="Screenshot 2026-11-26 043616" src="https://github.com/user-attachments/assets/9a499c5b-9974-4dcc-a85d-8e9a666b8bec" />

<img width="1008" height="628" alt="Screenshot 2026-10-19 165135" src="https://github.com/user-attachments/assets/8b9675ee-2a93-42c0-916f-3223291df8da" />


## 9. Next Steps

With CLIENT01 installed, configured and communicating with DC01, my next step was to join the workstation to my Active Directory domain.

That process introduced a different set of challenges involving domain controller discovery and the workstation's secure channel.

I'll cover those issues and how I investigated them in the next part of my documentation.

**Next:** [04 — Domain Join and Troubleshooting](04-domain-join-and-troubleshooting.md)
