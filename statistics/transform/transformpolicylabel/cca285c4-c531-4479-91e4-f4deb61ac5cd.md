# Invoke-ADCGetTransformpolicylabelStats

## SYNOPSIS
Get Transform statistics object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetTransformpolicylabelStats [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetTransformpolicylabelStats [-Labelname <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Statistics for transform policy label resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetTransformpolicylabelStats
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetTransformpolicylabelStats -GetAll
```

Get all transformpolicylabel data.

### EXAMPLE 3
```
Invoke-ADCGetTransformpolicylabelStats -name <string>
```

Get transformpolicylabel object by specifying for example the name.

### EXAMPLE 4
```
Invoke-ADCGetTransformpolicylabelStats -Filter @{ 'name'='<value>' }
```

Get transformpolicylabel data with a filter.

## PARAMETERS

### -Labelname
The name of the URL Transformation policy label.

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
Retrieve all transformpolicylabel object(s).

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
File Name : Invoke-ADCGetTransformpolicylabelStats
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/statistics/transform/transformpolicylabel/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

