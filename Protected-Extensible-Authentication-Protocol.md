# Introduction

PEAP, or Protected Extensible Authentication Protocol, serves as a crucial layer in securing authentication processes within network environments. Essentially, PEAP operates by wrapping the Extensible Authentication Protocol (EAP) within a protective shield of encrypted Transport Layer Security (TLS). This encapsulation ensures that sensitive authentication exchanges between a client and a server remain confidential and tamper-proof.

The significance of PEAP lies in its ability to fortify the authentication process, particularly in wireless networks where security is paramount. By leveraging TLS, PEAP establishes a secure channel through which EAP messages can traverse, shielding them from potential eavesdropping or tampering by malicious actors.

Moreover, PEAP offers flexibility in terms of inner authentication methods. These methods, encapsulated within the PEAP-TLS tunnel, provide various options for verifying the identities of clients and servers. Common inner authentication methods include password-based authentication, certificate-based authentication, and token-based authentication, among others. This flexibility allows network administrators to tailor authentication mechanisms to suit the specific security requirements of their environment.

# Flow Diagram

The flow diagram for the initial PEAP connection, whether over wireless or wired networks, encapsulates the MSCHAPv2 authentication method and delineates the sequential steps involved in establishing a secure connection between a client device and an access point or network switch. 

![PEAP Flow Diagram](https://github.com/PSScriptSquad/Wiki/assets/51250006/aa626f3f-ce9b-4458-b9ce-a450d525006f)

The process commences with the client initializing a connection request to the access point or network switch using the PEAP protocol. In response, the access point or network switch presents its digital certificate to the client, aiming to authenticate its identity and establish a secure communication channel. Subsequently, the client undertakes the validation of the access point's or network switch's certificate, ensuring that it is communicating with a legitimate entity and not a malicious actor.

Once the access point's or network switch's identity is authenticated, both the client and the access point or network switch collaborate to establish a secure PEAP tunnel. Within this tunnel, subsequent authentication processes occur, safeguarded by encryption. The client then securely transmits its user credentials, such as username and password or certificate, through the PEAP tunnel to the access point or network switch.

The access point or network switch forwards these credentials to the authentication server for validation. In the case of MSCHAPv2, the authentication server typically verifies the credentials against a database of user accounts. Upon successful validation of the user credentials, the authentication server informs the access point or network switch, granting the client access to the network.

A secure session is established between the client and the access point or network switch, enabling the transmission and reception of data securely. Additionally, PEAP offers the feature of fast reconnect, enhancing user experience by facilitating seamless transitions between access points within the same network infrastructure. With fast reconnect, users can move between access points without experiencing interruptions or being prompted to reauthenticate. This feature is particularly advantageous in environments where mobility is essential, such as large corporate campuses or public Wi-Fi hotspots.
