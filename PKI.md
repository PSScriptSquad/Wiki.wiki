## Validity Periods
* Root CA = 16 years (MS maximum recommended for 4096 key length)
* Sub CA = 8 years (Renew Sub CA by this point)
* Clients = 1 years
## Offline CA Best Practices
* NOT domain-joined
* Hardened baseline
* One local administrator account
* Stays offline after PKI deployed
* NIC disconnected after PKI deployed
* No DNS entry on domain
## Issuing CA Best Practices
* Domain-joined
* Hardened baseline
* Exclude Domain Admins from Local Admins
* Add Enterprise Admins to Local Admins
* Create PKI Operators group and add to Local Admins
