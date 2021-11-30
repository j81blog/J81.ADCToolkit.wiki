# Invoke-ADCGetVxlanStats

## SYNOPSIS
Get Network statistics object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetVxlanStats [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetVxlanStats [-Id <Double>] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Statistics for "VXLAN" resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetVxlanStats
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetVxlanStats -GetAll
```

Get all vxlan data.

### EXAMPLE 3
```
Invoke-ADCGetVxlanStats -name <string>
```

Get vxlan object by specifying for example the name.

### EXAMPLE 4
```
Invoke-ADCGetVxlanStats -Filter @{ 'name'='<value>' }
```

Get vxlan data with a filter.

## PARAMETERS

### -Id
An integer specifying the VXLAN identification number (VNID).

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
Retrieve all vxlan object(s).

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
File Name : Invoke-ADCGetVxlanStats
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/statistics/network/vxlan/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

