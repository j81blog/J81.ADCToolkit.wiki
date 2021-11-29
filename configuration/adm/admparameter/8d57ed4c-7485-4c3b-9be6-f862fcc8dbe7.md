# Invoke-ADCUpdateAdmparameter

## SYNOPSIS
Update Adm configuration Object.

## SYNTAX

```
Invoke-ADCUpdateAdmparameter [[-Admserviceconnect] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for ADM parameter resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCUpdateAdmparameter
```

An example how to update admparameter configuration Object(s).

## PARAMETERS

### -Admserviceconnect
Parameter to enable/disable Citrix ADM Service Connect.
This feature helps you discover your Citrix ADC instances effortlessly on Citrix ADM service and get insights and curated machine learning based recommendations for applications and Citrix ADC infrastructure.
This feature lets the Citrix ADC instance automatically send system, usage and telemetry data to Citrix ADM service.
View here \[https://docs.citrix.com/en-us/citrix-adc/13/data-governance.html\] to learn more about this feature.
Use of this feature is subject to the Citrix End User ServiceAgreement.
View here \[https://www.citrix.com/buy/licensing/agreements.html\]. 
Possible values = ENABLED, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
Default value: None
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
File Name : Invoke-ADCUpdateAdmparameter
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/adm/admparameter/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

