# Introduction 

In today's interconnected world, where digital threats loom large and regulatory requirements continue to tighten, the importance of network segmentation within office environments cannot be overstated. Network segmentation involves dividing a computer network into smaller subnetworks or segments to enhance security, streamline compliance efforts, and ensure user consistency. From safeguarding sensitive data to minimizing the impact of potential breaches, the implementation of network segmentation addresses multifaceted challenges across security, compliance, and user experience realms. 

## Security
Network segmentation acts as a vital defense mechanism against cyber threats by limiting the lateral movement of attackers within a network. By partitioning the network into distinct segments, organizations can create barriers that restrict unauthorized access to critical systems and sensitive data. In the event of a security breach, segmentation helps contain the impact, preventing attackers from traversing the entire network and minimizing potential damage. Furthermore, it enables the implementation of targeted security measures, such as firewalls, intrusion detection systems, and access controls, tailored to the specific needs and risk profiles of each segment. This granular approach to security enhances overall resilience and reduces the likelihood of successful cyberattacks.

## Compliance
Compliance with industry regulations and data protection laws is a top priority for organizations across various sectors. Network segmentation facilitates compliance efforts by facilitating the enforcement of regulatory requirements at a segment level. For instance, segments containing sensitive personal information subject to regulations like GDPR or PCI can be isolated and subjected to stringent access controls and encryption protocols. By aligning segmentation strategies with compliance mandates, organizations can demonstrate adherence to legal obligations, mitigate regulatory risks, and avoid potential penalties or sanctions.

## User Consistency
Consistency in user experience and access privileges is essential for productivity and user satisfaction. Network segmentation helps maintain user consistency by ensuring that employees, regardless of their location or device, can access the resources and applications they need without encountering unnecessary restrictions or security vulnerabilities. By segmenting the network based on user roles, departments, or functions, organizations can tailor access policies and permissions to align with job responsibilities and business requirements. This approach not only enhances productivity but also strengthens security by reducing the likelihood of unauthorized access attempts or data breaches resulting from misconfigured access controls.

# Considerations

One concern often raised when considering network segmentation is the potential increase in administrative overhead. Assigning users to specific network segments based on their roles or departments may seem like a daunting task, particularly in large organizations with numerous employees and complex network architectures. This process can involve manual configuration of network switches, access control lists, and user permissions, which can be time-consuming and prone to errors. Moreover, as employee roles evolve or organizational structures change, maintaining accurate network assignments can become a recurring challenge for IT administrators.

However, while initial setup and ongoing management of network assignments do require a degree of administrative effort, the benefits of network segmentation typically outweigh the associated overhead. By investing time and resources into effective segmentation strategies, organizations can significantly enhance their security posture, regulatory compliance, and overall network performance. Moreover, advancements in networking technologies and automation tools have made it increasingly feasible to streamline and automate the process of user network assignments.

Dynamic VLAN Assignment (DVA) is a solution that addresses the administrative overhead associated with user network assignments by automating the process. DVA dynamically assigns users to specific VLANs (Virtual Local Area Networks) based on predefined policies or conditions, such as user authentication credentials, device type, or location. This automation eliminates the need for manual configuration and enables IT administrators to enforce network segmentation seamlessly across the organization.

With DVA, when a user or device connects to the network, the network infrastructure automatically detects relevant attributes and assigns the appropriate VLAN accordingly. For example, employees logging in with their credentials may be assigned to VLANs corresponding to their department or role, while guest devices are placed in a separate VLAN with limited access. This dynamic approach not only reduces administrative burden but also enhances security by ensuring that users are consistently placed in the appropriate network segment based on real-time criteria.

Additionally, DVA facilitates scalability and agility within the network infrastructure, allowing organizations to adapt quickly to changing user requirements or business needs without manual intervention. By leveraging DVA alongside other network segmentation techniques, organizations can achieve robust security, compliance, and manageability while minimizing administrative overhead and maximizing operational efficiency.

# Sounds great, but how?

Leveraging technologies such as Network Policy Server (NPS), Microsoft's implementation of a Remote Authentication Dial-in User Service (RADIUS) Server, and network infrastructure supporting 802.1x authentication, DVA offers a streamlined method for enforcing granular access controls within the network environment.

## Network Policy Server (NPS)

### Overview

