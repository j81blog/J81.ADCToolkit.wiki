# Invoke-ADCGetCachecontentgroupStats

## SYNOPSIS
Get Integrated Caching statistics object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetCachecontentgroupStats [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetCachecontentgroupStats [-Name <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Statistics for Integrated Cache content group resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetCachecontentgroupStats
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetCachecontentgroupStats -GetAll
```

Get all cachecontentgroup data.

### EXAMPLE 3
```
Invoke-ADCGetCachecontentgroupStats -name <string>
```

Get cachecontentgroup object by specifying for example the name.

### EXAMPLE 4
```
Invoke-ADCGetCachecontentgroupStats -Filter @{ 'name'='<value>' }
```

Get cachecontentgroup data with a filter.

## PARAMETERS

### -Name
Name of the cache contentgroup for which to display statistics.
If you do not set this parameter, statistics are shown for all cache contentgroups.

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
Retrieve all cachecontentgroup object(s).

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
File Name : Invoke-ADCGetCachecontentgroupStats
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/statistics/cache/cachecontentgroup/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

