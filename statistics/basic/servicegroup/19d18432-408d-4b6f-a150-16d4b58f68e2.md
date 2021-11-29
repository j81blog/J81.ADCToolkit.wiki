# Invoke-ADCGetServicegroupStats

## SYNOPSIS
Get Basic statistics object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetServicegroupStats [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetServicegroupStats [-Servicegroupname <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Statistics for service group resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetServicegroupStats
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetServicegroupStats -GetAll
```

Get all servicegroup data.

### EXAMPLE 3
```
Invoke-ADCGetServicegroupStats -name <string>
```

Get servicegroup object by specifying for example the name.

### EXAMPLE 4
```
Invoke-ADCGetServicegroupStats -Filter @{ 'name'='<value>' }
```

Get servicegroup data with a filter.

## PARAMETERS

### -Servicegroupname
Name of the service group for which to display settings.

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
Retrieve all servicegroup object(s).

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
File Name : Invoke-ADCGetServicegroupStats
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/statistics/basic/servicegroup/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

