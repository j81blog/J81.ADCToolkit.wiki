# Invoke-ADCGetGslbsiteStats

## SYNOPSIS
Get Global Server Load Balancing statistics object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetGslbsiteStats [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetGslbsiteStats [-Sitename <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Statistics for GSLB site resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetGslbsiteStats
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetGslbsiteStats -GetAll
```

Get all gslbsite data.

### EXAMPLE 3
```
Invoke-ADCGetGslbsiteStats -name <string>
```

Get gslbsite object by specifying for example the name.

### EXAMPLE 4
```
Invoke-ADCGetGslbsiteStats -Filter @{ 'name'='<value>' }
```

Get gslbsite data with a filter.

## PARAMETERS

### -Sitename
Name of the GSLB site for which to display detailed statistics.
If a name is not specified, basic information about all GSLB sites is displayed.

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
Retrieve all gslbsite object(s).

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
File Name : Invoke-ADCGetGslbsiteStats
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/statistics/gslb/gslbsite/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

