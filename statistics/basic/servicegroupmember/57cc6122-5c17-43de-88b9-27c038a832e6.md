# Invoke-ADCGetServicegroupmemberStats

## SYNOPSIS
Get Basic statistics object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetServicegroupmemberStats [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetServicegroupmemberStats [-Servicegroupname <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Statistics for service group entity resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetServicegroupmemberStats
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetServicegroupmemberStats -GetAll
```

Get all servicegroupmember data.

### EXAMPLE 3
```
Invoke-ADCGetServicegroupmemberStats -name <string>
```

Get servicegroupmember object by specifying for example the name.

### EXAMPLE 4
```
Invoke-ADCGetServicegroupmemberStats -Filter @{ 'name'='<value>' }
```

Get servicegroupmember data with a filter.

## PARAMETERS

### -Servicegroupname
Displays statistics for the specified service group.Name of the service group.
Must begin with an ASCII alphanumeric or underscore (_) character, and must contain only ASCII alphanumeric, underscore, hash (#), period (.), space, colon (:), at sign (@), equal sign (=), and hyphen (-) characters. 
CLI Users: If the name includes one or more spaces, enclose the name in double or single quotation marks (for example, "my servicegroup" or 'my servicegroup').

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
Retrieve all servicegroupmember object(s).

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
File Name : Invoke-ADCGetServicegroupmemberStats
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/statistics/basic/servicegroupmember/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

