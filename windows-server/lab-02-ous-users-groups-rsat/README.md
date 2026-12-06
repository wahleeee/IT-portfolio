# Lab 02: OUs, Users, Groups, and Remote Management with RSAT

**Date:** December 6, 2026

## Goal

Build an Active Directory OU structure modeled on a manufacturing plant, create a user and a security group, then manage the domain remotely from a member server with RSAT instead of logging on to the Domain Controller.

## Environment

Same lab as [Lab 01](../lab-01-ad-dns-domain-join/README.md).

| Item | Detail |
|------|--------|
| Hypervisor | VirtualBox |
| DC01 | Windows Server 2022 Core, 192.168.50.10, Domain Controller and DNS for `lab.local` |
| CLIENT01 | Windows Server 2022 Desktop Experience, 192.168.50.20, joined to `lab.local` |
| Network | VirtualBox Internal Network `labnet` (isolated) |

## OU design

```
lab.local
└── Plant
    ├── Users
    ├── Computers
    ├── R&D
    ├── Maint
    └── Shipping
```

`Users` and `Computers` hold the accounts. I added `R&D`, `Maint`, and `Shipping` to model the departments of a real plant.

## Steps

### DC01: OUs

```powershell
New-ADOrganizationalUnit -Name "Plant" -Path "DC=lab,DC=local"
New-ADOrganizationalUnit -Name "Users" -Path "OU=Plant,DC=lab,DC=local"
New-ADOrganizationalUnit -Name "Computers" -Path "OU=Plant,DC=lab,DC=local"
New-ADOrganizationalUnit -Name "R&D" -Path "OU=Plant,DC=lab,DC=local"
New-ADOrganizationalUnit -Name "Maint" -Path "OU=Plant,DC=lab,DC=local"
New-ADOrganizationalUnit -Name "Shipping" -Path "OU=Plant,DC=lab,DC=local"
```

### DC01: user

The password is entered at a secure prompt, so it never appears in the command or history:

```powershell
New-ADUser -Name "Jane Tech" -SamAccountName jtech -UserPrincipalName jtech@lab.local `
  -Path "OU=Users,OU=Plant,DC=lab,DC=local" `
  -AccountPassword (Read-Host -AsSecureString "Password") -Enabled $true
```

### DC01: group

```powershell
New-ADGroup -Name "Plant-Users" -GroupScope Global -Path "OU=Users,OU=Plant,DC=lab,DC=local"
Add-ADGroupMember -Identity "Plant-Users" -Members jtech
```

### CLIENT01: RSAT

Signed in as `LAB\Administrator`, I installed the AD, Group Policy, and DNS management tools:

```powershell
Install-WindowsFeature RSAT-ADDS, GPMC, RSAT-DNS-Server
```

Then I opened Active Directory Users and Computers:

```powershell
dsa.msc
```

## Verification

From CLIENT01, ADUC showed the `lab.local` domain with the Plant OU and its child OUs, so I could manage the directory remotely without signing in to DC01.

## Issues hit and fixes

1. **"The server is unwilling to process the request"** when creating an OU. My path was `OU=Plant,DC=local`, which is missing `DC=lab`. The distinguished name has to match the domain exactly, so the fix was `OU=Plant,DC=lab,DC=local`. This error is AD's vague way of saying the parent path doesn't exist.

2. **"A positional parameter cannot be found."** I had pasted `New-ADGroup` and `Add-ADGroupMember` on one line. Running them separately fixed it.

3. **Feature name not valid.** I typed `RSTA-ADDS` instead of `RSAT-ADDS`. `Get-WindowsFeature *RSAT*` lists the exact feature names.

4. **ADUC on CLIENT01 said I needed to log on with domain admin rights.** `whoami` showed `client01\administrator`, the local account. I confirmed CLIENT01 was already joined to `lab.local`, so the problem was the login, not the join. Signing in as `LAB\Administrator` (with the `LAB\` prefix) fixed it.

5. **VirtualBox shared clipboard didn't work on DC01.** Even with Guest Additions installed and the clipboard set to bidirectional, pasting into the Server Core VM failed, most likely because the `VBoxTray.exe` helper doesn't start automatically without a desktop shell. I worked around it by managing AD from CLIENT01, which is how it's done in practice anyway.

## Next steps

- Create a "Plant - Logon Banner" GPO and link it to `OU=Computers,OU=Plant,DC=lab,DC=local`.
- Diagnose why that GPO doesn't apply to CLIENT01, using `gpresult /r /scope computer`, `Get-ADComputer CLIENT01`, and `Get-GPInheritance`.

## Key takeaways

- Distinguished names must match the domain exactly. `DC=local` alone is not `lab.local`.
- Check who you're signed in as with `whoami` before blaming the tool.
- Manage AD remotely with RSAT rather than logging on to Domain Controllers.
