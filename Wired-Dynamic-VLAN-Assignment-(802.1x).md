# Introduction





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