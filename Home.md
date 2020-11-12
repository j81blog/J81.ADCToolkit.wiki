Welcome to the J81.ADCToolkit wiki!

In time the content in this wiki will expand.


Development

To install the latest development version from the git master branch, use the following PowerShell command. This method assumes a default PSModulePath environment variable.

# install latest dev version
```PowerShell
$source = 'https://raw.githubusercontent.com/j81blog/J81.ADCToolkit/main/misc/DownloadAndInstallOnlineVersion.ps1'
Invoke-Expression (Invoke-RestMethod $source) -Verbose
```
