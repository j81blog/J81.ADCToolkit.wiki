# Invoke-ADCInstall

## SYNOPSIS
Install Utility configuration Object.

## SYNTAX

```
Invoke-ADCInstall [-Url] <String> [[-Y] <Boolean>] [[-L] <Boolean>] [[-A] <Boolean>]
 [[-Enhancedupgrade] <Boolean>] [[-Resizeswapvar] <Boolean>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for 0 resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCInstall -url <string>
```

An example how to install install configuration Object(s).

## PARAMETERS

### -Url
Url for the build file.
Must be in the following formats: 
http://\[user\]:\[password\]@host/path/to/file 
https://\[user\]:\[password\]@host/path/to/file 
sftp://\[user\]:\[password\]@host/path/to/file 
scp://\[user\]:\[password\]@host/path/to/file 
ftp://\[user\]:\[password\]@host/path/to/file 
file://path/to/file.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 2
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Y
Do not prompt for yes/no before rebooting.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -L
Use this flag to enable callhome.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 4
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -A
Use this flag to enable Citrix ADM Service Connect.
This feature helps you discover your Citrix ADC instances effortlessly on Citrix ADM service and get insights and curated machine learning based recommendations for applications and Citrix ADC infrastructure.
This feature lets the Citrix ADC instance automatically send system, usage and telemetry data to Citrix ADM service.
View here \[https://docs.citrix.com/en-us/citrix-adc/13/data-governance.html\] to learn more about this feature.
Use of this feature is subject to the Citrix End User ServiceAgreement.
View here \[https://www.citrix.com/buy/licensing/agreements.html\].

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 5
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -Enhancedupgrade
Use this flag for upgrading from/to enhancement mode.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 6
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -Resizeswapvar
Use this flag to change swap size on ONLY 64bit nCore/MCNS/VMPE systems NON-VPX systems.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 7
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -WhatIf
Shows what would happen if the cmdlet runs.
The cmdlet is not run.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases: wi

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Confirm
Prompts you for confirmation before running the cmdlet.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases: cf

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

## NOTES
File Name : Invoke-ADCInstall
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/utility/install/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