Network Policy Server is a component of the Windows Server operating system that allows for the creation and enforcement of network access policies. It serves as a RADIUS server, enabling centralized authentication, authorization, and accounting for network access. To implement DVA, you would configure NPS to communicate with your network switches, and access points acting as the intermediary for user authentication and VLAN assignment.

Dynamic VLAN Assignment (DVA) relies on three primary components: the supplicant, the authenticator, and the authentication server, also known as the RADIUS server.

* The supplicant, such as a laptop or smartphone, initiates the request for network access. 
* The authenticator, which includes devices like VPN servers, switches, and access points, facilitates communication between the supplicant and the authentication server.
* The authentication server, referred to as the Network Policy Server (NPS) in Windows environments, verifies the supplicant's credentials and manages the dynamic assignment of VLANs based on predefined policies.

### High Availability

![RADIUS Flow Diagram](https://github.com/PSScriptSquad/Wiki/assets/51250006/4ada743f-a90a-43e6-a4d7-6ab926329aad)

Ensuring seamless and uninterrupted authentication services demands a robust redundancy strategy for the authentication server. In the face of server failures or maintenance, Active-Active redundant systems provide failover capabilities, guaranteeing continuous access to network resources. This redundancy extends across the entire RADIUS infrastructure, comprising six servers: two each for RADIUS Proxy, RADIUS Authentication, and 2FA.

All RADIUS clients within the network infrastructure are routed to these redundant proxies. Connection request policies are then established on the NPS Proxy servers to manage the distribution of RADIUS traffic among the authentication and 2FA servers. However, native support for synchronizing configurations across these redundant servers and proxies is lacking in Windows.

To overcome this challenge, a meticulous approach was adopted. Initially, a PowerShell script was employed to export the NPS configuration from the primary authentication server to the secondary. This script ran on the secondary server, scheduled to execute at 15-minute intervals, ensuring regular synchronization of policies. However, an unforeseen issue occurred when the primary server crashed, causing the secondary server to copy and import an empty policy.

To remedy this issue, a new script was devised. This revised script, still operating on the secondary server, was configured to copy configurations to the primary server, thus ensuring robust redundancy without the risk of data loss or policy corruption.

```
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




### Configuration Summary

After traffic aligns with a suitable connection request policy, it proceeds to the network policies, akin to firewall rules, where connections are scrutinized from top to bottom. If no match is found, the traffic is dropped. Network policies constitute the crux of RADIUS server configuration, housing directives from various RADIUS clients. To prevent inadvertent matching of authorization attempts with incorrect network policies, we employ unique RADIUS attributes in the conditions field, ensuring precise client-policy alignment. Typically, the NAS Identifier serves as this unique attribute. Conditions within the network policy encompass NAS port type, defining the OSI model layer 1 type, Active Directory security group constraints, authorization types, and more. 

Authentication can pose challenges as the supplicant can only transmit one set of credentials at a time. To address this limitation, we've devised a workaround, exemplified in our wired dynamic VLAN assignment setup. Here, two network policies are employed—one for the computer and another for the user. Through a configured supplicant, designated as "Authentication Mode: user or computer," and with "This network uses a different VLAN for authentication" enabled under Single Sign-On, the computer authenticates prior to user login, allowing for updates and group policy to take effect upon boot. Subsequently, upon user login, authentication occurs, and the user is directed to their designated role-based VLAN.

### Example Configuration 
#### RADIUS Proxy

This configuration is mirrored onto the other RADIUS Proxy server through a PowerShell script found in a subsequent section, ensuring high availability. 

* Connection Request Policies
    * Ethernet DAV Yealink Phones
        * Conditions
            * Calling Station ID: 00-15-65*
            * Client Friendly Name:SwitchStack0
            * Client IPv4 Address: 10.3.200.1
            * NAS Port Type: Ethernet
        * Settings
            * Authentication Provider Name: Primary
            * Accounting Provider Name: Primary
    * Ethernet DVA
        * Conditions
            * Client Friendly Name: SwitchStack0
            * Client IPv4 Address: 10.3.200.1
            * NAS Port Type: Ethernet
        * Settings
            * Authentication Provider Name: Primary
            * Accounting Provider Name: Primary
    * Wireless DVA
        * Conditions
            * Called Station ID:   :SSID$
            * Client IPv4 Address: ^10\.3\.200\.(5[0-9])$
            * NAS Port Type: Wireless – Other OR Wireless – IEEE 802.11
        * Settings
            * Authentication Provider Name: Primary
            * Accounting Provider Name: Primary
