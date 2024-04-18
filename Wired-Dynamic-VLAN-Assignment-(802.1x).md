## Introduction

Wired Dynamic VLAN Assignment is a networking technology that streamlines network management by automatically assigning VLAN memberships to devices connected via Ethernet cables. Unlike static VLANs, which require manual configuration, dynamic VLAN assignment adapts to network changes in real-time, enhancing scalability and flexibility. By leveraging protocols like IEEE 802.1X and RADIUS authentication, it ensures secure access control while dynamically assigning VLANs based on user or device attributes. This approach optimizes network performance, segregates traffic efficiently, and simplifies administration, particularly in large or dynamic environments. With Wired Dynamic VLAN Assignment, organizations can bolster network security, improve resource allocation, and streamline operations, fostering a more agile and responsive infrastructure.

## Considerations

1. Implementing 802.1X Dynamic VLAN Assignment (DVA) demands meticulous configuration of several key components: the supplicant (user device), authenticator/client (such as Cisco switches), RADIUS Proxy server, RADIUS Authentication servers, PKI infrastructure, Group Policy, and Active Directory. Each of these elements must be carefully orchestrated to ensure seamless operation and robust security. Delving into the configuration process, every step was meticulously crafted with security at the forefront. Drawing from industry standards like Payment Card Industry Data Security Standard (PCI DSS) and Center for Internet Security (CIS) documentation, I established a stringent minimum-security baseline, which serves as the foundation for further enhancing the network's defenses.

