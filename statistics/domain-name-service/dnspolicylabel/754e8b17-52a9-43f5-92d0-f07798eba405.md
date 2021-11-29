# Invoke-ADCGetDnspolicylabelStats

## SYNOPSIS
Get Domain Name Service statistics object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetDnspolicylabelStats [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetDnspolicylabelStats [-Labelname <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Statistics for dns policy label resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetDnspolicylabelStats
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetDnspolicylabelStats -GetAll
```

Get all dnspolicylabel data.

### EXAMPLE 3
```
Invoke-ADCGetDnspolicylabelStats -name <string>
```

Get dnspolicylabel object by specifying for example the name.

### EXAMPLE 4
```
Invoke-ADCGetDnspolicylabelStats -Filter @{ 'name'='<value>' }
```

Get dnspolicylabel data with a filter.

## PARAMETERS

### -Labelname
The name of the dns policy label for which statistics will be displayed.
If not given statistics are shown for all dns policylabels.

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
Retrieve all dnspolicylabel object(s).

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
File Name : Invoke-ADCGetDnspolicylabelStats
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/statistics/dns/dnspolicylabel/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

