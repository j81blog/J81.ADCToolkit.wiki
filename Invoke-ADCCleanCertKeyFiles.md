With the **Invoke-ADCCleanCertKeyFiles** function you can cleanup old (unused) CertKey files on your Citrix ADC.
This script will validate if a file is in use somewhere in the configuration. if not it will be marked for deletion.
Then it will try to delete the marked files.

By default the script will **NOT** make a full backup. Best practice is to specify the -Backup parameter. If anything might go wrong you will have a (full) backup (including the certificates).

# SYNTAX
```Powershell
Invoke-ADCCleanCertKeyFiles [-ManagementURL] <Uri> [-Credential] <PSCredential> [-Backup] [-NoSaveConfig] [<CommonParameters>]
```
```Powershell
-ManagementURL <Uri>
```
The URI/URL to connect to, E.g. "https://citrixadc.domain.local".
```Powershell
-Credential <PSCredential>
```
The credential to authenticate to the NetScaler with.
```Powershell
-Backup [<SwitchParameter>]
```
Backup the configuration first (full) before any changes are made.
```Powershell
-NoSaveConfig [<SwitchParameter>]
```
The configuration will be saved by default after all changes are made. Specify "-NoSaveConfig" to disable saving the configuration.
# EXAMPLE 1
```Powershell
$Params = @{
    ManagementURL = "https://citrixadc.domain.local"
    Credential = (Get-Credential -UserName "nsroot" -Message "Citrix ADC account")
    Backup = $true
}
Invoke-ADCCleanCertKeyFiles @Params
```
# EXAMPLE 2
```Powershell
Invoke-ADCCleanCertKeyFiles -ManagementURL = "https://citrixadc.domain.local" -Credential (Get-Credential -UserName "nsroot" -Message "Citrix ADC account")
```
