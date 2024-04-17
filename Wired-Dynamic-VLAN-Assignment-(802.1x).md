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