2. Deploying [Protected Extensible Authentication Protocol (PEAP)](https://github.com/PSScriptSquad/Wiki/wiki/Protected-Extensible-Authentication-Protocol) with mutual certificate-based authentication offers an exceptionally high level of security. However, a dilemma arises in a scenario akin to a catch-22: if a user's certificate expires and they haven't had the opportunity to automatically renew it, they find themselves unable to access the network to download the new certificate required for connection. Hence, to circumvent this potential issue, I opted for PEAP with EAP-MSCHAP v2 for wired connections.

3. Authentication can pose challenges as the supplicant can only transmit one set of credentials at a time. To address this limitation, we've devised a workaround, exemplified in our wired dynamic VLAN assignment setup. Here, two network policies are employed—one for the computer and another for the user. Through a configured supplicant, designated as "Authentication Mode: user or computer," and with "This network uses a different VLAN for authentication" enabled under Single Sign-On, the computer authenticates prior to user login, allowing for updates and group policy to take effect upon boot. Subsequently, upon user login, authentication occurs, and the user is directed to their designated role-based VLAN.

## Example Configuration 



| VLAN | Membership       | Network       |
| :--- | :--------------- | :------------ |
| 20   | Accounting       | 10.0.20.0/24  |
| 30   | Operations       | 10.0.30.0/24  |
| 40   | Customer service | 10.0.40.0/24  |
| 50   | IT & Developers  | 10.0.50.0/24  |
| 60   | Phones           | 10.0.60.0/24  |
| 70   | Printers         | 10.0.70.0/24  |
| 100  | Computer         | 10.0.100.0/24 |

### RADIUS Proxy Server

This configuration is mirrored onto the other RADIUS Proxy server through a PowerShell script found in a subsequent section, ensuring high availability. 

* Connection Request Policies
    * Ethernet DVA Yealink Phones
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

### RADIUS Authentication Server
* Connection Request Policies
    * Ethernet DVA Yealink Phones
        * Conditions
            * Calling Station ID: 00-15-65*
            * Client IPv4 Address: 10\.3\.210\.170|10\.3\.200\.170
            * NAS IPv4 Address: 10.3.200.1
            * NAS Port Type: Ethernet
        * Settings
            * Override Authentication: Enabled
            * Authentication Method: EAP
            * Extensible Authentication Protocol Method: PEAP (EAP-MSCHAP v2)
    * Ethernet DVA
        * Conditions
            * Client IPv4 Address: 10\.3\.210\.170|10\.3\.200\.170
            * NAS IPv4 Address: 10.3.200.1
            * NAS Port Type: Ethernet
        * Settings
            * Override Authentication: Enabled
            * Authentication Method: EAP
            * Extensible Authentication Protocol Method: PEAP (EAP-MSCHAP v2)
* Network Policies
   * Ethernet DVA Yealink Phones
        * Conditions
            * Allowed EAP Types: PEAP (EAP-MSCHAP v2)
            * Authentication Type: EAP
            * Calling Station ID: 00-15-65*
            * Client IPv4 Address:  10\.3\.210\.170|10\.3\.200\.170
            * NAS IPv4 Address: 10.3.200.1
            * NAS Port Type: Ethernet
            * User Groups: MABPhones
        * Settings
            * Tunnel-Medium-Type: 802
            * Tunnel-Pvt-Group-ID: 60
            * Tunnel-Type: Virtual LANs (VLAN)
   * Ethernet DVA Printers
        * Conditions
            * Allowed EAP Types: PEAP (EAP-MSCHAP v2)
            * Authentication Type: EAP
            * Client IPv4 Address:  10\.3\.210\.170|10\.3\.200\.170
            * NAS IPv4 Address: 10.3.200.1
            * NAS Port Type: Ethernet
            * User Groups: DVA Printers
        * Settings
            * Tunnel-Medium-Type: 802
            * Tunnel-Pvt-Group-ID: 70
            * Tunnel-Type: Virtual LANs (VLAN)
   * Ethernet DVA Computer
        * Conditions
            * Allowed EAP Types: PEAP (EAP-MSCHAP v2)
            * Authentication Type: EAP
            * Client IPv4 Address:  10\.3\.210\.170|10\.3\.200\.170
            * Machine Group: DVA Computers
            * NAS IPv4 Address: 10.3.200.1
            * NAS Port Type: Ethernet
        * Settings
            * Tunnel-Medium-Type: 802
            * Tunnel-Pvt-Group-ID: 100
            * Tunnel-Type: Virtual LANs (VLAN)
   * Ethernet DVA 20
        * Conditions
            * Allowed EAP Types: PEAP (EAP-MSCHAP v2)
            * Authentication Type: EAP
            * Client IPv4 Address:  10\.3\.210\.170|10\.3\.200\.170
            * NAS IPv4 Address: 10.3.200.1
            * NAS Port Type: Ethernet
            * User Groups: Accounting
        * Settings
            * Tunnel-Medium-Type: 802
            * Tunnel-Pvt-Group-ID: 20
            * Tunnel-Type: Virtual LANs (VLAN)
   * Ethernet DAV 30
        * Conditions
            * Allowed EAP Types: PEAP (EAP-MSCHAP v2)
            * Authentication Type: EAP
            * Client IPv4 Address:  10\.3\.210\.170|10\.3\.200\.170
            * NAS IPv4 Address: 10.3.200.1
            * NAS Port Type: Ethernet
            * User Groups: Operations
        * Settings
            * Tunnel-Medium-Type: 802
            * Tunnel-Pvt-Group-ID: 30
            * Tunnel-Type: Virtual LANs (VLAN)
   * Ethernet DAV 40
        * Conditions
            * Allowed EAP Types: PEAP (EAP-MSCHAP v2)
            * Authentication Type: EAP
            * Client IPv4 Address:  10\.3\.210\.170|10\.3\.200\.170
            * NAS IPv4 Address: 10.3.200.1
            * NAS Port Type: Ethernet
            * User Groups: Customer_Service
        * Settings
            * Tunnel-Medium-Type: 802
            * Tunnel-Pvt-Group-ID: 40
            * Tunnel-Type: Virtual LANs (VLAN)
   * Ethernet DAV 50
        * Conditions
            * Allowed EAP Types: PEAP (EAP-MSCHAP v2)
            * Authentication Type: EAP
            * Client IPv4 Address:  10\.3\.210\.170|10\.3\.200\.170
            * NAS IPv4 Address: 10.3.200.1
            * NAS Port Type: Ethernet
            * User Groups: IT Developers
        * Settings
            * Tunnel-Medium-Type: 802
            * Tunnel-Pvt-Group-ID: 50
            * Tunnel-Type: Virtual LANs (VLAN)

### Switch

### Group Policy Configuration 

The laptop, serving as the supplicant, has its wired profile configured through Group Policy. Additionally, the dot3svc service needs to be enabled via Group Policy. As for the wireless profile, it is intricate and should not be manually set by the user.

![image](https://github.com/PSScriptSquad/Wiki/assets/51250006/ad29d03e-18c9-49b0-9721-d5ae11152ff4)

![image](https://github.com/PSScriptSquad/Wiki/assets/51250006/418949d5-fdc4-4a07-9cd1-a9262732cf24)

