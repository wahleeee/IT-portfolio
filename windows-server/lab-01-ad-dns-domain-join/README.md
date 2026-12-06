# Lab 01: Build a Domain Controller, Join a Client, and Troubleshoot DNS

**Date:** December 6, 2026

## Goal

Build a two-VM Active Directory lab: promote a Windows Server 2022 Domain Controller, join a client to the domain, then break DNS and fix it to confirm that domain joins depend on internal DNS.

## Environment

| Item | Detail |
|------|--------|
| Host | Windows PC (Ryzen 7 9800X3D, 64 GB RAM) |
| Hypervisor | VirtualBox |
| VMs | Two Windows Server 2022 Standard Evaluation |
| DC01 | Server Core, 4 GB RAM / 2 vCPU |
| CLIENT01 | Desktop Experience, 4 GB RAM / 2 vCPU |
| Network | VirtualBox Internal Network `labnet` (isolated, no gateway) |
| Domain | lab.local |

## Network plan

| Host | IP | DNS | Notes |
|------|-----|-----|-------|
| DC01 | 192.168.50.10/24 | 192.168.50.10 (itself) | Domain Controller and DNS server |
| CLIENT01 | 192.168.50.20/24 | 192.168.50.10 | Domain member after join |

No default gateway. The lab is isolated on `labnet`.

## Steps

### DC01

Configure a static IP and point DNS at itself:

```powershell
New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress 192.168.50.10 -PrefixLength 24
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 192.168.50.10
```

Rename the server and reboot:

```powershell
Rename-Computer -NewName DC01 -Restart
```

Install AD DS and promote the server to a new forest:

```powershell
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
Install-ADDSForest -DomainName "lab.local" -InstallDns
```

### CLIENT01

Set a static IP of 192.168.50.20/24 and DNS to 192.168.50.10, then rename the computer. After the reboot, confirm the domain is resolvable and join it:

```powershell
nslookup lab.local
Add-Computer -DomainName lab.local -Credential lab\Administrator -Restart
```

## Break/fix exercise

I unjoined the client and restarted:

```powershell
Remove-Computer -UnjoinDomainCredential lab\Administrator -Restart -Force
```

I then set CLIENT01's DNS to 8.8.8.8 and tried to rejoin. The join failed with:

> The specified domain either does not exist or could not be contacted.

I set DNS back to 192.168.50.10. The error changed to:

> The user name or password is incorrect

That was a typo in the account name (`Admininstrator`). The new error proved DNS was working again. I corrected the typo and rejoined successfully.

## Issues hit and fixes

1. **Windows cannot find the Microsoft Software License Terms.** VirtualBox's unattended install ran with a blank product key and no edition selected. I created the VM with no ISO attached (skipped unattended install), attached the ISO afterward, and installed manually.

2. **`parameter InterfaceAlias specified more than once`.** I had pasted two PowerShell commands on one line. Running them separately fixed it.

3. **CLIENT01 also had 192.168.50.10 marked (Duplicate).** I removed the extra address:

   ```powershell
   Remove-NetIPAddress -IPAddress 192.168.50.10 -Confirm:$false
   ```

4. **DC01 could not ping CLIENT01.** Windows Firewall blocks ICMP echo by default. I allowed it with:

   ```powershell
   Enable-NetFirewallRule -DisplayName "File and Printer Sharing (Echo Request - ICMPv4-In)"
   ```

## Verification

On CLIENT01, the domain membership check returned `lab.local`:

```powershell
(Get-CimInstance Win32_ComputerSystem).Domain
```

On DC01, the computer account was present:

```powershell
Get-ADComputer -Filter *
```

This listed CLIENT01.

I also confirmed the DC locator SRV record:

```powershell
nslookup -type=SRV _ldap._tcp.dc._msdcs.lab.local
```

## Key takeaways

Domain clients locate Domain Controllers through DNS SRV records, so clients must use the DC (or DHCP-provided internal DNS), never public DNS.

A changing error message is evidence the previous layer is fixed. After I restored internal DNS, the failure shifted from "domain could not be contacted" to a credential typo, which confirmed name resolution was working again.
