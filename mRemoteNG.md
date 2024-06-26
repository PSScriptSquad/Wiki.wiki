```
powershell.exe

-ExecutionPolicy Bypass -File "\\...\RunAs.ps1" -netOnly -Credential $(New-Object System.Management.Automation.PSCredential ("%username%", $(ConvertTo-SecureString $("%password%" -replace '^', '') -AsPlainText -Force))) -program "mmc.exe" -arguments "/server=REMOTEDC"
```