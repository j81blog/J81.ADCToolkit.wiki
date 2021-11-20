# Welcome to the J81.ADCToolkit wiki

In time the content in this wiki will expand.

## Install latest version from the PowerShell gallery

```PowerShell
Install-Module -Name J81.ADCToolkit
```

## Install from GitHub main branch

To install the latest online version from the git main branch, use the following PowerShell command.
This method assumes a default PSModulePath environment variable.

```PowerShell
$source = 'https://raw.githubusercontent.com/j81blog/J81.ADCToolkit/main/misc/DownloadAndInstallOnlineVersion.ps1'
Invoke-Expression (Invoke-RestMethod $source) -Verbose
```

## To find a certain function you can execute the following command

```PowerShell
Get-Command -Module J81.ADCToolkit | where name -like "*backup*"
```

## Cmdlets

* [General](.\General\General.md)
* [Configuration](.\Configuration\configuration.md)
* [Statistics](.\Statistics\statistics.md)
