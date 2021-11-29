# Invoke-ADCGetLldpStats

## SYNOPSIS
Get LLDP statistics object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetLldpStats [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetLldpStats [-Ifnum <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Statistics for lldp.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetLldpStats
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetLldpStats -GetAll
```

Get all lldp data.

### EXAMPLE 3
```
Invoke-ADCGetLldpStats -name <string>
```

Get lldp object by specifying for example the name.

### EXAMPLE 4
```
Invoke-ADCGetLldpStats -Filter @{ 'name'='<value>' }
```

Get lldp data with a filter.

## PARAMETERS

### -Ifnum
LLDP Statistics per interfaces.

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
Retrieve all lldp object(s).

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
File Name : Invoke-ADCGetLldpStats
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/statistics/lldp/lldp/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

