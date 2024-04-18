## Overview

Network Policy Server (NPS) is a component of the Windows Server operating system that allows for the creation and enforcement of network access policies.  Operating as a RADIUS server, it orchestrates centralized authentication, authorization, and accounting, ensuring a robust framework for network access control. With Network Policy Server (NPS), you can establish and enforce organization-wide network access policies for both authentication and authorization of connection requests. This versatile system accommodates RADIUS client devices, encompassing VPN servers, firewalls, switches, Access Points, and various other devices, enabling authentication against a defined set of policies. These policies not only can grant user authorization but also facilitate manipulation of connection configurations.

The RADIUS authentication process relies on three primary components: the supplicant, the client (authenticator), and the authentication server, also known as the RADIUS server.

* The supplicant, such as a laptop or smartphone, initiates the request for network access. 
* The authenticator, which includes devices like VPN servers, switches, and access points, facilitates communication between the supplicant and the authentication server.
* The authentication server, referred to as the Network Policy Server (NPS) in Windows environments, verifies the supplicant's credentials and manages the dynamic assignment of VLANs based on predefined policies.

## High Availability

Ensuring seamless and uninterrupted authentication services demands a robust redundancy strategy for the authentication server. In the face of server failures or maintenance, Active-Active redundant systems provide failover capabilities, guaranteeing continuous access to network resources. This redundancy extends across the entire RADIUS infrastructure, comprising six servers: two each for RADIUS Proxy, RADIUS Authentication, and 2FA.

![RADIUS Flow Diagram](https://github.com/PSScriptSquad/Wiki/assets/51250006/4ada743f-a90a-43e6-a4d7-6ab926329aad)

All RADIUS clients within the network infrastructure are routed to these redundant proxies. Connection request policies are then established on the NPS Proxy servers to manage the distribution of RADIUS traffic among the authentication and 2FA servers. However, native support for synchronizing configurations across these redundant servers and proxies is lacking in Windows.

### Custom Synchronization

To overcome this challenge, a PowerShell script was employed to export the NPS configuration from the primary authentication server to the secondary. This script ran on the secondary server, scheduled to execute at 15-minute intervals, ensuring regular synchronization of policies. However, an unforeseen issue occurred when the primary server crashed, causing the secondary server to copy and import an empty policy. To remedy this issue, a new script was devised. This revised script, still operating on the secondary server, was configured to copy configurations to the primary server, thus ensuring robust redundancy without the risk of data loss or policy corruption.

```PowerShell
Export-NpsConfiguration -Path C:\TEMP\LocalNPSExportedConfig.xml

$CurrentServerNPS = $env:computername

#Create an NPS Sync Event Source if it doesn't already exist
if (!(get-eventlog -logname "System" -source "NPS-Sync")) {new-eventlog -logname "System" -source "NPS-Sync"}
 
$NPServers = Get-ADGroupMember "RAS and IAS Servers"
$NPServers | ForEach-Object {

	$NPServerName = $_.Name

	if ($NPServerName -ne $CurrentServerNPS) {
	
		#Write an error and exit the script if an exception is ever thrown
		trap {write-eventlog -logname "System" -eventID 1 -source "NPS-Sync" -EntryType "Error" -Message "An Error occured during NPS Sync: $_. Script run from $($MyInvocation.MyCommand.Definition)"; exit}
		
		$NPServerName
		$TargetSession = New-PSSession -ComputerName $NPServerName
Copy-Item -ToSession $TargetSession -Path "C:\TEMP\LocalNPSExportedConfig.xml" -Destination "C:\TEMP\LocalNPSExportedConfig.xml" -Recurse 
		$configExportResult = Invoke-Command -ComputerName $NPServerName -ScriptBlock {
netsh nps export filename = C:\TEMP\BackupNPSExportedConfig.xml exportPSK = yes}
		$configImportResult = Invoke-Command -ComputerName $NPServerName -ScriptBlock {
netsh nps import filename = C:\TEMP\LocalNPSExportedConfig.xml}
	}
#Compose and Write Success Event
$successText = "Network Policy Server Configuration successfully synchronized to $NPServerName.

Export Results: ($NPServerName Backed up NPS configuration to C:\TEMP\BackupNPSExportedConfig.xml)  $configExportResult

Import Results: ($CurrentServerNPS imported the configuration into $NPServerName) 
```

The script above is scheduled to run every 15 minutes via the task scheduler, ensuring smooth synchronization. Here are the prerequisites:

1. Compatibility Check: If you have two different OS versions for NPS, the script must be compatible with the older one.
2. RSAT-AD-PowerShell Addition: If the script isn't running on a Domain Controller, ensure RSAT-AD-PowerShell is added using the command: Add-WindowsFeature RSAT-AD-PowerShell.
3. PowerShell Version Verification: Confirm PowerShell version 5 by executing: $PSVersionTable.PSVersion. For an upgrade, refer to "Windows Management Framework 5.0" via a Windows update (Reboot required).
4. WinRM Utilization: The script relies on Windows Remote Management (WinRM) functioning on port 5985, necessitating its opening on the firewall.
5. Service Account Creation: Establish a service account, such as 'NPSSync,' which should be an Active Directory user and a local administrator for proper execution. While adding it to the Administrators group under the Builtin OU within Active Directory may not be ideal, it's currently the most viable solution. Additionally, ensure this account is included in the Local Administrators group on each RADIUS proxy.

To configure, set the Program/script field to **powershell.exe** and the arguments field to **-noprofile -file "C:\NPS\NPSSync.ps1"** under the actions tab. Under the general tab, select "Run whether user is logged on or not" and "Run with highest privileges." Customize the script for both RADIUS servers and proxies by adjusting the group on line 8. Initially, encountering a DistributedCOM error event 10016 in the logs and script malfunction was common. Following the instructions provided [here](http://cscmblog.blogspot.com/2013/02/dcom-properties-greyed-out-in-windows.html) resolved this issue. Although the instructions didn't explicitly mention it, adding the NPS Sync user to the Launch and Activation Permissions with Local Launch and Local Activation set to allow after modifying registry permissions was crucial. Once completed, revert the registry ownership to NT SERVICE\TrustedInstaller. With these adjustments, NPS Configuration now synchronizes successfully every 15 minutes.

## Configuration Summary

After traffic aligns with a suitable connection request policy, it proceeds to the network policies, akin to firewall rules, where connections are scrutinized from top to bottom. If no match is found, the traffic is dropped. Network policies constitute the crux of RADIUS server configuration, housing directives from various RADIUS clients. To prevent inadvertent matching of authorization attempts with incorrect network policies, we employ unique RADIUS attributes in the conditions field, ensuring precise client-policy alignment. Typically, the NAS Identifier serves as this unique attribute. Conditions within the network policy encompass NAS port type, defining the OSI model layer 1 type, Active Directory security group constraints, authorization types, and more. 

## Configurations

Given the intricacies involved in configuring 802.1x for both wired and wireless networks, each will be allocated its own dedicated page and well as any dependencies.

* #### [Public Key Infrastructure](https://github.com/PSScriptSquad/Wiki/wiki/Public-Key-Infrastructure) 
* #### [Wired Dynamic VLAN Assignment (802.1x)](https://github.com/PSScriptSquad/Wiki/wiki/Wired-Dynamic-VLAN-Assignment-(802.1x))