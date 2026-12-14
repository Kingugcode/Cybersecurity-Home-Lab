# AD-02 — Active Directory organizational units

[Main README](../README.md) | [Previous](01-domain-controller-setup.md) | [Next](03-client01-setup.md)

## 1. Objective

After deploying DC01, I wanted to establish a logical directory structure before creating accounts, joining computers and applying Group Policy. I first validated DNS as documented in [AD-01](01-domain-controller-setup.md).

## 2. Implementation

Using Active Directory Users and Computers (`dsa.msc`), I created a parent OU named CyberLab with four child OUs:

```text
CyberLab
├── Users
├── Groups
├── Workstations
└── Servers
```

![CyberLab organizational unit hierarchy in ADUC](https://github.com/user-attachments/assets/28a9912d-859e-4bf1-a723-934e59f39c78)

## 3. Validation and evidence

Rather than relying only on the graphical interface, I used PowerShell to verify the structure:

```powershell
Get-ADOrganizationalUnit -Filter * |
    Select-Object Name, DistinguishedName
```

The output included all four child OUs. For example:

```text
OU=Workstations,OU=CyberLab,DC=ad,DC=cyberlab,DC=test
```

![PowerShell output showing OU names and distinguished names](https://github.com/user-attachments/assets/6b164cfc-99e6-483f-b2c2-276dbb54e15a)

## 4. Outcome

One thing that stood out was the difference between an OU and a security group. OUs organize directory objects and help with Group Policy targeting and delegated administration. Security groups are commonly used to assign permissions.

I later moved CLIENT01 into the Workstations OU and created a standard user in the Users OU, as documented in [AD-04](04-domain-join-and-troubleshooting.md). More detailed group and permission testing is planned.

[Main README](../README.md) | [Previous](01-domain-controller-setup.md) | [Next](03-client01-setup.md)
