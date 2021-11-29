# Invoke-ADCGetVideooptimizationdetectionpolicylabelStats

## SYNOPSIS
Get VideoOptimization statistics object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetVideooptimizationdetectionpolicylabelStats [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetVideooptimizationdetectionpolicylabelStats [-Labelname <String>] [-Filter <Hashtable>]
 [<CommonParameters>]
```

## DESCRIPTION
Statistics for videooptimization detection policy label resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetVideooptimizationdetectionpolicylabelStats
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetVideooptimizationdetectionpolicylabelStats -GetAll
```

Get all videooptimizationdetectionpolicylabel data.

### EXAMPLE 3
```
Invoke-ADCGetVideooptimizationdetectionpolicylabelStats -name <string>
```

Get videooptimizationdetectionpolicylabel object by specifying for example the name.

### EXAMPLE 4
```
Invoke-ADCGetVideooptimizationdetectionpolicylabelStats -Filter @{ 'name'='<value>' }
```

Get videooptimizationdetectionpolicylabel data with a filter.

## PARAMETERS

### -Labelname
Name of the videooptimization detection policy label.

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
Retrieve all videooptimizationdetectionpolicylabel object(s).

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
File Name : Invoke-ADCGetVideooptimizationdetectionpolicylabelStats
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/statistics/videooptimization/videooptimizationdetectionpolicylabel/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

