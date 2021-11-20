---
external help file: J81.ADCToolkit-help.xml
Module Name: J81.ADCToolkit
online version: https://blog.j81.nl
schema: 2.0.0
---

# Invoke-ADCGetScpolicyStats

## SYNOPSIS
Get Sure Connect statistics object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetScpolicyStats [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetScpolicyStats [-Name <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Statistics for SureConnect policy resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetScpolicyStats
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetScpolicyStats -GetAll
```

Get all scpolicy data.

### EXAMPLE 3
```
Invoke-ADCGetScpolicyStats -name <string>
```

Get scpolicy object by specifying for example the name.

### EXAMPLE 4
```
Invoke-ADCGetScpolicyStats -Filter @{ 'name'='<value>' }
```

Get scpolicy data with a filter.

## PARAMETERS

### -Name
Name of the policy about which to display statistics.
To display statistics about all SureConnect policies, do not set this parameter.

```yaml
Type: String
Parameter Sets: GetByResource
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Filter
Specify a filter.
-Filter @{ 'name'='\<value\>' }

```yaml
Type: Hashtable
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: @{ }
Accept pipeline input: False
Accept wildcard characters: False
```

### -GetAll
Retrieve all scpolicy object(s).

```yaml
Type: SwitchParameter
Parameter Sets: GetAll
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

## NOTES
File Name : Invoke-ADCGetScpolicyStats
Version   : v2111.1822
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/statistics/sc/scpolicy.md/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

