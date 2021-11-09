# Welcome to the J81.ADCToolkit wiki

In time the content in this wiki will expand.

## Install from GitHub main branch

To install the latest online version from the git main branch, use the following PowerShell command. This method assumes a default PSModulePath environment variable.

## install latest online version

```PowerShell
$source = 'https://raw.githubusercontent.com/j81blog/J81.ADCToolkit/main/misc/DownloadAndInstallOnlineVersion.ps1'
Invoke-Expression (Invoke-RestMethod $source) -Verbose
```

## To find a certain function you can execute the following command

```PowerShell
Get-Command -Module J81.ADCToolkit | where name -like "*backup*"
```
