# Invoke-ADCGetDnssuffix

## SYNOPSIS
Get Domain Name Service configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetDnssuffix [-Filter <Hashtable>] [-GetAll] [-ViewSummary] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetDnssuffix [-Dnssuffix <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

### Count
```
Invoke-ADCGetDnssuffix [-Count] [-Filter <Hashtable>] [<CommonParameters>]
```

### Get
```
Invoke-ADCGetDnssuffix [-Filter <Hashtable>] [-ViewSummary] [<CommonParameters>]
```

## DESCRIPTION
Configuration for DNS suffix resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetDnssuffix
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetDnssuffix -GetAll
```

Get all dnssuffix data.

### EXAMPLE 3
```
Invoke-ADCGetDnssuffix -Count
```

Get the number of dnssuffix objects.

### EXAMPLE 4
```
Invoke-ADCGetDnssuffix -name <string>
```

Get dnssuffix object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetDnssuffix -Filter @{ 'name'='<value>' }
```

Get dnssuffix data with a filter.

## PARAMETERS

### -Dnssuffix
Suffix to be appended when resolving domain names that are not fully qualified.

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

### -Count
If specified, the count of the dnssuffix object(s) will be returned.

```yaml
Type: SwitchParameter
Parameter Sets: Count
Aliases:

Required: True
Position: Named
Default value: False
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
Retrieve all dnssuffix object(s).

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

### -ViewSummary
When specified, only a summary of information is returned.

```yaml
Type: SwitchParameter
Parameter Sets: GetAll, Get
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
File Name : Invoke-ADCGetDnssuffix
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/dns/dnssuffix/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

