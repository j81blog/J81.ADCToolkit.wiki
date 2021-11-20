---
external help file: J81.ADCToolkit-help.xml
Module Name: J81.ADCToolkit
online version: https://blog.j81.nl
schema: 2.0.0
---

# Invoke-ADCGetSystemcpuStats

## SYNOPSIS
Get System statistics object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetSystemcpuStats [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetSystemcpuStats [-Id <Double>] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Statistics for cpu resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetSystemcpuStats
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetSystemcpuStats -GetAll
```

Get all systemcpu data.

### EXAMPLE 3
```
Invoke-ADCGetSystemcpuStats -name <string>
```

Get systemcpu object by specifying for example the name.

### EXAMPLE 4
```
Invoke-ADCGetSystemcpuStats -Filter @{ 'name'='<value>' }
```

Get systemcpu data with a filter.

## PARAMETERS

### -Id
ID of the CPU for which to display statistics.

```yaml
Type: Double
Parameter Sets: GetByResource
Aliases:

Required: False
Position: Named
Default value: 0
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
Retrieve all systemcpu object(s).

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
File Name : Invoke-ADCGetSystemcpuStats
Version   : v2111.1822
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/statistics/system/systemcpu/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

