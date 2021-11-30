# Welcome to the wiki for the J81.ADCToolkit Module

## Description
PowerShell version of almost all NITRO API calls to a Citrix ADC.
In time the content in this wiki will expand.

## PowerShell gallery
Install latest version from the PowerShell gallery

```PowerShell
Install-Module -Name J81.ADCToolkit
```

## Install From GitHub
### Main version
To install the latest (main branch) online version from the git main branch, use the following PowerShell command.
This method assumes a default PSModulePath environment variable.

```PowerShell
$source = 'https://raw.githubusercontent.com/j81blog/J81.ADCToolkit/main/misc/DownloadAndInstallOnlineVersion.ps1'
Invoke-Expression (Invoke-RestMethod $source) -Verbose
```
### Dev version
To install the latest (main branch) online version from the git main branch, use the following PowerShell command.
This method assumes a default PSModulePath environment variable.

```PowerShell
$source = 'https://raw.githubusercontent.com/j81blog/J81.ADCToolkit/dev/misc/DownloadAndInstallOnlineVersion.ps1'
Invoke-Expression (Invoke-RestMethod $source) -Verbose
```

## Find a Command
To find a certain function you can execute the following command

```PowerShell
Get-Command -Module J81.ADCToolkit | where name -like "*backup*"
```

## J81.ADCToolkit Cmdlets
### Description
PowerShell version of almost all NITRO API calls to a Citrix ADC

### [General](general/general)
General Cmdlets

### [Configuration](configuration/configuration)
Configuration Cmdlets

### [Statistics](statistics/statistics)
Statistics Cmdlets

### Test aaa
[AAA](https://github.com/j81blog/J81.ADCToolkit/wiki/aaa)

### Test aaa
[aaacertparams](https://github.com/j81blog/J81.ADCToolkit/wiki/aaacertparams)

### Test aaa
[cmdlet](https://github.com/j81blog/J81.ADCToolkit/wiki/0daea324-012a-4bc2-9fd3-e2b5b67baaa2)

