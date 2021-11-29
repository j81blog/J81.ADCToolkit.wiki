# Invoke-ADCGetCsvserverStats

## SYNOPSIS
Get Content Switching statistics object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetCsvserverStats [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetCsvserverStats [-Name <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Statistics for CS virtual server resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetCsvserverStats
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetCsvserverStats -GetAll
```

Get all csvserver data.

### EXAMPLE 3
```
Invoke-ADCGetCsvserverStats -name <string>
```

Get csvserver object by specifying for example the name.

### EXAMPLE 4
```
Invoke-ADCGetCsvserverStats -Filter @{ 'name'='<value>' }
```

Get csvserver data with a filter.

## PARAMETERS

### -Name
Name of the content switching virtual server for which to display statistics.
To display statistics for all configured Content Switching virtual servers, do not specify a value for this parameter.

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
Retrieve all csvserver object(s).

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
File Name : Invoke-ADCGetCsvserverStats
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/statistics/cs/csvserver/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

