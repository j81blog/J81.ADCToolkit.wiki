# Invoke-ADCGetRnatipStats

## SYNOPSIS
Get Network statistics object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetRnatipStats [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetRnatipStats [-Rnatip <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Statistics for RNAT ipaddress resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetRnatipStats
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetRnatipStats -GetAll
```

Get all rnatip data.

### EXAMPLE 3
```
Invoke-ADCGetRnatipStats -name <string>
```

Get rnatip object by specifying for example the name.

### EXAMPLE 4
```
Invoke-ADCGetRnatipStats -Filter @{ 'name'='<value>' }
```

Get rnatip data with a filter.

## PARAMETERS

### -Rnatip
Specifies the NAT IP address of the configured RNAT entry for which you want to see the statistics.
If you do not specify an IP address, this displays the statistics for all the configured RNAT entries.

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
Retrieve all rnatip object(s).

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
File Name : Invoke-ADCGetRnatipStats
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/statistics/network/rnatip/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

