# Invoke-ADCGetInatsessionStats

## SYNOPSIS
Get Network statistics object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetInatsessionStats [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetInatsessionStats [-Name <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Statistics for stateful INAT resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetInatsessionStats
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetInatsessionStats -GetAll
```

Get all inatsession data.

### EXAMPLE 3
```
Invoke-ADCGetInatsessionStats -name <string>
```

Get inatsession object by specifying for example the name.

### EXAMPLE 4
```
Invoke-ADCGetInatsessionStats -Filter @{ 'name'='<value>' }
```

Get inatsession data with a filter.

## PARAMETERS

### -Name
INAT name.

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
Retrieve all inatsession object(s).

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
File Name : Invoke-ADCGetInatsessionStats
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/statistics/network/inatsession/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

