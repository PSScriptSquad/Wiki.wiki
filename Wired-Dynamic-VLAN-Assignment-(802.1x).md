# Introduction

Wired Dynamic VLAN Assignment is a networking technology that streamlines network management by automatically assigning VLAN memberships to devices connected via Ethernet cables. Unlike static VLANs, which require manual configuration, dynamic VLAN assignment adapts to network changes in real-time, enhancing scalability and flexibility. By leveraging protocols like IEEE 802.1X and RADIUS authentication, it ensures secure access control while dynamically assigning VLANs based on user or device attributes. This approach optimizes network performance, segregates traffic efficiently, and simplifies administration, particularly in large or dynamic environments. With Wired Dynamic VLAN Assignment, organizations can bolster network security, improve resource allocation, and streamline operations, fostering a more agile and responsive infrastructure.

## Considerations

1. Implementing Wireless 802.1X Dynamic VLAN Assignment (DVA) demands meticulous configuration of several key components: the supplicant (user device), authenticator/client (such as Cisco switches), RADIUS Proxy server, RADIUS Authentication servers, PKI infrastructure, Group Policy, and Active Directory. Each of these elements must be carefully orchestrated to ensure seamless operation and robust security. Delving into the configuration process, every step was meticulously crafted with security at the forefront. Drawing from industry standards like Payment Card Industry Data Security Standard (PCI DSS) and Center for Internet Security (CIS) documentation, I established a stringent minimum-security baseline, which serves as the foundation for further enhancing the network's defenses.

2. PEAP, or Protected Extensible Authentication Protocol, serves as a crucial layer in securing authentication processes within network environments. Essentially, PEAP operates by wrapping the Extensible Authentication Protocol (EAP) within a protective shield of encrypted Transport Layer Security (TLS). This encapsulation ensures that sensitive authentication exchanges between a client and a server remain confidential and tamper-proof. PEAP offers flexibility in terms of inner authentication methods. These methods, encapsulated within the PEAP-TLS tunnel, provide various options for verifying the identities of clients and servers. Common inner authentication methods include password-based authentication, certificate-based authentication, and token-based authentication, among others.  
    
    Deploying PEAP with mutual certificate-based authentication offers an exceptionally high level of security. However, a dilemma arises in a scenario akin to a catch-22: if a user's certificate expires and they haven't had the opportunity to automatically renew it, they find themselves unable to access the network to download the new certificate required for connection. Hence, to circumvent this potential issue, I opted for PEAP with EAP-MSCHAP v2 for wired connections.

3. Authentication can pose challenges as the supplicant can only transmit one set of credentials at a time. To address this limitation, we've devised a workaround, exemplified in our wired dynamic VLAN assignment setup. Here, two network policies are employed—one for the computer and another for the user. Through a configured supplicant, designated as "Authentication Mode: user or computer," and with "This network uses a different VLAN for authentication" enabled under Single Sign-On, the computer authenticates prior to user login, allowing for updates and group policy to take effect upon boot. Subsequently, upon user login, authentication occurs, and the user is directed to their designated role-based VLAN.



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