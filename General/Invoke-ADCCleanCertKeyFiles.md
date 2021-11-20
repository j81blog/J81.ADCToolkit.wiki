---
external help file: J81.ADCToolkit-help.xml
Module Name: J81.ADCToolkit
online version: https://blog.j81.nl
schema: 2.0.0
---

# Invoke-ADCCleanCertKeyFiles

## SYNOPSIS
Cleanup old/unused certificates on a Citrix ADC.

## SYNTAX

```
Invoke-ADCCleanCertKeyFiles [-ManagementURL] <Uri> [-Credential] <PSCredential> [-Backup] [-NoSaveConfig]
 [[-Attempts] <Int32>] [[-ExpirationDays] <Int32>] [<CommonParameters>]
```

## DESCRIPTION
With the Invoke-ADCCleanCertKeyFiles function you can cleanup old (unused) CertKey files on your Citrix ADC.
It will validate if a file is in use somewhere in the configuration, if not it will be marked for deletion.
Then it will try to delete the marked files.
By default the script will NOT make a full backup.
Best practice is to specify the -Backup parameter.
If anything might go wrong you will have a (full) backup (including the certificates).

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCCleanCertKeyFiles -ManagementURL = "https://citrixadc.domain.local" -Credential $(Get-Credential -UserName "nsroot" -Message "Citrix ADC account")
```

An example with only the required parameters, this will scan and delete unused certificates.

### EXAMPLE 2
```
Invoke-ADCCleanCertKeyFiles -ManagementURL = "https://citrixadc.domain.local" -Credential $(Get-Credential -UserName "nsroot" -Message "Citrix ADC account") -Backup
```

This example will first make a backup and then clean the ADC.

## PARAMETERS

### -ManagementURL
The URI/URL to connect to, E.g.
"https://citrixadc.domain.local".

```yaml
Type: Uri
Parameter Sets: (All)
Aliases:

Required: True
Position: 1
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Credential
The credential to authenticate to the NetScaler with.

```yaml
Type: PSCredential
Parameter Sets: (All)
Aliases:

Required: True
Position: 2
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Backup
Backup the configuration first (full) before any changes are made.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -NoSaveConfig
The configuration will be saved by default after all changes are made.
Specify "-NoSaveConfig" to disable saving the configuration.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -Attempts
By default 2 attempts will be taken trying to delete cert-files.
Specify a number between 2-4.

```yaml
Type: Int32
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: 2
Accept pipeline input: False
Accept wildcard characters: False
```

### -ExpirationDays
If you have soon to be expired certificates (within 30 days) you will receive a warning message.
By specifying this parameter you can change the nr of days.

```yaml
Type: Int32
Parameter Sets: (All)
Aliases:

Required: False
Position: 4
Default value: 30
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

## NOTES
File Name : Invoke-ADCCleanCertKeyFiles.ps1
Version   : v2111.1520
Author    : John Billekens
Requires  : PowerShell v5.1 and up
            ADC 11.x and up

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

