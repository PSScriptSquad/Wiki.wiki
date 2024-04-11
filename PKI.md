## Purpose

These instructions provide a comprehensive guide to setting up a Public Key Infrastructure (PKI) using PowerShell. PKI is a crucial component for ensuring secure communication over networks, particularly in environments where data confidentiality, integrity, and authenticity are paramount. The instructions cover various aspects of PKI implementation, including generating and managing digital certificates, creating certificate authorities, and configuring certificate revocation lists. By following these instructions, users can establish a robust PKI infrastructure tailored to their organization's needs, enabling secure communication and authentication between networked devices and users.

Furthermore, the instructions delve into advanced topics such as certificate template customization, certificate revocation mechanisms, and best practices for PKI deployment and management. They provide insights into managing PKI infrastructure efficiently, ensuring compliance with industry standards and regulatory requirements, and troubleshooting common issues that may arise during implementation. Overall, these instructions serve as a valuable resource for IT professionals seeking to deploy and maintain a secure PKI environment using PowerShell, empowering them to establish a strong foundation for secure communication and data protection within their organization.

## Best Practices

### Validity Periods
* Root CA = 16 years (MS maximum recommended for 4096 key length)
* Sub CA = 8 years (Renew Sub CA by this point)
* Clients = 1 years
### Offline CA Best Practices
* NOT domain-joined
* Hardened baseline
* One local administrator account
* Stays offline after PKI deployed
* NIC disconnected after PKI deployed
* No DNS entry on domain
### Issuing CA Best Practices
* Domain-joined
* Hardened baseline
* Exclude Domain Admins from Local Admins
* Add Enterprise Admins to Local Admins
* Create PKI Operators group and add to Local Admins
## Setting up Offline Root CA
1. ### Make sure the time is right
    1. [windows-time-service-tools-and-settings](https://docs.microsoft.com/en-us/windows-server/networking/windows-time-service/windows-time-service-tools-and-settings)
    2. `w32tm /config /manualpeerlist:<FSMO IP> /syncfromflags:manual /update`
    3. `net stop w32time && net start w32time`
2. ### Create CAPolicy.inf
    1.  
   ```    
    [Version]
    Signature="$Windows NT$"
    [PolicyStatementExtension]
    Policies=InternalPolicy
    [InternalPolicy]
    URL=[http://pki.contoso.com/pki/cps.html]
    [Certsrv_Server]
    RenewalKeyLength=4096
    RenewalValidityPeriods=Years
    RenewalValidityPeriodUnits=16
    CRLPeriod=Years
    CRLPeriodUnits=16
    CRLDeltaPeriod=Days
    CRLDeltaPeriodUnits=0
    LoadDefaultTemplates=0
    ```
    2. For Validity Period, remember that a CA cannot issue certificates with a validity period that is longer than it own remaining validity period ([See MS article here](https://techcommunity.microsoft.com/t5/configuration-manager-archive/recommendations-for-pki-key-lengths-and-validity-periods-with/ba-p/272758))
3. Copy CAPolicy.inf to root of Windows directory
4. ### Install ADCS
    1.  
   ```  
    Add-WindowsFeature Adcs-Cert-Authority -IncludeManagementTools
    ```
5. Install Root Ca. CAPolicy.inf will automatically be used.
    1.   
    ```
    Install-AdcsCertificationAuthority -CAType StandaloneRootCA -CACommonName "Contoso Cube Root CA" -KeyLength 4096 -HashAlgorithm SHA256 -CryptoProviderName "RSA#Microsoft Software Key Storage Provider" -ValidityPeriod Years -ValidityPeriodUnits 16 -Force
    ```
6. Use PS script to clean up invalid CDP and AIA locations and set new
    1.   
    ```
    $crllist = Get-CACrlDistributionPoint; foreach ($crl in $crllist){Remove-CACrlDistributionPoint $crl.uri -Force};
    Add-CACRLDistributionPoint -Uri C:\Windows\System32\CertSrv\CertEnroll\NBSUPPLY-ROOT%8%9.crl -PublishToServer -PublishDeltaToServer -Force
    Add-CACRLDistributionPoint -Uri http://pki.contoso.com/pki/CONTOSO-ROOT%8%9.crl -AddToCertificateCDP -AddToFreshestCrl -Force
    Get-CAAuthorityInformationAccess | where {$_.Uri -like '*ldap*' -or $_.Uri -like '*http*' -or $_.Uri -like '*file*'} | Remove- 
    CAAuthorityInformationAccess -Force
    Add-CAAuthorityInformationAccess -AddToCertificateAia http://pki.contoso.com/pki/CONTOSO-ROOT%3%4.crt -Force
    certutil.exe –setreg CA\CRLPeriodUnits 8
    certutil.exe –setreg CA\CRLPeriod "Years"
    certutil.exe –setreg CA\CRLOverlapPeriodUnits 3
    certutil.exe –setreg CA\CRLOverlapPeriod "Weeks"
    certutil.exe –setreg CA\ValidityPeriodUnits 8
    certutil.exe –setreg CA\ValidityPeriod "Years"
    certutil.exe -setreg CA\AuditFilter 127
    Restart-Service certsvc
    ```
7. Publish new CRLs that will have these new changes
    1. `certutil -crl` 
8. Rename Root CA CRT file (C:\Windows\System32\CertSrv\CertEnroll) that was created when CA was installed. In the case for the script above, this would be CONTOSO-ROOTContoso Cube Root CA.crt
9. Add root certificate to GPO. Contoso uses the Default Domain Policy to publish root certs to clients
    1. go to Computer Configuration\Policies\Windows Settings\Security Settings\Public Key Policies\Trusted Root Certification Authorities
    2. Right click "Trusted Root Certification Authorities" and select import
    3. Click next and the browse for the new root CA cert.
10. Copy the CRL Contoso-ROOT.crl from C:\Windows\System32\CertSrv\CertEnroll to folders on revline1 & revline2 (C:\pki)
11. Shutdown root CA
## Setting up public facing servers for Certicate services
1. IIS install and necessary folder shares and permissions
    1. Install IIS `Add-WindowsFeature Web-WebServer -IncludeManagementTools`
    2. Create folder C:\pki
    3. In Windows Explorer, right-click the folder you just created, hover the mouse cursor over Share with, and then click Specific people. The File Sharing dialog box opens.
        1. In File Sharing, type Cert Publishers, and then click Add. The Cert Publishers group is added to the list. In the list, in Permission Level, click the arrow next to Cert Publishers, and then click Read/Write. Click Share, and then click Done.
        2. Close Windows Explorer.
        3. Open the IIS console. In Server Manager, click Tools, and then click Internet Information Services (IIS) Manager.
        4. In the Internet Information Services (IIS) Manager console tree, expand WEB1. If you are invited to get started with Microsoft Web Platform, click Cancel.
        5. Expand Sites and then right-click the Default Web Site and then click Add Virtual Directory.
        6. In Alias, type pki. In Physical path type C:\pki, then click OK.
        7. Enable Anonymous access to the pki virtual directory, so that any client can check the validity of the CA certificates and CRLs. To do so:
            1. In the Connections pane, ensure that pki is selected.
            2. On pki Home click Authentication.
            3. In the Actions pane, click Edit Permissions.
            4. On the Security tab, click Edit
            5. On the Permissions for pki dialog box, click Add.
            6. In the Select Users, Computers, Service Accounts, or Groups, type ANONYMOUS LOGON; Everyone and then click Check Names. Click OK.
            7. Click OK on the Select Users, Computers, Service Accounts or Groups dialog box.
            8. Click OK on the Permissions for pki dialog box.
        8. Click OK on the pki Properties dialog box.
    4. Specify NTFS permissions of Read and Write to the CA server computer account.
    5. Add the default IIS group, the Cert Publishers group, Everyone, and ANYONYMOUS LOGON group the Read perms as well
        1. The group is called %Server%\IIS_IUSR and can only be found with Advanced Check Name
2. Allow Double Escaping so the deltaCRL will work
    1. Open IIS
    2. From the server home page in IIS
         1. open the Request Filtering
         2. then from the Actions bar select Edit Feature Settings button
    3. On the Edit Request Filtering Settings page under the General section check the Allow double Escaping         
    ![image](https://github.com/PSScriptSquad/Wiki/assets/51250006/366718c7-8da1-4989-a68d-2fa2acb215a0)
3. Secure Traffic between CA and Public CDP servers via IPSec tunnel
    1. [Support documentation](https://techcommunity.microsoft.com/t5/core-infrastructure-and-security/securing-dc-to-dc-communication-with-ipsec-using-windows/ba-p/257700)
    2. Create an AD security group (CA Infrastructure) that contains the Subordinate CA and CDP servers (PKEye, Revline1, Revline2)
         1. Restart the servers so SecGroup membership populates
    3. Create a new GPO named CA-to-CDP IPSec with WFAS
    4. Place AD Sec group defined above within security filtering with read and remove Authenticated Users
    5. Computer Configuration/Policies/Windows Settings/Security Settings/Windows Defender Firewall w/ Advanced Security/Connection Security Rules:
    6. Create new rule
        1. In the Rule Type screen select Server to Server and click Next
        ![image](https://github.com/PSScriptSquad/Wiki/assets/51250006/ee3e8c2e-11f2-4cff-9113-7683eb1ecc0b)
        2. In the Endpoints screen select These IP Addresses under Which Computers are in Endpoint 1, select These IP Addresses and click Add
        ![image](https://github.com/PSScriptSquad/Wiki/assets/51250006/099fe661-0389-41e4-a0c8-c3a8cd460436)
        3. Under This IP address or subnet enter the IP addresses of the first domain controller and click OK
        ![image](https://github.com/PSScriptSquad/Wiki/assets/51250006/fbe75d93-6a58-4938-80f9-b66f6c950c6c)
        ![image](https://github.com/PSScriptSquad/Wiki/assets/51250006/4103bb22-7e4c-4d8e-ae72-b730c827023a)
        4. In the Endpoints screen select These IP Addresses under Which Computers are in Endpoint 2, select These IP Addresses and click Add.
        5. Under This IP address or subnet enter the IP address of the second domain controller and click OK        
        ![image](https://github.com/PSScriptSquad/Wiki/assets/51250006/34fe651e-b4ac-44d8-acc5-8c0478b115fa)
        6. Verify the IP addresses entered are accurate and click Next. Note that in any production scenario the Connection Security Rules created will most likely span subnets instead of individual IP addresses as demonstrated in this document. The subnets can be specified instead of actual IP addresses as described in the Examples of the screenshot above.        
        ![image](https://github.com/PSScriptSquad/Wiki/assets/51250006/c7dec43c-156a-437b-b62f-1b10ed3e7c84)
        7. On the Requirements screen select Request authentication for inbound and outbound connections and click Next       
        ![image](https://github.com/PSScriptSquad/Wiki/assets/51250006/fd455743-70ce-47b8-b379-e81563d92448)
        8. Authentication method is recommended to be a certificate but that would, in this case, create a Catch 22. Instead use a preshared key using a 64 character. This may not be the best option and can be reverted if necessary for a more secure method
        9. On the Profile screen select Domain, Private and Public and click Next
        ![image](https://github.com/PSScriptSquad/Wiki/assets/51250006/1fb52ffa-68a1-4c37-ab2e-7c7a6d70e43c)
        10. On the Name screen give the Connection Security Rule an appropriate name and click Finish
        ![image](https://github.com/PSScriptSquad/Wiki/assets/51250006/bf911309-5f11-4b48-bbdf-942df3eb191e)







