# Invoke-ADCGetTmsessionpolicyStats

## SYNOPSIS
Get Traffic Management statistics object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetTmsessionpolicyStats [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetTmsessionpolicyStats [-Name <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Statistics for TM session policy resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetTmsessionpolicyStats
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetTmsessionpolicyStats -GetAll
```

Get all tmsessionpolicy data.

### EXAMPLE 3
```
Invoke-ADCGetTmsessionpolicyStats -name <string>
```

Get tmsessionpolicy object by specifying for example the name.

### EXAMPLE 4
```
Invoke-ADCGetTmsessionpolicyStats -Filter @{ 'name'='<value>' }
```

Get tmsessionpolicy data with a filter.

## PARAMETERS

### -Name
Name of the advanced tmsession policy for which to display statistics.
If no name is specified, statistics for all advanced tmsession polices are shown.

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
Retrieve all tmsessionpolicy object(s).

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
File Name : Invoke-ADCGetTmsessionpolicyStats
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/statistics/tm/tmsessionpolicy/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

