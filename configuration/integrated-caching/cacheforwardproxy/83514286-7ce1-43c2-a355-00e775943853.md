# Invoke-ADCGetCacheforwardproxy

## SYNOPSIS
Get Integrated Caching configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetCacheforwardproxy [-Filter <Hashtable>] [-GetAll] [-ViewSummary] [<CommonParameters>]
```

### Count
```
Invoke-ADCGetCacheforwardproxy [-Count] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Configuration for forward proxy resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetCacheforwardproxy
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetCacheforwardproxy -GetAll
```

Get all cacheforwardproxy data.

### EXAMPLE 3
```
Invoke-ADCGetCacheforwardproxy -Count
```

Get the number of cacheforwardproxy objects.

### EXAMPLE 4
```
Invoke-ADCGetCacheforwardproxy -name <string>
```

Get cacheforwardproxy object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetCacheforwardproxy -Filter @{ 'name'='<value>' }
```

Get cacheforwardproxy data with a filter.

## PARAMETERS

### -Count
If specified, the count of the cacheforwardproxy object(s) will be returned.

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
Retrieve all cacheforwardproxy object(s).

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
File Name : Invoke-ADCGetCacheforwardproxy
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/cache/cacheforwardproxy/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

