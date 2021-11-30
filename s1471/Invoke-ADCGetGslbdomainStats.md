# Invoke-ADCGetGslbdomainStats

## SYNOPSIS
Get Global Server Load Balancing statistics object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetGslbdomainStats [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetGslbdomainStats [-Name <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Statistics for GSLB domain resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetGslbdomainStats
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetGslbdomainStats -GetAll
```

Get all gslbdomain data.

### EXAMPLE 3
```
Invoke-ADCGetGslbdomainStats -name <string>
```

Get gslbdomain object by specifying for example the name.

### EXAMPLE 4
```
Invoke-ADCGetGslbdomainStats -Filter @{ 'name'='<value>' }
```

Get gslbdomain data with a filter.

## PARAMETERS

### -Name
Name of the GSLB domain for which to display statistics.
If you do not specify a name, statistics are shown for all configured GSLB 
domains.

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
Retrieve all gslbdomain object(s).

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
File Name : Invoke-ADCGetGslbdomainStats
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/statistics/gslb/gslbdomain/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

